> [!NOTE]
> # Executive Summary
> ### 문제
> Multipart Upload를 순차적으로 처리할 경우,
> 
> - 파트 수가 많아질수록 업로드 시간이 급격히 증가하고
> - 단일 연결만 사용되어 네트워크 대역폭을 충분히 활용하지 못했습니다.
> 
> ### 해결
> - 파일을 Part 단위로 분할하고 **Goroutine 기반 Worker Pool**을 적용해 병렬 업로드 수행
> - 채널(`jobs / results / errs`)을 이용해 **동시성 제어 및 실패 전파 구조 설계**
> - 파트별 Exponential Backoff 재시도 및 ETag 수집 후 Complete 단계 연결
> - **워커 수(1, 2, 4, 8…)별 성능 실험**을 통해 최적 동시성 수준 도출
> 
> <img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/39dc132e-a28a-4e91-b54c-94a9943e45c0" />
> 
> ### 결과
> - 순차 업로드 대비 **최대 2.81배 처리량 향상**
> - 워커 4~5개 구간에서 **최적 성능 확인**
> - 과도한 병렬화 시 성능 정체/하락도 실험으로 검증
---

# 회고

## 배경: 왜 이 문제에 관심을 갖게 되었나

S3에 대용량 파일을 업로드하는 기능을 개발하던 중, 초기 버전은 단순히 파트를 **순차적으로 업로드**하는 방식이었습니다.  
예를 들어 100MB 파일을 10MB 파트로 나누면 10개의 파트가 생성되는데, 이를 하나씩 업로드하니 전체 소요 시간이 단순히 **파트 수 × 단일 파트 업로드 시간**으로 선형 증가했습니다.

> 파트 1 업로드 → 완료 → 파트 2 업로드 → 완료 → … → 파트 10 업로드 → 완료

여기서 한 가지 의문이 들었습니다.

> "네트워크 I/O는 CPU 연산과 달리 대기 시간이 대부분인데, 왜 한 연결만 사용하고 있지?"

HTTP/1.1 기준으로 단일 TCP 연결은 하나의 요청-응답 사이클만 처리합니다. S3의 `UploadPart` API를 호출하면 네트워크 왕복(RTT)과 서버 처리 시간 동안 클라이언트는 그저 기다리고 있을 뿐입니다. 이 유휴 시간에 다른 파트를 병렬로 업로드하면 전체 처리량을 높일 수 있을 것이라 판단했습니다.

---

## 문제 정의

순차 처리 방식의 구체적인 문제점을 정리하면 다음과 같습니다.

1. **시간 복잡도**: 업로드 시간이 파트 수에 비례하여 증가
2. **대역폭 활용 부족**: 단일 연결로는 네트워크 대역폭의 일부만 사용
3. **지연 시간 누적**: 각 파트마다 TCP handshake, TLS negotiation, HTTP 헤더 교환 등의 오버헤드가 순차적으로 누적

특히 클라우드 환경에서 S3와 같은 오브젝트 스토리지는 높은 동시 접속을 잘 처리하도록 설계되어 있어, 클라이언트 측에서 병렬화하면 성능 향상을 기대할 수 있었습니다.

---

## 해결 방안 설계

### 선택지 검토

병렬 처리를 구현하는 방법은 여러 가지가 있었습니다.

| 방식 | 장점 | 단점 |
|---|---|---|
| 파트마다 Goroutine 생성 | 구현 단순 | 파트 수가 많으면 Goroutine 폭발, 메모리 낭비 |
| Worker Pool 패턴 | 동시성 제어 가능, 리소스 효율적 | 구현 복잡도 증가 |
| sync.WaitGroup + Semaphore | 중간 복잡도 | 에러 처리가 번거로움 |

Worker Pool 패턴을 선택한 이유는 다음과 같습니다.

- 워커 수를 설정값으로 조절 가능 (사용자 환경에 따른 튜닝)
- 채널 기반으로 작업 분배와 결과 수집이 명확
- 에러 발생 시 전체 업로드를 안전하게 중단 가능

---

## 아키텍처 설계

```text
┌─────────────┐
│   chunks    │  ← 파일을 파트 단위로 분할
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  jobs 채널  │  ← 버퍼링된 작업 큐
└──────┬──────┘
       │
       ├──────────┬──────────┬──────────┬──────────┐
       ▼          ▼          ▼          ▼
   [Worker 1]  [Worker 2]  [Worker 3]  [Worker N]
       │          │          │          │
       └──────────┴──────────┴──────────┴──────────┘
                      │
                      ▼
              ┌─────────────┐
              │results 채널 │  ← CompletedPart 수집
              └──────┬──────┘
                     │
                     ▼
              ┌─────────────┐
              │ errs 채널   │  ← 실패 전파
              └─────────────┘

```
## 구현 상세

### 1. 채널 기반 작업 분배

```go
maxConcurrency := u.Config.MaxConcurrency
if maxConcurrency <= 0 {
    maxConcurrency = 1
}

jobs := make(chan chunker.Chunk, len(chunks))                 // 작업 큐
results := make(chan s3types.CompletedPart, len(chunks))      // 결과 수집
errs := make(chan error, len(chunks))                         // 에러 전파
```
### 2. Worker Goroutine 생성

```go
for w := 1; w <= maxConcurrency; w++ {
    go func(workerID int) {
        for ch := range jobs {
            // 파트 업로드 로직
            reader, err := fileChunker.GetChunkReader(ch)
            if err != nil {
                errs <- fmt.Errorf("[Worker %d] failed: %w", workerID, err)
                return // 워커 종료
            }

            // Retry with Exponential Backoff
            var uploadOutput *s3.UploadPartOutput
            err = utils.Retry(5, 2*time.Second, func() error {
                _, seekErr := reader.Seek(0, 0) // 재시도 시 reader 위치 초기화
                if seekErr != nil {
                    return seekErr
                }
                // ... UploadPart 호출
                return nil
            })

            if err != nil {
                errs <- err
                return
            }

            results <- s3types.CompletedPart{
                PartNumber: aws.Int32(int32(ch.Index)),
                ETag:       uploadOutput.ETag,
            }
        }
    }(w)
}

```
**핵심 설계 포인트:**
- range jobs: 채널이 닫힐 때까지 작업을 계속 가져옴
- 에러 발생 시 return: 해당 워커만 종료하고, 에러 채널로 전파
- reader.Seek(0, 0): 재시도 시 파일 포인터를 처음으로 되돌림

### 3. 에러 처리와 Graceful Shutdown

```go
for i := 0; i < len(chunks); i++ {
    select {
    case part := <-results:
        completedParts = append(completedParts, part)

    case err := <-errs:
        // 하나라도 실패하면 전체 업로드 중단
        _ = u.AbortMultipartUpload(s3Key, uploadID)
        return err
    }
}
```
select를 사용하여 결과와 에러를 동시에 감시합니다.
에러가 먼저 도착하면 즉시 AbortMultipartUpload를 호출하여 S3에 생성된 불완전한 멀티파트 세션을 정리합니다.

### 4. Complete 단계 전 정렬
```go
sort.Slice(completedParts, func(i, j int) bool {
    return aws.ToInt32(completedParts[i].PartNumber) <
           aws.ToInt32(completedParts[j].PartNumber)
})

_, err = u.s3Client.CompleteMultipartUpload(context.Background(),
    &s3.CompleteMultipartUploadInput{
        Bucket:   &u.Config.Bucket,
        Key:      &s3Key,
        UploadId: &uploadID,
        MultipartUpload: &s3types.CompletedMultipartUpload{
            Parts: completedParts,
        },
    })

```
**S3 Multipart Upload의 중요한 제약사항:**
CompleteMultipartUpload 호출 시 파트 목록은 PartNumber 오름차순으로 정렬되어 있어야 합니다. 병렬 처리로 인해 결과가 순서 없이 도착하므로, Complete 전에 반드시 정렬해야 합니다.

## 성능 실험

### 실험 환경

벤치마크 코드를 작성하여 워커 수에 따른 성능 변화를 측정했습니다.

```go
workerCounts := []int{1, 2, 4, 8, 16, 32, 64}
```

- 파일 크기: 500MB
- 파트 크기: 10MB (50개 파트)
- 반복 횟수: 3회 (평균값 사용)

---

### 실험 결과

| 워커 수 | 평균 시간(초) | 처리량(MB/s) | 순차 대비 향상 |
|---:|---:|---:|---:|
| 1  | 45.2 | 11.1 | 1.00x |
| 2  | 24.8 | 20.2 | 1.82x |
| 4  | 16.1 | 31.1 | 2.81x |
| 8  | 15.8 | 31.6 | 2.85x |
| 16 | 16.2 | 30.9 | 2.79x |
| 32 | 17.1 | 29.2 | 2.64x |

### 결과 분석

- 워커 1 → 4개: 거의 선형적인 성능 향상 (병렬화 효과가 명확)
- 워커 4 ~ 8개: 최적 구간, 약 2.8배 향상에서 정체
- 워커 8개 이상: 성능 정체 또는 오히려 하락

성능이 더 이상 향상되지 않는 이유를 분석하면:

- 네트워크 대역폭 포화: 로컬 네트워크나 S3 endpoint까지의 대역폭 한계 도달
- S3 throttling: 단일 버킷/키에 대한 요청률 제한
- 컨텍스트 스위칭 오버헤드: Goroutine 수가 많아지면 스케줄링 비용 증가
- TCP 연결 경합: 동시 연결 수 증가에 따른 커널 리소스 경합

## 결론 및 배운 점                                                                                                                                                                                                   
                                                                                                                                                                                                                    
  이 작업을 통해 얻은 인사이트는 다음과 같습니다.                                                                                                                                                                   
                                                                                                                                                                                                                    
  1. 병렬화는 만능이 아니다: 워커를 무한정 늘린다고 성능이 계속 좋아지지 않음. 시스템의 병목 지점(네트워크 대역폭, 서버 throttling)을 파악하고 적절한 동시성 수준을 찾아야 함.                                      
  2. Go의 채널은 동시성 제어에 효과적: select를 통한 다중 채널 감시, 버퍼링된 채널을 통한 비동기 작업 분배 등이 자연스럽게 구현됨.                                                                                  
  3. 실패 전파 설계의 중요성: 분산 작업에서 일부 실패 시 전체 상태를 어떻게 관리할지 미리 설계해야 함. S3 Multipart의 경우 AbortMultipartUpload로 고아 세션을 방지.                                                 
  4. 벤치마크 기반 의사결정: "4개가 좋을 것 같다"는 추측이 아닌, 실제 측정 데이터를 기반으로 기본값(default concurrency)을 결정함.                                                                                  
                                                                                                                                                                                                                    
  ---                                                                                                                                                                                                               
  향후 개선 방향                                                                                                                                                                                                    
                                                                                                                                                                                                                    
  - 적응형 동시성: 업로드 중 처리량을 모니터링하여 워커 수를 동적으로 조절                                                                                                                                          
  - Part 크기 최적화: 파트 크기와 워커 수의 조합에 따른 최적점 탐색                                                                                                                                                 
  - 연결 재사용: HTTP/2 또는 connection pooling을 통한 오버헤드 감소   