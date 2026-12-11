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
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
