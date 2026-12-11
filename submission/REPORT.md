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

| Thay đổi                                                                                      | errors: success / p95 / amp                         | outage: success / p95 / amp                      | ratelimit: success / p95 / amp                        |
|-----------------------------------------------------------------------------------------------|-----------------------------------------------------|--------------------------------------------------|-------------------------------------------------------|
| starter (`results/before/chaos.json`)                                                         | success: 53/69 (76,81%) / p95: 155,5 ms / amp: 1,0× | success: 0/69 (0%) / p95: N/A / amp: 1,0×        | success: 69/81 (85,19%) / p95: 276,0 ms / amp: 1,0×   |
| `is_retryable`: Thử lại sau lỗi HTTP 503 (`submission/policy.py`)                             | success: 53/69 (76,81%) / p95: 156,5 ms / amp: 1,0× | success: 0/69 (0%) / p95: N/A / amp: 1,0×        | success: 69/81 (85,19%) / p95: 274,8 ms / amp: 1,0×   |
| `backoff_delay`: Delay 1 khoảng thời gian ngẫu nhiên trước khi thử lại (base = 5s; cap = 10s) | success: 53/69 (76,81%) / p95: 157,6 ms / amp: 1,0× | success: 0/69 (0%) / p95: N/A / amp: 1,0×        | success: 69/81 (85,19%) / p95: 267,6 ms / amp: 1,0×   |
| `circuit_breaker`: đóng mở quá trình gọi model                                                | success: 53/69 (76,81%) / p95: 157,9 ms / amp: 1,0× | success: 0/69 (0%) / p95: N/A / amp: 0,13×       | success: 69/81 (85,19%) / p95: 274,9 ms / amp: 1,0×   |
| `backoff_delay`: base = 1 ms; cap = 8 ms; max_attempt = 1                                     | success: 53/69 (76,81%) / p95: 156,2 ms / amp: 1,0× | success: 0/69 (0%) / p95: N/A / amp: 0,13×       | success: 69/81 (85,19%) / p95: 276,5 ms / amp: 1,0×   |
| `max_attempt`: tăng lên 5 lượt thử lại tối đa                                                 | success: 69/69 (100%) / p95: 201,0 ms / amp: 1,29×  | success: 0/69 (0%) / p95: N/A / amp: 0,435×      | success: 69/81 (85,19%) / p95: 271,4 ms / amp: 1,0×   |
| `fallback_model`: sử dụng small model (fallback-small) làm backup                             | success: 69/69 (100%) / p95: 201,3 ms / amp: 1,29×  | success: 69/69 (0%) / p95: 71,7 ms / amp: 1,435× | success: 69/81 (85,19%) / p95: 222,1 ms / amp: 1,074× |

**B2.** Status được retry và lý do:

Việc lựa chọn status 503 là status được retry do đây là lỗi máy chủ tạm thời không kết nối được (do quá tải hoặc do lỗi kết nối), và việc thử lại có thể giúp kết nối trở lại nếu lỗi chỉ là tạm thời. Có thể thấy trên bảng B1 ở việc sau khi tăng số lần được thử lại, tỉ lệ kết nối thành công ở hook error đã thành công 100%, khi các agent bị lỗi 503 đã kết nối lại được.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: 

| Chỉ số            | Chỉ retry `503` | Retry `503` và `429` |
|-------------------|----------------:|---------------------:|
| `success_rate`    |  69/81 (85,19%) |       79/81 (97,53%) |
| `good_rate`       |  69/81 (85,19%) |       66/81 (81,48%) |
| p95 TTFT          |        222,1 ms |           3.148,9 ms |
| Lượt gọi provider |              87 |                  122 |
| `amplification`   |          1,074× |               1,506× |

Khi thử cho phép retry với lỗi 429 (too many request do vượt quá rate limit), số lượng request thành công tăng thêm 10 so với đối chứng (chỉ retry 503), nhưng đánh đổi lại là p95 TTFT tăng vọt từ 222,1 ms lên 3148 ms. Điều đó có nghĩa là khả năng kết nối thành công với agent tăng lên nhưng đổi lại là độ trễ cao hơn.

Nếu ưu tiên tốc độ phản hồi, TTFT sẽ là chỉ số được chọn, đánh đổi tỉ lệ thành công. Ngược lại, nếu ưu tiên tỉ lệ trả kết quả thành công, tỉ lệ thành công cần được ưu tiên hơn.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:

Từ baseline, có 137 request thành công (status 200) gọi được agent main-large và sinh ra 32 token. Thời gian trung bình là 439.2 ms, nên công suất tham chiếu là 6 / 0,4392 ≈ 13,7 req/s.

Trong phần này, shop gửi trung bình 5 request/s, còn noisy thì tải liên tục đến hết quota của bucket. Khi chọn `tenant_rate_per_s = 7`, shop vẫn giữ 5 req/s, còn noisy sẽ tải hết quota 7 req/s. Tổng cả hai sẽ là 12 req/s, thấp hơn so với tổng công suất tải ở trên.

Với tenant_burst = 5 (5 token/bucket), tỉ lệ request của shop thành công là 100% (36/36 request qua và không request nào bị 429), với p95 TTFT bằng 342,8 ms và số lượng noisy bị giới hạn là 231/305. Khi hạ burst xuống 3, tỉ lệ request thành công vẫn được giữ 100%, nhưng p95 TTFT hạ xuống còn 266,2 ms và noisy bị chặn tăng lên 233/305.

Do vậy, con số được chốt là `tenant_rate_per_s = 7` và `tenant_burst = 3`.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:

| Lượt đo                              | `shop.good_rate` | `shop` p95 TTFT | `noisy.good_rate` | `noisy` p95 TTFT |
|--------------------------------------|-----------------:|----------------:|------------------:|-----------------:|
| Mốc ban đầu                          |    8/36 (22,22%) |     10.063,7 ms |    26/305 (8,52%) |      10.643,2 ms |
| Chỉ bật bucket, rate 7 và burst 3    |     36/36 (100%) |        266,2 ms |   72/305 (23,61%) |         162,6 ms |
| Cùng bucket, thêm `max_inflight = 7` |     36/36 (100%) |        162,9 ms |   70/305 (22,95%) |         158,1 ms |

Khi provider đã bận, nhận thêm request làm hàng đợi dài hơn. Request có thể chờ quá 800 ms rồi vẫn trả HTTP 200, nhưng lúc đó đã trượt mục tiêu TTFT. Trả 503 sớm chặn request trước khi nó vào hàng đợi provider, giúp giảm thời gian chờ cho các request được nhận.

Với ngưỡng 7, log có thêm 2 request noisy nhận 503 với reason="shed" và attempts=0, bên cạnh 233 noisy khác bị từ chối với lỗi 429. shop không bị shed và vẫn có 36/36 request đạt hạn. Chỉ số p95 TTFT giảm hẳn ở ngưỡng này.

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
