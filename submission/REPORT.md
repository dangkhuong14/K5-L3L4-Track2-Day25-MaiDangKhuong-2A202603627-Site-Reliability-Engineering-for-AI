# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Mai Đăng Khương · MSSV: 2A202603627 · Máy đo (CPU, số lõi, OS, Python): Intel64 Family 6 Model 158 Stepping 10, 12 lõi, Windows 11, Python 3.14.10

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **Availability SLI:** Tỷ lệ request thành công (`status == 200`) trên tổng request (`success_rate = 1.0` trong `results/baseline.json`, mục tiêu SLO ≥ `0.99` trong `30` ngày), đi kèm `good_rate` (thành công và `ttft_ms <= 800 ms`, đạt `1.0`).
- **Latency SLI:** **TTFT** (Time To First Token) của các request thành công, đo ở mức phân vị `p95` (`ttft_ms.p95 = 181.0 ms` trong `results/baseline.json`, mục tiêu SLO ≤ `800 ms`).
- **Lý do tách TTFT và TPOT:** Với giao diện streaming, người dùng cảm nhận độ phản hồi qua **TTFT** (chịu tác động của xếp hàng, retry/backoff, kết nối và xử lý prefill), trong khi **TPOT** (Time Per Output Token, `p50 = 8.52 ms`, `p95 = 8.61 ms` trong `results/baseline.json`) phản ánh tốc độ sinh token và làm tổng thời gian (`total_ms`) tăng tuyến tính theo `output_tokens`. Gộp chung thành một "latency" sẽ khiến request trả lời dài bị đánh đồng với hệ thống chậm, hoặc che giấu lỗi xếp hàng/retry làm TTFT tăng vọt. Tách hai chỉ số giúp chẩn đoán và tối ưu đúng tầng (admission/retry cho TTFT vs decode capacity cho TPOT).

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:
- Từ `results/baseline.requests.jsonl` (`137` bản ghi đều `status == 200`), sắp xếp tăng dần `ttft_ms` và lấy phần tử tại vị trí `min(len - 1, int(0.95 * 137)) = 130` cho kết quả **181.0 ms** (`p50 = 138.3 ms`, `p99 = 271.8 ms`).
- Kết quả khớp chính xác 100% với `ttft_ms.p95 = 181.0` trong `results/baseline.json` (do dùng cùng phương pháp nearest-rank; nếu dùng nội suy tuyến tính có thể lệch nhẹ giữa hai phần tử lân cận).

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
| + `fallback_model="fallback-small"` (`results/chaos.json`) | 1.0 / 233.5 ms / 1.29 | 1.0 / 92.4 ms / 1.13 | 0.8765 / 858.2 ms / 1.444 |

**B2.** Status được retry và lý do:
- **Retry các mã lỗi tạm thời:** `429` (Too Many Requests — hết hạn mức ITPM tạm thời), `500`, `502`, `503`, `504` (lỗi server/gateway/upstream nhất thời hoặc mất kết nối). Khi gặp các lỗi này, thử lại sau một khoảng backoff có jitter có xác suất thành công cao (như `errors` tăng `success_rate` từ `0.7681` lên `1.0`).
- **Không retry các mã `4xx` khác (`400`, `401`, `403`, `404`):** Đây là lỗi phía client mang tính tất định (deterministic). Ví dụ: retry `400` (payload sai) luôn thất bại và nhân tải vô ích; retry `401`/`403` (API key sai hoặc không có quyền) vừa tốn slot/kết nối gateway vừa có thể kích hoạt cơ chế khóa bảo mật ở provider.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Trong `ratelimit`, provider cắt ITPM xuống `15.000` token/phút/key (~`3.47 req/s` với ~72 input tokens/req), trong khi tải vào là `8 req/s`, nên `429` kèm `retry-after` thường ≥ 1 s.
- Nếu chờ đủ `retry-after` không giới hạn, `success_rate` được cứu nhưng thời gian sleep + xử lý vượt xa SLO `TTFT p95 ≤ 800 ms` (kéo `good_rate` xuống). Nếu không chờ (`0 s`, như bước chỉ bật `is_retryable`), `p95 TTFT` thấp (`180.2 ms`) nhưng retry bắn ngay vào bucket đang cạn nên `success_rate` kẹt ở `0.8519`.
- **Lựa chọn:** Tôn trọng `retry-after` cộng jitter nhỏ `[0, 50 ms]` nhưng **đặt trần `0.35 s`** mỗi lần sleep. Nhờ đó ở `results/chaos.json`, `success_rate` tăng lên `0.8765` (`good_rate = 0.8025`), `p95 TTFT = 858.2 ms`, `amplification = 1.444`, và `fallback_share = 0.0423`.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Provider `main-large` có `6` decode slot, mỗi request 32 output tokens mất thời gian phục vụ $W \approx 0.12 + 31 \times 0.008 \approx 0.368\text{ s}$ (công suất tối đa $\approx 6 / 0.368 \approx 16.3\text{ req/s}$).
- Chọn `tenant_rate_per_s = 9.5 req/s` và `tenant_burst = 16`: đủ lớn để một tenant bình thường chạy ở `8 req/s` (`baseline`) với dao động Poisson không bị rớt (`success_rate = 1.0`), đồng thời khi `noisy` spam `30 req/s` cùng `shop` `5 req/s` (`fairness`), `noisy` bị chặn xuống `9.5 req/s` nên tổng tải ~`14.5 req/s` vẫn nằm trong vùng công suất provider (~15–16 req/s).
- Chọn `max_inflight = 10` (6 slot xử lý + tối đa 4 request chờ, giữ thời gian chờ hàng đợi < ~250 ms), đồng thời nếu `recent_p95_ttft_ms > 500 ms` thì siết trần xuống `6` để xả hàng đợi mà vẫn cho request mới đi qua cập nhật lại cửa sổ đo.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- Với bản starter (`results/before/fairness.json`), gateway không giới hạn `noisy` (30 req/s) nên hàng đợi ở provider phình to: `shop` có `success_rate = 0.9444` nhưng `p95 TTFT = 9920.4 ms` (gấp >12 lần SLO 800 ms), khiến `shop.good_rate = 0.1111`; `noisy` có `good_rate = 0.0557` (`p95 = 9878.8 ms`), tổng `all.good_rate = 0.0616`.
- Khi bật `TokenBucket` + `should_shed` (`results/fairness.json`), phần dư của `noisy` bị từ chối sớm (`429`: 195 req, `503`: 10 req) và 2 request vượt ngưỡng in-flight của `shop` trả `503` ngay thay vì chờ hàng đợi. Nhờ hàng đợi luôn nông, **`shop.good_rate` tăng từ `0.1111` lên `0.9444`**, **`shop` p95 TTFT giảm từ `9920.4 ms` xuống `267.2 ms`**, và các request được nhận của `noisy` cũng đạt `p95 TTFT = 335.8 ms` (`noisy.good_rate = 0.3279`).

**C3.** Token bucket khi có nhiều replica và bản production:
- Nếu gateway chạy **3 replica** mà dùng `TokenBucket` trong bộ nhớ từng process, mỗi replica giữ một bucket riêng nên tenant thực tế được phép gửi gấp 3 lần (`3 × 9.5 = 28.5 req/s`), phá vỡ mức bảo vệ provider.
- Bản production cần:
  1. **Trạng thái dùng chung nguyên tử (Redis + Lua script):** gộp đọc `tokens`/`last_ts`, tính lượng nạp theo thời gian Redis, trừ token và ghi lại trong một lệnh `EVAL` nguyên tử để tránh race condition giữa các replica.
  2. **Giới hạn theo token (TPM/ITPM/OTPM) thay vì chỉ đếm request:** một request prompt dài 4.000 token tiêu tốn tài nguyên/chi phí gấp ~55 lần request 72 token; bucket nên trừ theo `input_tokens + estimated_output_tokens` (tương tự cơ chế ITPM của provider).

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| Offered (req/s) | Starter goodput / p95 TTFT / good_rate (`results/before/ramp.csv`) | Policy mới goodput / p95 TTFT / good_rate (`results/ramp.csv`) |
|---|---|---|
| 4 | 3.5 / 167.1 ms / 1.0 | 3.5 / 167.5 ms / 1.0 |
| 8 | 6.33 / 200.4 ms / 1.0 | 6.33 / 191.4 ms / 1.0 |
| 12 | 11.83 / 382.0 ms / 1.0 | 11.5 / 337.7 ms / 0.9718 |
| 16 | 16.83 / 783.8 ms / 0.9619 | 16.0 / 373.6 ms / 0.9143 |
| 20 | 7.17 / 1497.9 ms / 0.3707 | 15.67 / 389.7 ms / 0.8103 |
| 24 | 7.5 / 3050.5 ms / 0.3103 | 15.83 / 434.5 ms / 0.6552 |
| 28 | 3.0 / 5080.1 ms / 0.1017 | 16.5 / 442.4 ms / 0.5593 |

- **Đầu gối trước khi sửa:** tại `16 req/s` (`first_step_below_slo_rps = 16`, `max_goodput_rps = 16.83` trong `results/before/ramp_meta.json`). Ngay sau `16 req/s`, hàng đợi phình làm goodput **sụp mạnh** xuống `7.17 req/s` ở bậc 20 và chỉ còn `3.0 req/s` (`p95 = 5080.1 ms`) ở bậc 28.
- **Sau khi sửa:** `TokenBucket` + `should_shed` (`max_inflight = 10`) giữ hàng đợi nông nên **goodput đi ngang (plateau)** quanh `15.67–16.5 req/s` và `p95 TTFT ≤ 442.4 ms` suốt từ 16 đến 28 req/s. Ở bậc `28 req/s`, goodput đạt **`16.5 req/s` = 100% `max_goodput_rps`** (vượt xa ngưỡng 80%). (`first_step_below_slo_rps = 12` do một vài request burst bị shed sớm ở bậc 12).

**D2.** Kiểm Little's law:
- Định luật Little: $L = \lambda \cdot W$, suy ra thông lượng tối đa lý thuyết khi lấp đầy $S = 6$ decode slot của `main-large` là $\lambda_{\max} = S / W$.
- Từ `results/baseline.requests.jsonl`, thời gian phục vụ trung bình đo được là `mean total_ms = 403.5 ms` (`0.4035 s`; thời gian lý thuyết không tính overhead HTTP là `0.12 + 31 × 0.008 = 0.368 s`).
- Thay vào công thức: $\lambda_{\max} = 6 / 0.368 \approx 16.30\text{ req/s}$ (hoặc $6 / 0.4035 \approx 14.87\text{ req/s}$ nếu tính cả overhead HTTP/JSON). Giá trị lý thuyết `14.9–16.3 req/s` khớp sát với `max_goodput_rps = 16.5 req/s` trong `results/ramp_meta.json` (`16.83 req/s` ở `results/before/ramp_meta.json`).

**D3.** Số replica cho 60 req/s và giả định:
- **Giả định:** tải đến theo phân phối Poisson với độ dài prompt/output tương đương baseline (`~72` input tokens, `32` output tokens, $W \approx 0.37\text{–}0.40\text{ s}$); để giữ `good_rate ≥ 0.99` và `p95 TTFT ≤ 800 ms` dưới dao động burst, mỗi replica provider chỉ nên chạy ở mức ~75–80% công suất đỉnh, tức khoảng `12–13 req/s` (như ở bậc `12 req/s` starter đạt `good_rate = 1.0`, `p95 = 382 ms`).
- **Provider (`main-large`):** $60 / 12.5 = 4.8 \Rightarrow$ cần tối thiểu **5 replica** để gánh tải, cộng 1 replica dự phòng N+1 khi deploy/sự cố = **6 replica provider**.
- **Gateway:** gateway chỉ làm I/O nhẹ (auth, bucket, proxy SSE), một instance xử lý được >100 req/s, nên cần **2–3 replica gateway** phía sau load balancer để đảm bảo HA (không có single point of failure) kết hợp Redis dùng chung cho `TokenBucket`.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule (`submission/alerts.json`, `results/alerts.json`):
Với SLO 99% trong `30 ngày = 720 giờ` (error budget `1%`), công thức `% budget tiêu = burn_rate × (long_window_h / 720)`:
- **`page-fast` (`severity: page`, `long = 60m`, `short = 5m`, `burn_rate = 14.4`):** Tiêu $14.4 \times (1 / 720) = \mathbf{2\%}$ budget trong 1 giờ. Trên mô phỏng, rule bắn cho `fast_burn` sau `34 phút` (`page_delay_min = 34`), bỏ qua hoàn toàn `blip` (3 phút) và 6 spike 1 phút (`noise_pages = 0`).
- **`page-slow` (`severity: page`, `long = 360m`, `short = 30m`, `burn_rate = 6.0`):** Tiêu $6.0 \times (6 / 720) = \mathbf{5\%}$ budget trong 6 giờ. Bắt `slow_burn` sau `273 phút` (`page_delay_min = 273`), không page `chronic` (`error_ratio = 0.02` tương ứng burn rate `2.0 < 6.0`).
- **`ticket-chronic` (`severity: ticket`, `long = 4320m / 3 ngày`, `short = 360m / 6h`, `burn_rate = 1.0`):** Tiêu $1.0 \times (72 / 720) = \mathbf{10\%}$ budget trong 3 ngày. Ghi nhận `chronic` sau `2200 phút` (`ticket_delay_min = 2200`) mà không đánh thức on-call (`chronic_paged = false`).

**E2.** Runbook cảnh báo `page-fast`:
- **Triệu chứng:** Cảnh báo `page-fast` kích hoạt khi tỷ lệ lỗi vượt `14.4×` budget (≥ ~14.4% lỗi) đồng thời ở cửa sổ 60 phút và 5 phút. Người dùng gặp lỗi `502/503/429` hoặc TTFT > 800 ms.
- **Dashboard & log cần kiểm tra:** Mở log JSON gateway (`results/*.requests.jsonl`) và span OTel (`*.spans.jsonl`), lọc 5 phút gần nhất theo các trường: `status`, `reason` (`provider_503`, `breaker_open`, `tenant_rate_limit`, `shed`), `model`, `fallback`, `attempts`, `ttft_ms`, `tenant`, `correlation_id` (`trace_id`), `gen_ai.response.model`.
- **Các bước giảm thiểu theo thứ tự:**
  1. Nếu `reason` là `provider_503`/`504` trên `main-large`: kiểm tra trạng thái `CircuitBreaker`; nếu provider sập hoặc chập chờn kéo dài, chủ động chuyển lưu lượng sang `fallback-small` (`fallback = true`).
  2. Nếu `429` tăng đột biến ở một `tenant`: siết `tenant_rate_per_s` / `tenant_burst` cho tenant ồn để bảo vệ `shop` và `bank`.
  3. Nếu `ttft_ms` tăng do nghẽn slot: hạ `max_inflight` để bật load shedding sớm (`503`), tránh xếp hàng dây chuyền.
  4. Kiểm tra `/readyz` và `/healthz`; tách replica lỗi khỏi load balancer.
- **Escalate:** Nếu sau 15 phút áp dụng fallback + shedding mà tỷ lệ lỗi toàn cục vẫn > 5% hoặc `fallback-small` cũng suy giảm, escalate lên Provider Support / Tech Lead và cập nhật status page.
- **Đóng cảnh báo (Close):** Khi burn rate cửa sổ 5 phút giảm xuống dưới `14.4×`, `success_rate ≥ 0.99` và `p95 TTFT ≤ 800 ms` duy trì ổn định tối thiểu 15 phút; mở ticket viết postmortem.

**E3.** Postmortem sự cố `fast_burn` (không đổ lỗi):
- **Tóm tắt:** Từ phút `7800` đến `7860` (60 phút), dịch vụ CSKH gặp tỷ lệ lỗi `25%` (`error_ratio = 0.25`) trên đường dẫn gọi provider, kích hoạt cảnh báo `page-fast` sau `34 phút`.
- **Tác động:** Tiêu thụ **`4.66%` error budget 30 ngày** (`budget_consumed = 0.0466` trong `results/alerts.json`) trong vòng 1 giờ; một phần request của `shop` và `bank` nhận `503` hoặc phải chuyển sang model dự phòng.
- **Timeline:**
  - `T+0m` (phút 7800): Tỷ lệ lỗi provider tăng đột ngột lên `25%`.
  - `T+34m` (phút 7834): Cả cửa sổ 60 phút và 5 phút vượt ngưỡng `14.4×`, `page-fast` gửi page cho on-call.
  - `T+40m`: On-call kiểm tra log JSON (`status=503`, `reason=provider_503`), xác nhận retry + `fallback-small` đang gánh tải phần dư và theo dõi độ trễ.
  - `T+60m` (phút 7860): Tỷ lệ lỗi trở về mức nền `0.1%`, cửa sổ 5 phút hạ nhiệt, cảnh báo tự đóng.
- **Nguyên nhân gốc giả định:** Provider chính suy giảm cục bộ (tương tự kịch bản suy hao `errors` 20–25%) làm tăng tỷ lệ `503`; trước khi tối ưu policy hoặc khi ngưỡng breaker chưa mở hẳn, một phần request hết `max_attempts` vẫn thất bại.
- **Điều làm tốt:** Hệ thống cảnh báo đa cửa sổ phát hiện đúng sự cố thật trong `34 phút` và không tạo bất kỳ cảnh báo giả nào (`noise_pages = 0`, `blip_paged = false`).
- **Điều cần cải thiện:** Rút ngắn thời gian phát hiện sự cố nhanh hơn nếu `short_window` có thêm cảnh báo sớm ở mức dashboard, và tự động hóa chuyển tỷ lệ fallback khi lỗi vượt 20%.
- **Action items:**
  1. _(SRE On-call)_ Rà soát ngưỡng `breaker_failure_threshold` và `max_attempts` trong `submission/policy.py` để giữ `amplification ≤ 1.6` khi lỗi 25%.
  2. _(Platform Eng)_ Bổ sung dashboard theo dõi `fallback_share` và `reason` theo từng `tenant` từ span OTel.

## Ghi chú dùng AI

Sử dụng trợ lý AI (Gemini) để hỗ trợ chạy các kịch bản mô phỏng (`lab.py`), phân tích log/JSON kết quả, triển khai các hook trong `submission/policy.py`, thiết kế `submission/alerts.json` và biên tập `submission/REPORT.md`. Toàn bộ mã nguồn, cấu hình và số liệu đều được kiểm chứng lại bằng cách chạy trực tiếp `python lab.py all` và `python -m labkit` trên máy đo.
