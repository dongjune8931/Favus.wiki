# Worker Pool 기반 병렬 Multipart Upload
## Executive Summary
### 문제

Multipart Upload를 순차적으로 처리할 경우,

- 파트 수가 많아질수록 업로드 시간이 급격히 증가하고
- 단일 연결만 사용되어 네트워크 대역폭을 충분히 활용하지 못했습니다.

### 해결

- 파일을 Part 단위로 분할하고 **Goroutine 기반 Worker Pool**을 적용해 병렬 업로드 수행
- 채널(`jobs / results / errs`)을 이용해 **동시성 제어 및 실패 전파 구조 설계**
- 파트별 Exponential Backoff 재시도 및 ETag 수집 후 Complete 단계 연결
- **워커 수(1, 2, 4, 8…)별 성능 실험**을 통해 최적 동시성 수준 도출

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/39dc132e-a28a-4e91-b54c-94a9943e45c0" />

### 결과

- 순차 업로드 대비 **최대 2.81배 처리량 향상**
- 워커 4~5개 구간에서 **최적 성능 확인**
- 과도한 병렬화 시 성능 정체/하락도 실험으로 검증
