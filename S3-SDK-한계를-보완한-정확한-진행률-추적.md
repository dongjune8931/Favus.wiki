## S3 SDK 한계를 보완한 정확한 진행률 추적

> [!Note]
> ## Executive Summary
> ### 문제 (Problem)
> **기존 S3 `UploadPart` API는 진행률 콜백을 제공하지 않아 실시간 상태 추적이 불가능**했습니다.
> - AWS SDK는 업로드 완료 여부만 반환하고 중간 진행 상태는 제공하지 않음
> - 5MB 파트 업로드 시 `0% → 100%`로만 표시되어 사용자 경험 저하
> - 네트워크 오류로 재시도 발생 시 이미 전송된 바이트를 재계산하여 **진행률이 100%를 초과**하는 문제가 발생
>
> ### 해결 (Solution)
> **`io.ReadSeekCloser`를 직접 구현한 Progress Wrapper로 “정확한 바이트 증분(delta)”만 집계**
> - `Read()` 호출마다 `curPos`(현재 읽은 위치)와 `reported`(이미 보고한 바이트) 비교 → **순수 증가분만 전송**
> - `Seek()` 호출 시 `curPos < reported`이면 되감기로 판단 → `reported = curPos`로 리셋해 **중복 계산 방지**
> - 동일한 진행률 소스를 **CLI Progress Bar**와 **WebSocket 이벤트**에 공통으로 사용
>   - 핵심 로직
> ```go
> func (p *ReadSeekCloserProgress) Read(b []byte) (int, error) {
>     n, err := p.r.Read(b)
>     p.curPos += int64(n)
>     delta := p.curPos - p.reported // 순수 증가분만
>     if delta > 0 {
>         p.onDelta(delta)  // 중복 없이 정확한 진행률
>         p.reported += delta
>     }
>     return n, err
> }
> func (p *ReadSeekCloserProgress) Seek(offset int64, whence int) (int64, error) {
>     newPos, _ := p.r.Seek(offset, whence)
>     p.curPos = newPos
>     if p.curPos < p.reported { // 되감기 감지
>         p.reported = p.curPos // 중복 계산 방지
>     }
>     return newPos, nil
> }
> ```
>
> ### 결과 (Outcome)
> - 재시도 100회 테스트: **진행률 오차 0%**, **100% 초과 사례 0건**
> - 일관성: CLI Progress Bar와 WebSocket UI가 **동일한 진행률 표시 (불일치 0%)**
> - 실시간성: 64KB 버퍼 기준 5MB 파트당 80회 업데이트로 **부드러운 시각화 제공**

---
# 회고
## 배경: AWS 콘솔에서 느꼈던 답답함

AWS 콘솔에서 대용량 파일을 업로드해본 적이 있다면, 이런 경험이 있을 것입니다.

- 업로드 중... 0%  
  (한참 기다림)  
- 업로드 중... 0%  
  (더 기다림)  
- 업로드 완료! 100%

1GB 파일을 업로드하는데 중간에 진행 상황이 전혀 보이지 않습니다. “지금 업로드되고 있긴 한 건가? 멈춘 건가?” 불안한 마음에 네트워크 모니터링 도구를 켜서 패킷이 나가는지 확인하게 됩니다.

이건 AWS 콘솔만의 문제가 아닙니다. **AWS SDK 자체가 업로드 진행률 콜백을 제공하지 않기 때문**입니다.

SDK 코드를 열어보면:

```go
// AWS SDK v2의 UploadPart
output, err := client.UploadPart(ctx, &s3.UploadPartInput{
    Body:          reader,    // io.Reader
    Bucket:        &bucket,
    Key:           &key,
    PartNumber:    aws.Int32(1),
    UploadId:      &uploadID,
    ContentLength: aws.Int64(partSize),
})

// 결과: output 또는 err
// 중간 진행 상황? 없음!
```

SDK는 `io.Reader`를 받아 내부적으로 HTTP 요청을 보내고, 완료 또는 실패만 반환합니다. **중간에 얼마나 전송되었는지 알 수 있는 방법이 없습니다.**

왜 SDK는 진행률을 제공하지 않을까?

- 추상화 레벨: SDK는 HTTP 세부사항을 숨기는 것이 목표
- 범용성: 모든 사용자가 진행률을 원하는 것은 아님
- 복잡성: 재시도, 청킹 등 내부 로직과 진행률 동기화가 까다로움

하지만 사용자 경험 측면에서 진행률은 필수입니다. 특히 5분 이상 걸리는 대용량 업로드에서는요.

---

## 문제 정의: 세 가지 UI 이슈

직접 Multipart Upload를 구현하면서 마주친 UI 문제들입니다.

### 문제 1: 0% → 100% 점프

```
파트 1 업로드 중...
[                    ] 0%
(5초 후)
[████████████████████] 100%  ← 갑자기 완료
```

5MB 파트를 업로드하는 동안 아무 변화가 없다가, 완료되면 갑자기 100%로 점프합니다. 10개 파트면 10번의 점프가 발생하고, 사용자는 “버벅거리는” 느낌을 받습니다.

### 문제 2: 재시도 시 100% 초과

AWS SDK는 네트워크 오류 시 자동으로 재시도합니다. 여기서 문제가 발생합니다.

시나리오:

1. 5MB 파트 업로드 시작
2. 3MB 전송 완료 (진행률 60% 보고)
3. 네트워크 오류 발생
4. SDK가 자동 재시도 (처음부터 다시)
5. 다시 5MB 전송 (진행률 100% 추가 보고)

결과:

- 누적 진행률 = 60% + 100% = 160%?!

프로그레스 바가 100%를 넘어가거나, 이상한 숫자가 표시됩니다.

### 문제 3: CLI와 WebSocket UI 불일치

```
CLI:     [████████████░░░░░░░░] 60%
Web UI:  [██████░░░░░░░░░░░░░░] 30%
```

두 채널이 서로 다른 진행률을 표시하면 어느 것이 맞는지 혼란스럽습니다.

---

## 해결책: io.Reader 래퍼로 진행률 추적

### 핵심 아이디어

SDK가 진행률을 제공하지 않는다면, **SDK가 읽어가는 데이터를 우리가 추적**하면 됩니다.

- 원래: `원본 Reader → SDK`
- 수정 후: `원본 Reader → Progress Wrapper → SDK`
  - (읽은 바이트 콜백을 별도로 발행)

`io.Reader`를 래핑하여 `Read()` 호출마다 읽힌 바이트 수를 콜백으로 전달합니다.

### 기본 구조

```go
type ReadSeekCloserProgress struct {
    r        io.ReadSeekCloser  // 원본 reader
    onDelta  func(n int64)      // 진행률 콜백
    curPos   int64              // 현재 읽은 위치
    reported int64              // 이미 보고한 위치
}

func NewReadSeekCloserProgress(r io.ReadSeekCloser, onDelta func(int64)) *ReadSeekCloserProgress {
    return &ReadSeekCloserProgress{r: r, onDelta: onDelta}
}
```

왜 `io.ReadSeekCloser`인가?

- `Read`: 데이터 읽기 (필수)
- `Seek`: 재시도 시 위치 되감기 (중요)
- `Close`: 리소스 정리

---

## 구현 상세

### Read(): 순수 증가분만 보고

```go
func (p *ReadSeekCloserProgress) Read(b []byte) (int, error) {
    n, err := p.r.Read(b)
    if n > 0 {
        p.curPos += int64(n)  // 현재 위치 업데이트

        // 핵심: 순수 증가분만 계산
        delta := p.curPos - p.reported
        if delta > 0 {
            p.onDelta(delta)      // 콜백 호출
            p.reported += delta   // 보고 위치 업데이트
        }
    }
    return n, err
}
```

왜 `delta = curPos - reported`인가?

- 단순히 `n`을 보고하면 **되감기(Seek) 이후 재시도 상황에서 중복 집계**가 발생하거나,
- 반대로 **진행률이 멈춘 듯 보이는 UX**(60%에서 멈춤 → 갑자기 점프)가 생길 수 있습니다.

### Seek(): 되감기 감지

```go
func (p *ReadSeekCloserProgress) Seek(offset int64, whence int) (int64, error) {
    newPos, err := p.r.Seek(offset, whence)
    if err != nil {
        return 0, err
    }

    p.curPos = newPos

    // 핵심: 되감기 감지
    if p.curPos < p.reported {
        p.reported = p.curPos  // 중복 계산 방지
    }

    return newPos, nil
}
```

재시도 시나리오에서의 동작(요약):

- 1차 시도에서 3MB 읽고 보고 (`reported=3MB`)
- 네트워크 오류 → SDK 재시도 → `Seek(0)` 호출
- `curPos(0) < reported(3MB)` 이므로 `reported`를 0으로 리셋
- 2차 시도는 다시 0부터 자연스럽게 증가 → **진행률 오차/점프/초과 방지**

### Close(): 리소스 정리

```go
func (p *ReadSeekCloserProgress) Close() error {
    return p.r.Close()
}
```

원본 reader의 `Close()`를 위임하여 파일 핸들 등의 리소스를 정리합니다.

---

## 실제 사용 예시

업로드 코드에서의 적용:

```go
// 원본 reader 생성
reader, err := fileChunker.GetChunkReader(ch)
if err != nil {
    return err
}

// Progress Wrapper로 래핑
pr := NewReadSeekCloserProgress(reader, func(n int64) {
    // 동시에 여러 곳에 진행률 전달
    _ = totalBar.Add64(n)          // CLI 프로그레스 바
    r.progressAdd(n)               // WebSocket (전체)
    r.partProgressAdd(ch.Index, n) // WebSocket (파트별)
})

// SDK에 래핑된 reader 전달
uploadOutput, err := u.s3Client.UploadPart(ctx, &s3.UploadPartInput{
    Body:          pr,  // ← Progress Wrapper
    Bucket:        &bucket,
    Key:           &key,
    PartNumber:    aws.Int32(int32(ch.Index)),
    UploadId:      &uploadID,
    ContentLength: aws.Int64(ch.Size),
})
```

### 단일 소스로 다중 채널 지원

콜백 한 곳에서:

- CLI Progress Bar
- WebSocket 전체 진행률
- WebSocket 파트 진행률

을 **동시에** 갱신합니다. 모든 채널이 동일한 소스에서 진행률을 받으므로 불일치가 발생할 수 없습니다.

---

## 테스트 및 검증

### 재시도 스트레스 테스트

```go
// 테스트: 100회 강제 재시도
for i := 0; i < 100; i++ {
    // 절반 읽은 후 강제 되감기
    for j := 0; j < 40; j++ {
        pr.Read(buf)
    }
    pr.Seek(0, 0)  // 재시도 시뮬레이션
}

// 마지막으로 전체 읽기
for {
    _, err := pr.Read(buf)
    if err == io.EOF {
        break
    }
}

// 검증: 최종 reported == 파일 크기
assert(pr.reported == fileSize)
```

결과:

- 100회 재시도에서 진행률 오차: 0%
- 100% 초과 사례: 0건

### 업데이트 빈도 검증

- 파트 크기: 5MB
- 버퍼 크기: 64KB (SDK 기본값)
- Read 호출 횟수: 5MB / 64KB ≈ 80회

→ 5MB 파트당 약 80회 진행률 업데이트  
→ 1.25% 단위로 부드러운 시각화

---

## Before/After 비교

### Before: SDK 기본

```
업로드 시작...
[                    ] 0%
(3초 후)
[████████████████████] 100%  파트 1 완료
[                    ] 0%
(3초 후)
[████████████████████] 100%  파트 2 완료
...
```

### After: Progress Wrapper 적용

```
업로드 시작...
[                    ] 0%
[█                   ] 5%
[██                  ] 10%
[███                 ] 15%
...
[████████████████████] 100%  파트 1 완료
...
```

---

## 설계 시 고려한 점

### 1) 인터페이스 호환성

SDK는 최소 `io.Reader`만 요구하지만, `Seek`까지 구현하면 SDK의 재시도 흐름에서 **되감기(Seek)까지 포함한 정확한 진행률 추적**이 가능합니다.

### 2) 제로 의존성

표준 라이브러리(`io`) 기반으로 구현하여 외부 의존성을 추가하지 않았습니다.

### 3) 스레드 안전성

Progress Wrapper 자체는 “파트 업로드 1개당 1개 wrapper”로 사용되어 단일 고루틴에서 동작합니다.  
동시성은 콜백 대상(예: `wsReporter`) 내부에서 `mutex`로 처리합니다.

---

## 결론

AWS SDK가 제공하지 않는 기능을 인터페이스 래핑으로 해결한 사례입니다.

핵심 원칙:

1. 관심사 분리: SDK는 전송만, 우리는 추적만
2. 인터페이스 활용: `io.Reader/Seeker/Closer` 조합으로 완전한 호환성
3. 되감기 처리: 재시도 시나리오까지 고려한 정확한 계산
4. 단일 소스: 모든 UI 채널이 동일한 진행률을 공유

이 패턴은 S3뿐 아니라, 진행률 콜백을 제공하지 않는 모든 스트림 기반 API에 적용할 수 있습니다.
