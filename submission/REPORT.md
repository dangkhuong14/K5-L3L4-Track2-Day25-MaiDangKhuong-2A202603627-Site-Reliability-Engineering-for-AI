# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Mai Đăng Khương · MSSV: 2A202603627 · Máy đo (CPU, số lõi, OS, Python): Intel64 Family 6 Model 158 Stepping 10, 12 lõi, Windows 11, Python 3.14.10

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **Availability SLI:** Tỷ lệ request thành công (`status == 200`) trên tổng request (`success_rate = 1.0` trong `results/baseline.json`, mục tiêu SLO ≥ `0.99` trong `30` ngày), đi kèm `good_rate` (thành công và `ttft_ms <= 800 ms`, đạt `1.0`).
- **Latency SLI:** **TTFT** (Time To First Token) của các request thành công, đo ở mức phân vị `p95` (`ttft_ms.p95 = 184.3 ms` trong `results/baseline.json`, mục tiêu SLO ≤ `800 ms`).
- **Lý do tách TTFT và TPOT:** Với giao diện streaming, người dùng cảm nhận độ phản hồi qua **TTFT** (chịu tác động của xếp hàng, retry/backoff, kết nối và xử lý prefill), trong khi **TPOT** (Time Per Output Token, `p50 = 8.5 ms`, `p95 = 8.62 ms` trong `results/baseline.json`) phản ánh tốc độ sinh token và làm tổng thời gian (`total_ms`) tăng tuyến tính theo `output_tokens`. Gộp chung thành một "latency" sẽ khiến request trả lời dài bị đánh đồng với hệ thống chậm, hoặc che giấu lỗi xếp hàng/retry làm TTFT tăng vọt. Tách hai chỉ số giúp chẩn đoán và tối ưu đúng tầng (admission/retry cho TTFT vs decode capacity cho TPOT).

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:
- Từ `results/baseline.requests.jsonl` (`137` bản ghi đều `status == 200`), sắp xếp tăng dần `ttft_ms` và lấy phần tử tại vị trí `min(len - 1, int(0.95 * 137)) = 130` cho kết quả **184.3 ms** (`p50 = 132.6 ms`, `p99 = 292.1 ms`).
- Kết quả khớp chính xác 100% với `ttft_ms.p95 = 184.3` trong `results/baseline.json` (do dùng cùng phương pháp nearest-rank; nếu dùng nội suy tuyến tính có thể lệch nhẹ giữa hai phần tử lân cận).

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
- Với SLO availability `99%` (`0.99`), error budget là `1 - 0.99 = 1%` (`0.01`).
- **Theo phút:** `30 ngày × 24 giờ × 60 phút × 0.01 = 43.200 × 0.01 = 432 phút` downtime/lỗi toàn phần trong 30 ngày.
- **Theo số request lỗi ở 300 req/phút:** Tổng lưu lượng 30 ngày là `300 × 43.200 = 12.960.000` request, nên error budget là `12.960.000 × 0.01 = 129.600` request lỗi.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 168.5 ms / 1.0 | 0.0 / None / 1.0 | 0.8519 / 190.0 ms / 1.0 |
| + `is_retryable` + `max_attempts=3` | 0.9855 / 171.8 ms / 1.275 | 0.0 / None / 3.0 | 0.8519 / 180.2 ms / 1.309 |
| + `backoff_delay` (full jitter, cap 0.35s) | 1.0 / 256.9 ms / 1.29 | 0.0 / None / 3.0 | 0.8765 / 822.8 ms / 1.432 |
| + `CircuitBreaker` (threshold=3, reset=5s) | 1.0 / 235.1 ms / 1.29 | 0.0 / None / 0.13 | 0.8642 / 813.0 ms / 1.296 |
| + `fallback_model="fallback-small"` (`results/chaos.json`) | 1.0 / 234.4 ms / 1.29 | 1.0 / 80.8 ms / 1.13 | 0.8889 / 852.2 ms / 1.556 |

**B2.** Status được retry và lý do:
- **Retry các mã lỗi tạm thời:** `429` (Too Many Requests — hết hạn mức ITPM tạm thời), `500`, `502`, `503`, `504` (lỗi server/gateway/upstream nhất thời hoặc mất kết nối). Khi gặp các lỗi này, thử lại sau một khoảng backoff có jitter có xác suất thành công cao (như `errors` tăng `success_rate` từ `0.7681` lên `1.0`).
- **Không retry các mã `4xx` khác (`400`, `401`, `403`, `404`):** Đây là lỗi phía client mang tính tất định (deterministic). Ví dụ: retry `400` (payload sai) luôn thất bại và nhân tải vô ích; retry `401`/`403` (API key sai hoặc không có quyền) vừa tốn slot/kết nối gateway vừa có thể kích hoạt cơ chế khóa bảo mật ở provider.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Trong `ratelimit`, provider cắt ITPM xuống `15.000` token/phút/key (~`3.47 req/s` với ~72 input tokens/req), trong khi tải vào là `8 req/s`, nên `429` kèm `retry-after` thường ≥ 1 s.
- Nếu chờ đủ `retry-after` không giới hạn, `success_rate` được cứu nhưng thời gian sleep + xử lý vượt xa SLO `TTFT p95 ≤ 800 ms` (kéo `good_rate` xuống). Nếu không chờ (`0 s`, như bước chỉ bật `is_retryable`), `p95 TTFT` thấp (`180.2 ms`) nhưng retry bắn ngay vào bucket đang cạn nên `success_rate` kẹt ở `0.8519`.
- **Lựa chọn:** Tôn trọng `retry-after` cộng jitter nhỏ `[0, 50 ms]` nhưng **đặt trần `0.35 s`** mỗi lần sleep. Nhờ đó ở `results/chaos.json`, `success_rate` tăng lên `0.8889` (`good_rate = 0.8272`), `p95 TTFT = 852.2 ms` (chỉ nhỉnh hơn ngưỡng 800 ms một chút do một số request retry 2 lần), và `fallback_share = 0.0972`.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Provider `main-large` có `6` decode slot, mỗi request 32 output tokens mất thời gian phục vụ $W \approx 0.12 + 31 \times 0.008 \approx 0.37\text{–}0.38\text{ s}$ (công suất tối đa $\approx 6 / 0.38 \approx 15.8\text{ req/s}$).
- Chọn `tenant_rate_per_s = 7.0 req/s` và `tenant_burst = 10`: với 2 tenant hoạt động đồng thời (`shop` 5 req/s + `noisy` bị giới hạn 7 req/s), tổng tải đi qua bucket tối đa ~`12 req/s` < `15.8 req/s`, đảm bảo `shop` không bị rớt bởi rate limit của chính mình trong khi `noisy` bị chặn từ cổng (trả `429`). `tenant_burst = 10` (~1.4 s tích lũy) cho phép hấp thụ dao động Poisson ngắn mà không cho `noisy` xả hàng trăm request cùng lúc.
- Chọn `max_inflight = 10` (6 slot xử lý + tối đa 4 request chờ, giữ thời gian chờ hàng đợi < ~250 ms), đồng thời nếu `recent_p95_ttft_ms > 500 ms` thì siết trần xuống `6` để xả hàng đợi mà vẫn cho request mới đi qua cập nhật lại cửa sổ đo.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- Với bản starter (`results/before/fairness.json`), gateway không giới hạn `noisy` (30 req/s) nên hàng đợi ở provider phình to: `shop` có `success_rate = 0.9444` nhưng `p95 TTFT = 9920.4 ms` (gấp >12 lần SLO 800 ms), khiến `shop.good_rate = 0.1111`; `noisy` có `good_rate = 0.0557` (`p95 = 9878.8 ms`), tổng `all.good_rate = 0.0616`.
- Khi bật `TokenBucket` + `should_shed` (`results/fairness.json`), phần dư của `noisy` bị từ chối sớm (`429`: 226 req, `503`: 5 req) và 1 request vượt ngưỡng in-flight của `shop` trả `503` ngay thay vì chờ hàng đợi. Nhờ hàng đợi luôn nông, **`shop.good_rate` tăng từ `0.1111` lên `0.9722`**, **`shop` p95 TTFT giảm từ `9920.4 ms` xuống `231.7 ms`**, và các request được nhận của `noisy` cũng đạt `p95 TTFT = 278.8 ms` (`noisy.good_rate = 0.2426`).

**C3.** Token bucket khi có nhiều replica và bản production:
- Nếu gateway chạy **3 replica** mà dùng `TokenBucket` trong bộ nhớ từng process, mỗi replica giữ một bucket riêng nên tenant thực tế được phép gửi gấp 3 lần (`3 × 7 = 21 req/s`), phá vỡ mức bảo vệ provider.
- Bản production cần:
  1. **Trạng thái dùng chung nguyên tử (Redis + Lua script):** gộp đọc `tokens`/`last_ts`, tính lượng nạp theo thời gian Redis, trừ token và ghi lại trong một lệnh `EVAL` nguyên tử để tránh race condition giữa các replica.
  2. **Giới hạn theo token (TPM/ITPM/OTPM) thay vì chỉ đếm request:** một request prompt dài 4.000 token tiêu tốn tài nguyên/chi phí gấp ~55 lần request 72 token; bucket nên trừ theo `input_tokens + estimated_output_tokens` (tương tự cơ chế ITPM của provider).

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| Offered (req/s) | Starter goodput / p95 TTFT / good_rate (`results/before/ramp.csv`) | Policy mới goodput / p95 TTFT / good_rate (`results/ramp.csv`) |
|---|---|---|
| 4 | 3.5 / 167.1 ms / 1.0 | 3.5 / 153.5 ms / 1.0 |
| 8 | 6.33 / 200.4 ms / 1.0 | 6.33 / 185.9 ms / 1.0 |
| 12 | 11.83 / 382.0 ms / 1.0 | 11.5 / 325.4 ms / 0.9718 |
| 16 | 16.83 / 783.8 ms / 0.9619 | 16.17 / 362.5 ms / 0.9238 |
| 20 | 7.17 / 1497.9 ms / 0.3707 | 15.67 / 397.7 ms / 0.8103 |
| 24 | 7.5 / 3050.5 ms / 0.3103 | 16.0 / 415.7 ms / 0.6621 |
| 28 | 3.0 / 5080.1 ms / 0.1017 | 16.33 / 440.2 ms / 0.5537 |

- **Đầu gối trước khi sửa:** tại `16 req/s` (`first_step_below_slo_rps = 16`, `max_goodput_rps = 16.83` trong `results/before/ramp_meta.json`). Ngay sau `16 req/s`, hàng đợi phình làm goodput **sụp mạnh** xuống `7.17 req/s` ở bậc 20 và chỉ còn `3.0 req/s` (`p95 = 5080.1 ms`) ở bậc 28.
- **Sau khi sửa:** `TokenBucket` + `should_shed` (`max_inflight = 10`) giữ hàng đợi nông nên **goodput đi ngang (plateau)** quanh `15.67–16.33 req/s` và `p95 TTFT ≤ 440.2 ms` suốt từ 16 đến 28 req/s. Ở bậc `28 req/s`, goodput đạt **`16.33 req/s` = 100% `max_goodput_rps`** (vượt xa ngưỡng 80%). (`first_step_below_slo_rps = 12` do một vài request burst bị shed sớm ở bậc 12).

**D2.** Kiểm Little's law:
- Định luật Little: $L = \lambda \cdot W$, suy ra thông lượng tối đa lý thuyết khi lấp đầy $S = 6$ decode slot của `main-large` là $\lambda_{\max} = S / W$.
- Từ `results/baseline.requests.jsonl`, thời gian phục vụ trung bình đo được là `mean total_ms = 402.4 ms` (`0.4024 s`; `p50 = 396.4 ms`, `min = 352.7 ms`, không tính hàng đợi là `0.12 + 31 × 0.008 = 0.368 s`).
- Thay vào công thức: $\lambda_{\max} = 6 / 0.368 \approx 16.30\text{ req/s}$ (hoặc $6 / 0.4024 \approx 14.91\text{ req/s}$ nếu tính cả overhead HTTP/JSON). Giá trị lý thuyết `14.9–16.3 req/s` khớp sát với `max_goodput_rps = 16.33 req/s` trong `results/ramp_meta.json` (`16.83 req/s` ở `results/before/ramp_meta.json`).

**D3.** Số replica cho 60 req/s và giả định:
- **Giả định:** tải đến theo phân phối Poisson với độ dài prompt/output tương đương baseline (`~72` input tokens, `32` output tokens, $W \approx 0.37\text{–}0.40\text{ s}$); để giữ `good_rate ≥ 0.99` và `p95 TTFT ≤ 800 ms` dưới dao động burst, mỗi replica provider chỉ nên chạy ở mức ~75–80% công suất đỉnh, tức khoảng `12–13 req/s` (như ở bậc `12 req/s` starter đạt `good_rate = 1.0`, `p95 = 382 ms`).
- **Provider (`main-large`):** $60 / 12.5 = 4.8 \Rightarrow$ cần tối thiểu **5 replica** để gánh tải, cộng 1 replica dự phòng N+1 khi deploy/sự cố = **6 replica provider**.
- **Gateway:** gateway chỉ làm I/O nhẹ (auth, bucket, proxy SSE), một instance xử lý được >100 req/s, nên cần **2–3 replica gateway** phía sau load balancer để đảm bảo HA (không có single point of failure) kết hợp Redis dùng chung cho `TokenBucket`.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
