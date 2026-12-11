# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _Lê Đức Trúc Lâm_ · MSSV: _2A202603787_ · Máy đo (CPU, số lõi, OS, Python): _Apple M4 Pro, 14 lõi, macOS 27 Golden Gate, Python 3.13.9_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:

- **p95 của TTFT** được chọn làm SLI độ trễ. Đây là số đo thời gian từ lúc gateway nhận request đến khi token đầu tiên xuất hiện. Lab tính p95 trên các request thành công và so với mục tiêu ≤ 800 ms. 
- **success_rate** được chọn làm SLI khả dụng (availability). Chia tỉ lệ request HTTP 200 OK trên tổng reqest. Mục tiêu là ≥ 99% trong 30 ngày.
- **tpot_ms** là chỉ số SLI bổ sung, đo thời gian trung bình trên mỗi token sau token đầu, đơn vị ms/token. Chỉ số p50 và p95 của TPOT giúp quan sát tốc độ stream

Lý do tách TTFT (độ trễ đến token đầu)/TPOT (thời gian trung bình trên token): 1 request nằm trong queue sẽ có thời gian chờ lâu hơn, rồi tốc độ token diễn ra nhanh. Ngược lại, 1 request khác có thể sinh ra token đầu tiên gần như lập tức, nhưng các token sau lại chậm. Hai request có thể hoàn tất cùng lúc mà người dùng vẫn trải nghiệm rất khác nhau. Nhìn riêng TTFT và TPOT giúp xác định độ chậm xuất hiện ở giai đoạn nào.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:

Mỗi dòng trong baseline.requests.jsonl là một request. Đã lọc được ra 137 request HTTP 200 có ttft_ms, sắp xếp TTFT tăng dần. Lab lấy phần tử ở chỉ số `min(n - 1, int(0.95 * n)) = 131`.

Kết quả tính ra là p95 TFTT là 216.3 ms, khớp với ttft_ms.p95 trong `baseline.json`, chênh lệch 0 ms.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút): 

30 ngày = 720 giờ = 43200 phút. Error budget là 1% => 1% x 43200 = 432 phút
Tốc độ 300 request/phút => Số request lỗi: 432 x 300 = 129600 request lỗi.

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

Codex được sử dụng trong bài lab này cho việc giải thích các định nghĩa như TTFT/TPOT, gợi ý cách tính và tra soát lỗi trong code. Codex không viết code hay báo cáo hộ.
