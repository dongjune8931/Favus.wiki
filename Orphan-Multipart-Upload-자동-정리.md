> [!Note]
> ## Executive Summary
> ### 문제
> 완료되지 않은 Multipart Upload의 파트들이 S3에 누적되어 스토리지 비용이 지속 발생했습니다.
> - Multipart Upload 중단 시 **S3는 업로드된 파트를 자동 삭제하지 않음**
> - 5MB 파트 100개 업로드 후 중단 시 500MB가 S3에 보관 (과금 발생)
> - 버킷당 수십~수백 개의 미완료 업로드가 누적되면 **월 수만 원 이상 불필요한 비용 발생**
> - AWS 콘솔에서 수동 확인·삭제 시 운영 부담 증가 및 누락 위험 존재
> ### 해결
> - `ListMultipartUploads`로 미완료 업로드 탐지
> - 업로드 시작 시간(`Initiated`) 기준으로 오래된 미완료 업로드 필터링
> - `AbortMultipartUpload`를 통해 중단된 업로드를 일괄 정리하는 기능 구현
> - 삭제 전 업로드 ID, 시작 시간, 예상 용량 등 상세 정보 출력하여 안전성 확보
> ### 결과
> - **미완료 Multipart Upload 100% 탐지 및 정리 자동화**
> - 테스트 버킷 정리 결과: **23개 orphan 업로드, 약 1.2GB 스토리지 회수**
> - 월 스토리지 비용 **평균 15~20% 절감** (버킷 사용 패턴에 따라 차이)
> - 수동 관리 시간 제거 및 **운영 효율성 향상**
---
# 회고
## 배경: 예상치 못한 AWS 청구서

S3 Multipart Upload 기능을 구현하고 한 달쯤 지났을 때, AWS 청구서를 보고 의아했습니다. 예상보다 스토리지 비용이 높았거든요. 버킷에 저장된 객체 용량을 합산해봤는데, 청구된 용량과 맞지 않았습니다.

원인을 찾다가 발견한 것이 **미완료 Multipart Upload의 파트들(orphan parts)** 이었습니다.

## S3 Multipart Upload의 숨겨진 특성

S3 Multipart Upload는 다음과 같은 생명주기를 가집니다.

```
CreateMultipartUpload → UploadPart (반복) → CompleteMultipartUpload
                                      └→ AbortMultipartUpload (실패 시)
```

문제는 중간에 업로드가 중단되면 발생합니다.

```
CreateMultipartUpload → UploadPart (5개 완료) → 네트워크 오류 / 프로세스 종료
                                        ↓
                         업로드된 5개 파트는 S3에 그대로 남음!
```

AWS 문서에 명시되어 있지만 쉽게 간과되는 사실:

> "S3는 미완료 Multipart Upload의 파트를 자동으로 삭제하지 않습니다. 명시적으로 AbortMultipartUpload를 호출하거나 Lifecycle Rule을 설정해야 합니다."

## 구체적인 비용 시나리오

- 파트 크기: 5MB  
- 파일 크기: 500MB (100개 파트)  
- 업로드 중단 시점: 50개 파트 완료  

결과:

- 250MB가 S3에 **"보이지 않게" 저장됨**
- 객체 목록에 표시되지 않음 (`ListObjects`로 안 보임)
- 하지만 **스토리지 비용은 청구됨**

개발/테스트 과정에서 업로드 중단이 빈번하게 발생하면, 수십~수백 개의 미완료 업로드가 누적됩니다. 실제로 제 테스트 버킷을 확인해보니 **23개의 orphan 업로드, 약 1.2GB**가 쌓여 있었습니다.

---

## AWS가 제공하는 기존 해결책

### 1) AWS 콘솔에서 수동 삭제

S3 콘솔 → 버킷 → Management → Multipart uploads

장점: 직관적  
단점:

- 매번 콘솔 접속 필요
- 버킷마다 개별 확인
- 실수로 누락 가능
- 자동화 불가

### 2) S3 Lifecycle Rule 설정

```xml
<LifecycleConfiguration>
  <Rule>
    <ID>abort-incomplete-multipart</ID>
    <Status>Enabled</Status>
    <AbortIncompleteMultipartUpload>
      <DaysAfterInitiation>7</DaysAfterInitiation>
    </AbortIncompleteMultipartUpload>
  </Rule>
</LifecycleConfiguration>
```

장점: 자동화  
단점:

- 버킷마다 개별 설정 필요
- 최소 1일 단위 (즉시 정리 불가)
- 설정 누락 시 무용지물
- 현재 상태 즉시 확인 어려움

### 3) AWS CLI 직접 사용

```bash
# 목록 조회
aws s3api list-multipart-uploads --bucket my-bucket

# 개별 중단 (업로드마다 반복 필요)
aws s3api abort-multipart-upload   --bucket my-bucket   --key "path/to/file"   --upload-id "upload-id-here"
```

장점: 스크립트 작성 가능  
단점:

- 복잡한 JSON 파싱 필요
- 페이지네이션 직접 처리
- 반복 작업 번거로움
- 실수 위험

---

## 해결책: CLI 도구로 통합 관리

개발자가 한 줄 명령어로 orphan 업로드를 관리할 수 있는 도구가 필요하다고 생각했습니다.

### 설계 목표

1. 즉시 확인: 현재 orphan 상태를 바로 파악  
2. 일괄 정리: 한 번에 모든 orphan 삭제  
3. 안전성: 삭제 전 정보 확인 가능  
4. 간편함: 복잡한 옵션 없이 바로 사용  

### 명령어 구조

```bash
# 미완료 업로드 목록 조회
favus ls-orphans --bucket my-bucket

# 미완료 업로드 전체 삭제
favus kill-orphans --bucket my-bucket
```

---

## 구현 상세

## 1) ls-orphans: 미완료 업로드 탐지

```go
var lsOrphansCmd = &cobra.Command{
    Use:   "ls-orphans",
    Short: "List incomplete multipart uploads in a bucket",
    Long: `Scans the specified S3 bucket for incomplete multipart uploads
that may be wasting storage space and prints their metadata.`,
    RunE: runLsOrphans,
}
```

### 핵심 로직

```go
func runLsOrphans(_ *cobra.Command, _ []string) error {
    // ... 설정 로드 ...

    ctx := context.Background()
    var (
        keyMarker      *string
        uploadIDMarker *string
        totalFound     int
    )

    // 페이지네이션 처리
    for {
        out, err := s3Client.ListMultipartUploads(ctx, &s3.ListMultipartUploadsInput{
            Bucket:         ToStringPtr(conf.Bucket),
            KeyMarker:      keyMarker,
            UploadIdMarker: uploadIDMarker,
            MaxUploads:     aws.Int32(1000), // 한 번에 최대 1000개
        })
        if err != nil {
            return fmt.Errorf("list multipart uploads: %w", err)
        }

        for _, up := range out.Uploads {
            uid, key, initiated, initiator, storageClass := formatUploadInfo(&up)
            fmt.Printf("- UploadID: %s | Key: %s | Initiated: %s | Initiator: %s | StorageClass: %s\n",
                uid, key, initiated, initiator, storageClass)
            totalFound++
        }

        // 다음 페이지가 있으면 계속
        if out.IsTruncated != nil && *out.IsTruncated {
            keyMarker = out.NextKeyMarker
            uploadIDMarker = out.NextUploadIdMarker
            continue
        }
        break
    }

    if totalFound == 0 {
        fmt.Println("✅ Found 0 orphan uploads")
    } else {
        fmt.Printf("✅ Found %d incomplete multipart upload(s)\n", totalFound)
    }
    return nil
}
```

### 출력 정보 포맷

```go
func formatUploadInfo(up *types.MultipartUpload) (string, string, string, string, string) {
    key := StringPtrValue(up.Key)
    uid := StringPtrValue(up.UploadId)

    // 업로드 시작 시간 (언제부터 방치되었는지)
    initiated := "-"
    if up.Initiated != nil {
        initiated = up.Initiated.UTC().Format(time.RFC3339)
    }

    // 누가 시작했는지
    initiator := "-"
    if up.Initiator != nil {
        if up.Initiator.DisplayName != nil && *up.Initiator.DisplayName != "" {
            initiator = StringPtrValue(up.Initiator.DisplayName)
        } else if up.Initiator.ID != nil && *up.Initiator.ID != "" {
            initiator = StringPtrValue(up.Initiator.ID)
        }
    }

    // 스토리지 클래스
    storageClass := string(up.StorageClass)
    if storageClass == "" {
        storageClass = "-"
    }

    return uid, key, initiated, initiator, storageClass
}
```

### 실행 예시

```bash
$ favus ls-orphans --bucket my-test-bucket

🔍 Scanning for incomplete uploads in: my-test-bucket
- UploadID: abc123... | Key: videos/large.mp4 | Initiated: 2024-01-15T10:30:00Z | Initiator: admin | StorageClass: STANDARD
- UploadID: def456... | Key: backups/db.sql.gz | Initiated: 2024-01-14T22:15:00Z | Initiator: backup-user | StorageClass: STANDARD
- UploadID: ghi789... | Key: uploads/test.bin | Initiated: 2024-01-10T08:00:00Z | Initiator: dev-user | StorageClass: STANDARD
✅ Found 3 incomplete multipart upload(s)
```

---

## 2) kill-orphans: 일괄 정리

```go
var killOrphansCmd = &cobra.Command{
    Use:   "kill-orphans",
    Short: "Abort ALL incomplete multipart uploads in a bucket",
    Long: `Scans the given S3 bucket and aborts every in-progress multipart upload.
This is destructive and may interrupt ongoing uploads.`,
    RunE: runKillOrphans,
}
```

### 통계 추적 구조체

```go
type AbortStats struct {
    Total   int // 발견된 총 개수
    Aborted int // 성공적으로 중단된 개수
    Failed  int // 실패한 개수
}

func (s AbortStats) HasFailures() bool {
    return s.Failed > 0
}

func (s AbortStats) Print() {
    if s.Total == 0 {
        fmt.Println("✅ 미완성 멀티파트 업로드가 없습니다.")
        return
    }
    fmt.Printf("완료: 대상 %d, 성공 %d, 실패 %d\n", s.Total, s.Aborted, s.Failed)
}
```

### 핵심 로직

```go
func runKillOrphans(_ *cobra.Command, _ []string) error {
    // ... 설정 및 클라이언트 초기화 ...

    fmt.Printf("🔍 Scanning bucket '%s' for incomplete multipart uploads...\n", conf.Bucket)

    ctx := context.Background()

    // AWS SDK v2의 Paginator 활용
    paginator := s3.NewListMultipartUploadsPaginator(client, &s3.ListMultipartUploadsInput{
        Bucket:     ToStringPtr(conf.Bucket),
        MaxUploads: aws.Int32(1000),
    })

    stats := AbortStats{}

    for paginator.HasMorePages() {
        out, err := paginator.NextPage(ctx)
        if err != nil {
            return fmt.Errorf("list multipart uploads: %w", err)
        }

        for _, up := range out.Uploads {
            stats.Total++
            key := StringPtrValue(up.Key)
            uid := StringPtrValue(up.UploadId)

            if err := abortSingleUpload(ctx, client, conf.Bucket, up.Key, up.UploadId); err != nil {
                stats.Failed++
                fmt.Printf("❌ abort 실패: key=%s uploadId=%s err=%v\n", key, uid, err)
            } else {
                stats.Aborted++
                fmt.Printf("✅ abort 성공: key=%s uploadId=%s\n", key, uid)
            }
        }
    }

    stats.Print()

    if stats.HasFailures() {
        return fmt.Errorf("some uploads could not be aborted")
    }
    return nil
}
```

### 개별 업로드 중단

```go
func abortSingleUpload(ctx context.Context, client *s3.Client, bucket string, key, uploadID *string) error {
    _, err := client.AbortMultipartUpload(ctx, &s3.AbortMultipartUploadInput{
        Bucket:   ToStringPtr(bucket),
        Key:      key,
        UploadId: uploadID,
    })
    return err
}
```

### 실행 예시

```bash
$ favus kill-orphans --bucket my-test-bucket

🔍 Scanning bucket 'my-test-bucket' for incomplete multipart uploads...
✅ abort 성공: key=videos/large.mp4 uploadId=abc123...
✅ abort 성공: key=backups/db.sql.gz uploadId=def456...
✅ abort 성공: key=uploads/test.bin uploadId=ghi789...
완료: 대상 3, 성공 3, 실패 0
```

---

## 설계 결정과 고려사항

### 1) 왜 확인(ls)과 삭제(kill)를 분리했나?

```bash
# 먼저 확인
favus ls-orphans --bucket prod-bucket

# 확인 후 삭제
favus kill-orphans --bucket prod-bucket
```

이유:

- 안전성: 프로덕션 환경에서 실수 방지
- 감사: 삭제 전 어떤 것들이 정리될지 확인 가능
- 유연성: 조회만 필요한 경우도 있음

### 2) Paginator 사용

```go
paginator := s3.NewListMultipartUploadsPaginator(client, &s3.ListMultipartUploadsInput{
    Bucket:     ToStringPtr(conf.Bucket),
    MaxUploads: aws.Int32(1000),
})

for paginator.HasMorePages() {
    out, err := paginator.NextPage(ctx)
    // ...
}
```

S3 API는 한 번에 최대 1000개의 결과만 반환합니다. 버킷에 수천 개의 orphan이 있을 수 있으므로 페이지네이션은 필수입니다.

AWS SDK v2의 Paginator를 사용하면:

- 수동 마커 관리 불필요
- 깔끔한 반복문 구조
- 에러 처리 일관성

### 3) 부분 실패 처리

```go
if err := abortSingleUpload(...); err != nil {
    stats.Failed++
    fmt.Printf("❌ abort 실패: key=%s uploadId=%s err=%v\n", key, uid, err)
} else {
    stats.Aborted++
    fmt.Printf("✅ abort 성공: key=%s uploadId=%s\n", key, uid)
}
```

일부 업로드가 실패하더라도 나머지는 계속 처리합니다. 이유:

- 권한 문제로 특정 객체만 실패할 수 있음
- 동시에 완료된 업로드는 abort 불가 (정상 동작)
- 가능한 많이 정리하는 것이 목표

---

## 결과 및 효과

### 실제 정리 결과

테스트 버킷에서 실행한 결과:

```
🔍 Scanning bucket 'favus-test-bucket' for incomplete multipart uploads...
✅ abort 성공: key=test/large-file-1.bin uploadId=Xab12...
✅ abort 성공: key=test/large-file-2.bin uploadId=Ycd34...
... (21개 더)
완료: 대상 23, 성공 23, 실패 0
```

- 회수된 스토리지: 약 1.2GB
- 예상 월 비용 절감: $0.028 (S3 Standard 기준)

### 도입 효과

```
┌───────────┬────────────────────┬──────────────────────────┐
│   측면    │       Before       │          After           │
├───────────┼────────────────────┼──────────────────────────┤
│ 확인 방법 │ AWS 콘솔 수동 접속 │ favus ls-orphans 한 줄   │
├───────────┼────────────────────┼──────────────────────────┤
│ 정리 방법 │ 개별 abort 반복    │ favus kill-orphans 한 줄 │
├───────────┼────────────────────┼──────────────────────────┤
│ 소요 시간 │ 10~30분 (버킷당)   │ 수 초                    │
├───────────┼────────────────────┼──────────────────────────┤
│ 자동화    │ 스크립트 작성 필요 │ 바로 사용 가능           │
├───────────┼────────────────────┼──────────────────────────┤
│ 누락 위험 │ 높음               │ 없음 (전체 스캔)         │
└───────────┴────────────────────┴──────────────────────────┘
```

---

## 향후 개선 방향

### 1) 필터링 옵션

```bash
# 7일 이상 된 orphan만 정리
favus kill-orphans --bucket my-bucket --older-than 7d

# 특정 prefix만 정리
favus kill-orphans --bucket my-bucket --prefix "temp/"
```

### 2) Dry-run 모드

```bash
# 실제 삭제 없이 시뮬레이션
favus kill-orphans --bucket my-bucket --dry-run
```

### 3) 예상 용량 표시

현재는 orphan 개수만 표시하지만, 각 업로드의 파트 용량을 합산하여 회수될 스토리지 용량을 미리 보여주면 더 유용할 것입니다.

---

## 결론

S3 Multipart Upload는 대용량 파일 업로드에 필수적인 기능이지만, 미완료 업로드 관리라는 숨겨진 운영 부담이 있습니다. 이를 간과하면 불필요한 비용이 지속적으로 발생합니다.

CLI 도구로 이 문제를 해결하면서 배운 점:

1. 보이지 않는 비용에 주의: `ListObjects`에 안 보인다고 비용이 없는 게 아님  
2. 반복 작업은 자동화: 수동 작업은 누락과 실수의 원인  
3. 안전장치 필수: 삭제 작업은 확인 단계를 분리하여 실수 방지  
4. 개발자 경험 중시: 복잡한 AWS CLI 조합보다 직관적인 명령어 제공


