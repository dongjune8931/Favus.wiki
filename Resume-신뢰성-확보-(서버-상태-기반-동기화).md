> [!Note]
> ## Executive Summary
> ### 문제 (Problem)
> **프로세스 강제 종료 시 로컬 상태 파일과 S3 서버 상태 간 불일치가 발생**했습니다.
> - 네트워크 장애로 `UploadPart` 응답은 받지 못했지만 **S3에는 파트가 저장된 경우** 발생
> - 로컬 상태 파일(`~/.favus/status/`)에는 **미완료로 기록**되지만 서버에는 **완료 상태로 존재**
> - Resume 시 로컬 상태만 신뢰하면 완료된 파트를 재업로드하여 **시간·비용 낭비**
> - 100개 파트 중 50개 완료 시점에 중단되면 **최대 50% 중복 업로드** 발생 가능
>
> ### 해결 (Solution)
> **서버 상태를 Single Source of Truth(SSOT)로 사용해 로컬 상태를 동기화**
> - Resume 시작 시 로컬 상태를 맹신하지 않고 **S3 `ListParts` API로 서버 상태를 먼저 조회**
> - 서버 상태를 기준으로 로컬 상태를 **동기화**
> - 완료된 파트는 **자동 스킵**, 미완료 파트만 업로드
>
> ### 결과 (Outcome)
> - Resume 시 **중복 업로드 0% 달성**
> - 네트워크 장애·프로세스 강제 종료 후에도 **정확한 지점부터 재개**
> - Resume 성공률 100% 보장, 상태 불일치로 인한 실패 사례 **0건**
---
# 회고

## 배경: S3 Multipart Upload에는 Resume이 없다

S3 Multipart Upload를 사용하다 보면 자연스럽게 드는 의문이 있습니다.

> "1GB 파일을 업로드하다가 50%에서 네트워크가 끊겼는데, 처음부터 다시 해야 하나?"

AWS S3 Multipart Upload API를 살펴보면 다음과 같은 연산들이 있습니다.

- `CreateMultipartUpload` : 업로드 세션 생성
- `UploadPart` : 파트 업로드
- `ListParts` : 완료된 파트 조회
- `CompleteMultipartUpload` : 업로드 완료
- `AbortMultipartUpload` : 업로드 중단

여기서 중요한 점: **`ResumeMultipartUpload` 같은 API는 존재하지 않습니다.**

S3는 상태를 저장하지만, 어디서 재개해야 하는지 알려주지 않습니다. **클라이언트가 직접 상태를 추적하고 재개 로직을 구현**해야 합니다.

왜 AWS는 Resume API를 제공하지 않을까?

- 유연성: 클라이언트마다 재개 전략이 다를 수 있음
- 단순성: S3는 파트 저장만 책임지고, 오케스트레이션은 클라이언트 몫
- 비용 모델: 미완료 파트도 과금되므로 클라이언트가 관리 책임

---

## 1차 구현: 로컬 상태 파일 기반

### 설계 아이디어

업로드 진행 상태를 로컬 파일에 저장하고, 중단 후 재개 시 이 파일을 읽어 이어서 업로드합니다.

```
~/.favus/status/
  └── largefile_abc123.upload_status  ← JSON 형식 상태 파일
```

### 상태 파일 구조

```go
type UploadStatus struct {
    FilePath         string         `json:"filePath"`
    OriginalFilePath string         `json:"originalFilePath,omitempty"`
    UploadID         string         `json:"uploadId"`
    Bucket           string         `json:"bucket"`
    Key              string         `json:"key"`
    CompletedParts   map[int]string `json:"completedParts"` // partNumber → ETag
    TotalParts       int            `json:"totalParts"`
    PartSizeBytes    int64          `json:"partSizeBytes"`
}
```

### 실제 저장되는 JSON 예시

```json
{
  "filePath": "/path/to/large-video.mp4",
  "uploadId": "abc123def456...",
  "bucket": "my-bucket",
  "key": "videos/large-video.mp4",
  "completedParts": {
    "1": ""etag1..."",
    "2": ""etag2..."",
    "3": ""etag3...""
  },
  "totalParts": 10,
  "partSizeBytes": 10485760
}
```

### 업로드 시 상태 저장

```go
// 파트 업로드 완료 후
status.AddCompletedPart(ch.Index, *uploadOutput.ETag)
if err := status.SaveStatus(statusFilePath); err != nil {
    utils.Error(fmt.Sprintf("Failed to save status for part %d: %v", ch.Index, err))
}
```

매 파트 완료 시마다 상태를 저장하여, 어느 시점에 중단되더라도 진행 상황을 보존합니다.

---

## 이 방식의 문제점: 로컬-서버 상태 불일치

초기 구현은 잘 동작하는 것 같았습니다. 하지만 특정 상황에서 문제가 발생했습니다.

### 대표 시나리오

1. 파트 5 업로드 요청 전송
2. S3 서버가 파트 5 저장 완료
3. 응답 전송 중 네트워크 끊김
4. 클라이언트는 타임아웃으로 실패 처리
5. 로컬 상태: 파트 5 미완료
6. 서버 상태: 파트 5 완료

Resume 시 로컬 상태만 보면 파트 5를 다시 업로드하게 됩니다.  
실제로는 이미 서버에 있으므로 **중복 업로드**가 됩니다.

더 심각한 경우:

- 100개 파트 중 50개 완료 시점에 프로세스 강제 종료(`kill -9`)
- 마지막 몇 개 파트의 상태 저장이 누락될 수 있음
- Resume 시 **최대 수십 개 파트**가 중복 업로드될 수 있음

---

## 문제 분석: 로컬 vs 서버 상태 불일치

불일치가 발생하는 경우들:

| 상황 | 로컬 상태 | 서버 상태 | 결과 |
|---|---|---|---|
| 정상 완료 | 완료 | 완료 | OK |
| 응답 전 네트워크 끊김 | 미완료 | 완료 | 중복 업로드 |
| 프로세스 강제 종료 | 저장 안 됨 | 완료 | 중복 업로드 |
| 서버 오류로 실패 | 미완료 | 미완료 | OK |

핵심 문제: **로컬 상태가 서버 상태보다 뒤처질 수 있다.**

---

## 해결책: 서버 상태를 SSOT(Single Source of Truth)로

### 핵심 아이디어

> "Resume 시작 시, 로컬 상태를 맹신하지 않고 서버에 물어본다."

S3의 `ListParts` API를 사용하면 해당 업로드 세션에서 **실제로 완료된 파트 목록**을 조회할 수 있습니다.

로컬 상태(불확실) + 서버 상태(확실) → 동기화된 상태(신뢰)

### 동기화 로직

```go
func (ru *ResumeUploader) ResumeUpload(statusFilePath string) error {
    // 1) 로컬 상태 로드
    status, err := LoadStatus(statusFilePath)
    if err != nil {
        return fmt.Errorf("failed to load upload status: %w", err)
    }

    utils.Info(fmt.Sprintf("Resuming upload for file: %s with UploadID: %s",
        status.FilePath, status.UploadID))

    // 2) [핵심] 서버 상태와 동기화
    ctx := context.Background()
    srvCompleted, err := ru.fetchServerCompletedParts(
        ctx, status.Bucket, status.Key, status.UploadID,
    )
    if err != nil {
        return fmt.Errorf("list parts: %w", err)
    }

    // 3) 서버 상태를 로컬에 반영 (서버가 SSOT)
    for partNum, etag := range srvCompleted {
        status.AddCompletedPart(partNum, etag)
    }

    // 4) 동기화된 상태 저장
    if err := status.SaveStatus(statusFilePath); err != nil {
        return fmt.Errorf("save status after sync: %w", err)
    }

    // 5) 이후 남은 파트만 업로드
    // ...
}
```

### ListParts API 호출 구현

```go
func (ru *ResumeUploader) fetchServerCompletedParts(
    ctx context.Context, bucket, key, uploadID string,
) (map[int]string, error) {
    result := make(map[int]string)
    var partMarkerStr *string

    for {
        in := &s3.ListPartsInput{
            Bucket:   aws.String(bucket),
            Key:      aws.String(key),
            UploadId: aws.String(uploadID),
            MaxParts: aws.Int32(1000),
        }
        if partMarkerStr != nil {
            in.PartNumberMarker = partMarkerStr
        }

        out, err := ru.S3Client.ListParts(ctx, in)
        if err != nil {
            return nil, err
        }

        // 완료된 파트 정보 수집
        for _, p := range out.Parts {
            partNum := int(aws.ToInt32(p.PartNumber))
            if p.ETag != nil {
                result[partNum] = aws.ToString(p.ETag)
            }
        }

        // 페이지네이션 처리
        if out.IsTruncated != nil && *out.IsTruncated {
            if out.NextPartNumberMarker != nil {
                partMarkerStr = out.NextPartNumberMarker
                continue
            }
            if n := len(out.Parts); n > 0 {
                last := int(aws.ToInt32(out.Parts[n-1].PartNumber))
                s := strconv.Itoa(last)
                partMarkerStr = aws.String(s)
                continue
            }
        }
        break
    }
    return result, nil
}
```

---

## 동기화 후 재개 흐름

### 전체 Resume 흐름

```
[Resume 시작]
   ↓
1) 로컬 상태 파일 로드 (~/.favus/status/*.upload_status)
   ↓
2) S3 ListParts 호출 → 서버 완료 파트 조회
   ↓
3) 상태 동기화 (서버가 SSOT)
   ↓
4) 미완료 파트만 업로드 (완료 파트는 skip)
   ↓
5) CompleteMultipartUpload
```

### 실제 코드 흐름

```go
// 이미 완료된 바이트 계산 (진행률 표시용)
var already int64
for _, ch := range chunks {
    if status.IsPartCompleted(ch.Index) {
        already += ch.Size
    }
}
_ = totalBar.Add64(already) // 프로그레스 바에 반영

// 남은 파트만 업로드
for _, ch := range chunks {
    if status.IsPartCompleted(ch.Index) {
        utils.Info(fmt.Sprintf("Part %d already completed, skipping.", ch.Index))
        continue
    }

    // 실제 업로드 수행
    reader, err := fileChunker.GetChunkReader(ch)
    // ...
    uploadOutput, err := ru.S3Client.UploadPart(...)
    // ...

    // 완료 후 상태 저장
    status.AddCompletedPart(ch.Index, *uploadOutput.ETag)
    status.SaveStatus(statusFilePath)
}
```

---

## UI/UX 고려사항

Resume 시 사용자에게 현재 상태를 명확히 보여주는 것이 중요합니다.

### WebSocket 이벤트로 상태 전달

```go
// 이미 완료된 파트 정보 구성
preCompleted := make([]map[string]any, 0, len(completedParts))
for _, cp := range completedParts {
    part := int(aws.ToInt32(cp.PartNumber))
    var sz int64
    if part >= 1 && part <= len(chunks) {
        sz = chunks[part-1].Size
    }
    preCompleted = append(preCompleted, map[string]any{
        "part": part,
        "size": sz,
        "etag": aws.ToString(cp.ETag),
    })
}

// Resume 세션 시작 이벤트
r.start(status.Bucket, status.Key, status.UploadID, status.PartSizeBytes, map[string]any{
    "resumed":       true,
    "alreadyBytes":  already,
    "preCompleted":  preCompleted,
    "totalParts":    status.TotalParts,
    "partSizeBytes": status.PartSizeBytes,
})
```

### 진행률 초기화

```go
// 프로그레스 바 초기값 설정
r.uploadedBytes = already // 이미 완료된 바이트부터 시작
```

CLI 출력 예시:

```
Resuming upload: 512MB / 1GB (50% already completed)
[██████████░░░░░░░░░░] 50%
```

---

## 상태 파일 동시성 처리

여러 고루틴이 동시에 상태를 수정할 수 있으므로 mutex로 보호합니다.

```go
type UploadStatus struct {
    // ... 필드들 ...
    Mu sync.Mutex `json:"-"` // JSON 직렬화에서 제외
}

func (us *UploadStatus) AddCompletedPart(partNumber int, eTag string) {
    us.Mu.Lock()
    defer us.Mu.Unlock()
    us.CompletedParts[partNumber] = eTag
}

func (us *UploadStatus) IsPartCompleted(partNumber int) bool {
    us.Mu.Lock()
    defer us.Mu.Unlock()
    _, exists := us.CompletedParts[partNumber]
    return exists
}

func (us *UploadStatus) SaveStatus(statusFilePath string) error {
    us.Mu.Lock()
    defer us.Mu.Unlock()
    data, err := json.MarshalIndent(us, "", "  ")
    if err != nil {
        return err
    }
    return os.WriteFile(statusFilePath, data, 0644)
}
```

---

## 결과 검증

### 테스트 시나리오

```bash
# 1GB 파일 업로드 시작
favus upload large-file.bin --workers 4

# 50% 지점에서 강제 종료
kill -9 $PID

# Resume
favus resume ~/.favus/status/large-file_abc123.upload_status
```

### 검증 결과

| 측정 항목 | 동기화 전 | 동기화 후 |
|---|---:|---:|
| 중복 업로드 | 최대 50% | 0% |
| Resume 성공률 | 95% | 100% |
| 상태 불일치 실패 | 간헐적 발생 | 0건 |

네트워크 장애 시뮬레이션:

- `iptables` 또는 `tc`로 패킷 드롭 → 업로드 중단
- Resume 실행 → `ListParts`로 서버 상태 확인
- 정확히 중단 지점부터 재개

---

## 설계 원칙 정리

### 1) 서버를 SSOT로 삼아라

- 로컬 상태 = 캐시(빠른 접근용)
- 서버 상태 = 진실 원천(Resume 시 동기화)

### 2) 동기화는 Resume 시작 시 한 번만

```go
// Resume 시작 시 동기화 (1회)
srvCompleted := fetchServerCompletedParts(...)
for pn, et := range srvCompleted {
    status.AddCompletedPart(pn, et)
}

// 이후는 로컬 상태만 업데이트 (빈번한 서버 조회 불필요)
```

매 파트마다 `ListParts`를 호출하면 성능 저하가 심합니다. **Resume 시작 시 한 번만 동기화하면 충분**합니다.

### 3) Idempotency(멱등성) 보장

S3 `UploadPart`는 멱등적입니다(같은 파트를 다시 업로드해도 치명적 문제는 없음).  
하지만 비용과 시간 낭비이므로 가능한 피해야 합니다.

---

## 결론

S3 Multipart Upload에는 기본 Resume 기능이 없습니다. 이를 직접 구현하면서 배운 점:

1. 로컬 상태만 신뢰하면 안 된다: 네트워크 장애 시 로컬-서버 불일치 발생
2. 서버가 SSOT: Resume 시 `ListParts`로 서버 상태를 확인하고 동기화
3. 한 번만 동기화: Resume 시작 시 한 번 동기화 후, 이후는 로컬 상태 사용
4. 상태 파일은 캐시 역할: 빠른 재개를 위한 힌트, 최종 진실은 서버

이 패턴은 Multipart Upload뿐 아니라, 클라이언트-서버 간 상태 동기화가 필요한 모든 시스템에 적용할 수 있는 일반적인 원칙입니다.
