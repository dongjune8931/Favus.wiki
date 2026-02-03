> [!Note]
> ###  문제 (Problem)
> 병렬 업로드 환경에서 `Read` 단위로 진행률 이벤트를 전송함에 따라 다음과 같은 성능 저하가 발생함.
> - **이벤트 폭주**: 초당 수천 건의 WebSocket 이벤트 발생
> - **시스템 병목**: 불필요한 네트워크 트래픽 증가 및 클라이언트 측 UI 렌더링 병목 현상 초래
>
> ###  해결 (Solution)
> **200ms 시간 기반 스로틀링(Time-based Throttling) 적용**
> - **전송 제한**: 초당 최대 5회 전송으로 제한.
> - **구현 방식**: 
>   - `lastFlushAt` 타임스탬프를 사용하여 마지막 전송 시점 추적.
>   - 200ms가 경과하지 않았을 경우 전송을 스킵(Skip).
>   - 중간 진행 데이터는 메모리에 누적(`sent += delta`)하고, 스로틀 간격(200ms)마다 최신 상태(`accumulated`)만 WebSocket으로 전송.
>   ```go 
>     func (r *wsReporter) partProgressAdd(part int, delta int64) {
>       pt := r.parts[part]
>       pt.sent += delta // 항상 누적
>
>       // 200ms 미만이면 전송 스킵
>       if time.Since(pt.lastProgressSent) < 200*time.Millisecond {
>           return
>     }
>
>     // 최신 상태 전송
>     wsagent.SendEvent(ctx, r.addr, wsagent.Event{
>         Type: "part_progress",
>         Payload: map[string]any{
>             "part":    part,
>             "percent": float64(pt.sent) / float64(pt.size) * 100,
>             "bps":     calculateBPS(pt.sent, elapsed),
>         },
>     })
>     pt.lastProgressSent = time.Now()
>   }
>
> 선정 근거 (Rationale):
> 벤치마크 테스트를 통해 **200ms**를 최적의 균형점으로 선정함.
> - **100ms**: UI 반응성은 우수하나 트래픽 부하가 여전히 높음.
> - **500ms**: 부하는 적으나 UI 진행바가 뚝뚝 끊기는(덜컥거림) 현상 발생.
> - **200ms**: **시각적 부드러움과 성능 최적화 사이의 최적 구간.**
>
> ### 결과
> - 이벤트 전송량: 초당 ~500,000건 → ~600건 (**약 99% 감소**)
> - 네트워크 사용량: ~195MB → ~244KB (**약 99% 감소**)
> - UI 프레임 드랍 0%, 5fps (200ms) 업데이트로 **자연스러운 실시간 시각화 유지**