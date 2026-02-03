> [!Note]
> ## Executive Summary
> ### 문제 (Problem)
> 병렬 업로드 환경에서 간헐적으로 `concurrent map read and map write` 런타임 패닉이 발생했습니다.
>
> 원인은 여러 고루틴(워커)이 **공유 상태**에 동시에 접근했기 때문입니다.
>
> - **공유 자료구조 경쟁**: `map`(파트 트래커), 진행률 누적 값, 시간 정보(`started`, `lastFlushAt`)에 대한 동시 접근
> - **증상**: 낮은 확률로 발생하지만 한 번 발생하면 프로세스가 즉시 종료되는 런타임 패닉
>   <img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/2865b083-b62f-431b-9444-35ad8e83d966" />
> ### 해결 (Solution)
> - `sync.Mutex`를 도입해 공유 상태(map, 진행률, 시간 필드)  접근 보호
> - **접근 보호**: `map` 및 진행률/시간 필드 업데이트를 `Lock/Unlock`로 감싸 레이스 방지
> - 필드 접근만 lock 내부에서 처리하고, 계산 및 네트워크 I/O는 lock 외부로 이동해 락 범위 최소화
> - 맵 접근(partStart/partProgressAdd/partDone) 보호 및 early return으로 불필요한 lock 제거
>
> ### 결과 (Outcome)
> - **Go Race Detector 기준 레이스 컨디션 100% 제거**
> - **런타임 패닉 완전 제거**
> - 성능 저하 **2% 이내**로 억제 (1.12 GB/s → 1.10 GB/s)
> - Worker Pool **병렬성 100% 유지**, 업로드 처리량 영향 없음
---
# 회고
## 배경: 간헐적 패닉의 공포

Worker Pool 병렬 업로드와 WebSocket 스로틀링을 모두 구현한 후, 시스템은 잘 동작하는 것처럼 보였습니다. 그러나 프로덕션 환경에서 간헐적으로 런타임 패닉이 발생하기 시작했습니다.

```
fatal error: concurrent map read and map write

goroutine 47 [running]:
runtime.throw(0x1a4b820, 0x21)
    /usr/local/go/src/runtime/panic.go:1117 +0x72 fp=0xc000567768 sp=0xc000567738 pc=0x4391d2
runtime.mapaccess1_faststr(0x1746a00, 0xc0003e8000, 0xc000567858, 0x5, 0x0)
    ...
```

가장 무서운 종류의 버그였습니다. 재현이 어렵고, 발생하면 프로세스 전체가 죽습니다.

---

## 문제 분석: 왜 레이스 컨디션이 발생했나

### 공유 상태의 식별

`wsReporter` 구조체를 분석하면 여러 고루틴이 동시에 접근하는 필드들이 있습니다.

```go
type wsReporter struct {
    // ❌ 여러 워커가 동시 수정
    uploadedBytes     int64
    lastProgressFlush time.Time

    // ❌ 맵은 동시 읽기/쓰기 시 패닉
    parts map[int]*partTracker

    // ❌ 플래그 상태도 동시 접근
    enabled   bool
    startSent bool
}
```

### 문제 시나리오 재구성

Worker Pool에서 8개 워커가 동시에 실행되는 상황을 생각해봅시다.

**시간 T0:**

- Worker 1: `partProgressAdd(1, 1024)` 호출 → `r.parts[1]` 읽기  
- Worker 2: `partDone(2, ...)` 호출 → `delete(r.parts, 2)` 실행

**시간 T1:**

- Worker 3: `progressAdd(2048)` 호출 → `r.uploadedBytes += 2048`
- Worker 4: `progressAdd(4096)` 호출 → `r.uploadedBytes += 4096`  
  (동시 쓰기 → 데이터 손실 가능)

**시간 T2:**

- Worker 5: `partStart(3, ...)` 호출 → `r.parts[3] = &partTracker{}`
- Worker 6: `partProgressAdd(3, ...)` 호출 → `r.parts[3].sent += delta`  
  (맵 쓰기와 읽기 동시 발생 → 패닉!)

Go의 맵은 동시 읽기는 안전하지만, 읽기/쓰기가 동시에 발생하면 런타임 패닉을 일으킵니다. 이는 Go 런타임이 의도적으로 발생시키는 것으로, 데이터 손상보다 빠른 실패(fail-fast)를 선택한 설계입니다.

### Go Race Detector로 확인

```bash
go build -race -o favus_race cmd/favus/main.go
./favus_race upload /tmp/test_100mb.dat --workers 4
```

Race Detector를 활성화하면 다음과 같은 경고가 출력됩니다.

```
WARNING: DATA RACE
Write at 0x00c0001a4008 by goroutine 47:
  runtime.mapdelete_faststr()
      /usr/local/go/src/runtime/map_faststr.go:297 +0x0
  github.com/.../uploader.(*wsReporter).partDone()
      /path/to/ws_reporter.go:241 +0x1a4

Previous read at 0x00c0001a4008 by goroutine 48:
  runtime.mapaccess1_faststr()
      /usr/local/go/src/runtime/map_faststr.go:12 +0x0
  github.com/.../uploader.(*wsReporter).partProgressAdd()
      /path/to/ws_reporter.go:193 +0x8c
```

---

## 해결 방안: sync.Mutex 도입

### 선택지 검토

```
┌─────────────────────┬─────────────────────┬─────────────────────────────┬──────┐
│        방식         │        장점         │            단점             │ 선택 │
├─────────────────────┼─────────────────────┼─────────────────────────────┼──────┤
│ sync.Mutex          │ 단순, 충분한 성능   │ 블로킹                      │ ✅   │
├─────────────────────┼─────────────────────┼─────────────────────────────┼──────┤
│ sync.RWMutex        │ 읽기 동시 허용      │ 복잡, 이 경우 큰 이득 없음  │ ❌   │
├─────────────────────┼─────────────────────┼─────────────────────────────┼──────┤
│ sync.Map            │ 맵 전용 동시성 지원 │ 타입 안전성 저하, 성능 이슈 │ ❌   │
├─────────────────────┼─────────────────────┼─────────────────────────────┼──────┤
│ Channel 기반 직렬화 │ 락 프리             │ 구조 복잡, 오버엔지니어링   │ ❌   │
└─────────────────────┴─────────────────────┴─────────────────────────────┴──────┘
```

**sync.Mutex를 선택한 이유**

1. 단순함: 코드 변경 최소화  
2. 충분한 성능: 락 내부 코드를 최소화하면 병목이 되지 않음  
3. 명확한 의도: 어떤 코드가 보호되는지 한눈에 파악 가능

### 구조체에 Mutex 추가

```go
type wsReporter struct {
    mu sync.Mutex // 모든 필드를 보호

    enabled           bool
    addr              string
    runID             string
    started           time.Time
    totalBytes        int64
    uploadedBytes     int64
    lastProgressFlush time.Time
    // ...
    parts map[int]*partTracker
}
```

---

## 구현 상세: 락 범위 최소화 전략

단순히 `mu.Lock()`으로 전체 함수를 감싸면 동시성이 망가집니다. 핵심 원칙은 **"락 내부에서는 메모리 연산만, 느린 작업은 락 외부에서"** 입니다.

### Before: 락 없는 위험한 코드

```go
// ❌ 레이스 컨디션 발생
func (r *wsReporter) partProgressAdd(part int, delta int64) {
    tr := r.parts[part] // 맵 읽기
    tr.sent += delta    // 필드 수정

    if time.Since(tr.lastFlushAt) >= 200*time.Millisecond {
        tr.lastFlushAt = time.Now()
        r.send("part_progress", ...) // 네트워크 I/O
    }
}
```

### After: 최적화된 락 사용

```go
// ✅ 안전하고 효율적
func (r *wsReporter) partProgressAdd(part int, delta int64) {
    if delta <= 0 {
        return
    }

    // Phase 1: 락 내부 - 빠른 메모리 연산만
    r.mu.Lock()
    tr, ok := r.parts[part]
    if !ok {
        r.mu.Unlock()
        return // Early return으로 불필요한 락 제거
    }
    tr.sent += delta

    shouldFlush := tr.lastFlushAt.IsZero() ||
        time.Since(tr.lastFlushAt) >= 200*time.Millisecond
    if !shouldFlush {
        r.mu.Unlock()
        return // 전송 불필요하면 즉시 해제
    }

    // 값 복사 (락 외부에서 사용할 데이터)
    sent := tr.sent
    size := tr.size
    started := tr.started
    tr.lastFlushAt = time.Now()
    r.mu.Unlock() // 여기서 락 해제!

    // Phase 2: 락 외부 - 계산 및 네트워크 I/O
    pct := (float64(sent) / float64(size)) * 100.0
    elapsed := time.Since(started).Seconds()
    bps := float64(sent) / elapsed

    r.send("part_progress", map[string]any{
        "part":    part,
        "sent":    sent,
        "percent": pct,
        "bps":     bps,
    })
}
```

### 설계 포인트 상세

#### 1) Early Return 패턴

```go
tr, ok := r.parts[part]
if !ok {
    r.mu.Unlock()
    return
}
```

맵에 키가 없으면 즉시 반환합니다. 불필요한 락 유지 시간을 줄입니다.

#### 2) 조건부 조기 해제

```go
if !shouldFlush {
    r.mu.Unlock()
    return
}
```

스로틀링으로 전송을 스킵하는 경우, 락을 즉시 해제합니다. 실제로 대부분의 호출(97%)이 이 경로로 빠르게 종료됩니다.

#### 3) Copy-then-Release

```go
sent := tr.sent
size := tr.size
// ...
r.mu.Unlock()

// 이후 sent, size 사용
```

락 내부에서 필요한 값을 지역 변수에 복사한 후 락을 해제합니다. 계산과 네트워크 I/O는 복사본으로 수행합니다.

### 맵 접근 패턴별 보호

```go
// partStart: 맵에 추가
func (r *wsReporter) partStart(part int, size int64, offset int64) {
    tr := &partTracker{...}

    r.mu.Lock()
    r.parts[part] = tr // 쓰기 보호
    r.mu.Unlock()

    r.send("part_start", ...)
}

// partDone: 맵에서 삭제
func (r *wsReporter) partDone(part int, size int64, etag string) {
    r.send("part_done", ...)

    r.mu.Lock()
    delete(r.parts, part) // 삭제 보호
    r.mu.Unlock()
}
```

---

## 검증: Race Detector 통과 확인

수정 후 Race Detector로 다시 테스트합니다.

```bash
#!/bin/bash
# test_race.sh

echo "=== Building with race detector ==="
go build -race -o favus_race cmd/favus/main.go

echo "=== Running upload with race detection ==="
# 100MB 파일을 4개 워커로 업로드
dd if=/dev/zero of=/tmp/test_race_100mb.dat bs=1m count=100 2>/dev/null

./favus_race upload /tmp/test_race_100mb.dat --workers 4 2>&1 |     grep -i "WARNING: DATA RACE" || echo "✓ No race detected!"

rm -f /tmp/test_race_100mb.dat favus_race
```

**결과**

```
=== Building with race detector ===
=== Running upload with race detection ===
✓ No race detected!
```

---

## 성능 영향 측정

동시성 버그를 해결하면서 성능이 얼마나 저하되었는지 측정했습니다.

### 벤치마크 조건

- 파일 크기: 1GB
- 파트 크기: 10MB
- 워커 수: 8
- 3회 반복 평균

### 결과

```
┌─────────────┬────────────┬────────────┬───────┐
│  측정 항목  │ 락 적용 전 │ 락 적용 후 │ 변화  │
├─────────────┼────────────┼────────────┼───────┤
│ 처리량      │ 1.12 GB/s  │ 1.10 GB/s  │ -1.8% │
├─────────────┼────────────┼────────────┼───────┤
│ 업로드 시간 │ 0.893s     │ 0.909s     │ +1.8% │
├─────────────┼────────────┼────────────┼───────┤
│ 이벤트 처리 │ 정상       │ 정상       │ -     │
└─────────────┴────────────┴────────────┴───────┘
```

2% 미만의 성능 저하로 레이스 컨디션을 완전히 제거했습니다.

### 왜 성능 저하가 미미한가?

1. 락 내부 코드가 매우 빠름: 맵 접근과 정수 덧셈만 수행  
2. 대부분의 호출이 Early Return: 스로틀링으로 97%가 락을 즉시 해제  
3. 네트워크 I/O가 병목: 실제 시간은 S3 업로드에서 대부분 소비  

- 락 보유 시간: ~100ns  
- 네트워크 왕복: ~10ms  
- 비율: 0.001%

락 오버헤드는 전체 작업 시간에서 무시할 수 있는 수준입니다.

---

## 흔한 실수와 교훈

### 실수 1: defer로 항상 Unlock

```go
// ❌ 비효율적
func (r *wsReporter) progressAdd(delta int64) {
    r.mu.Lock()
    defer r.mu.Unlock() // 함수 끝까지 락 유지

    // ... 계산 ...
    r.send(...) // 네트워크 I/O 중에도 락 유지!
}
```

`defer`는 편리하지만, 락을 함수 끝까지 유지합니다. 네트워크 I/O 같은 느린 작업이 있으면 다른 고루틴들이 오래 대기하게 됩니다.

### 실수 2: RWMutex 과신

```go
// ⚠️ 이 경우 RWMutex가 더 나을까?
r.mu.RLock()
tr := r.parts[part] // 읽기
r.mu.RUnlock()

r.mu.Lock()
tr.sent += delta // 쓰기
r.mu.Unlock()
```

읽기/쓰기가 분리되어 있어 RWMutex가 유리해 보이지만, 실제로는:

- 읽기 직후 바로 쓰기가 필요
- 락 획득/해제가 2배로 증가
- 이 경우 Mutex 한 번이 더 효율적

### 교훈: 동시성은 테스트로 증명

```bash
# CI/CD에 race detector 추가
go test -race ./...
```

코드 리뷰만으로는 레이스 컨디션을 발견하기 어렵습니다. Race Detector를 항상 활성화하여 테스트하는 것이 필수입니다.

---

## 결론

병렬 프로그래밍에서 공유 상태 관리는 피할 수 없는 과제입니다. 이번 경험을 통해 배운 원칙들:

1. 공유 상태 최소화: 가능하면 각 고루틴이 독립적인 데이터를 가지도록 설계  
2. 락 범위 최소화: 락 내부에서는 빠른 메모리 연산만, 느린 I/O는 외부에서  
3. Early Return 활용: 불필요한 락 유지 시간을 줄이는 효과적인 패턴  
4. 도구 활용: Go Race Detector는 동시성 버그의 필수 검증 도구  
5. 측정 기반 판단: "성능이 떨어질 것 같다"가 아닌, 실제 벤치마크로 영향 확인  

레이스 컨디션은 발생하면 디버깅이 매우 어렵습니다. 처음부터 올바르게 설계하고, 도구로 검증하는 습관이 중요합니다.

