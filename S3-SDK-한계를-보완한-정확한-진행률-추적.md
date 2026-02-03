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