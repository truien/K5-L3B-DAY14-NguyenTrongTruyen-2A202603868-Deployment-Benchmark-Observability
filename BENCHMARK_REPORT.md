# Benchmark & Observability Report — Day 14

> Mọi con số dưới đây được đo trực tiếp từ report JSON / CSV / screenshot thật trong repo.

**Họ tên:** Nguyen Trong Truyen (MSSV: 2A202603868)  
**Ngày chạy:** 2026-11-26  
**Môi trường:** Windows 11 + WSL2 Ubuntu (Python 3.12.3, `os.name = posix`), Docker Desktop 29.1.3

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | `< 500 ms` | Với mock LLM có độ trễ cơ bản ~150–210 ms + retrieval ~20 ms, ngưỡng `500 ms` đảm bảo 95% người dùng nhận phản hồi nhanh (dưới nửa giây) và phát hiện ngay khi hệ thống quá tải hoặc tỉ lệ request chậm tăng cao |
| Error rate `/ask` | `< 2.0 %` | Mock LLM có tỉ lệ lỗi upstream nền ~1%; đặt error budget 2% giúp chấp nhận lỗi ngẫu nhiên nhỏ của nhà cung cấp LLM nhưng cảnh báo ngay khi dịch vụ suy giảm nghiêm trọng |
| Accuracy trên golden dataset | `≥ 85 %` (mục tiêu sau sửa KB: `100 %`, `0` regression) | Đảm bảo chất lượng câu trả lời ổn định theo từng phiên bản; bất kỳ bản cập nhật nào làm giảm accuracy dưới ngưỡng hoặc gây regression trên câu cũ sẽ bị chặn ở bước CI quality gate |

---

## 2. Benchmark hiệu năng (`develop`, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2, 300 requests/mức)

Nguồn dữ liệu: `reports/load_v2_c1.json`, `reports/load_v2_c10.json`, `reports/load_v2_c50.json`, `reports/load_v2_c100.json`.

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO (`p95 ≤ 500ms`, `err ≤ 2%`) |
|---:|---:|---:|---:|---:|---:|---|
| 1 | 3.91 | 193.7 | 226.2 | 1708.9 | 0.33% | PASS |
| 10 | 38.29 | 190.8 | 220.8 | 1699.2 | 0.00% | PASS |
| 50 | 118.87 | 200.1 | 302.6 | 1707.1 | 0.33% | PASS |
| 100 | 51.64 | 684.2 | 4273.2 | 4600.5 | 1.67% | FAIL (vi phạm p95) |

**Nhận xét:** RPS **không tăng tuyến tính** theo concurrency:
- Từ `concurrency = 1` lên `10`, hệ thống còn rất rảnh nên RPS tăng gần tuyến tính (`3.91 → 38.29 req/s`, gấp ~9.8 lần) trong khi `p50`/`p95` hầu như không đổi (~191–226 ms).
- Lên `concurrency = 50`, RPS tăng lên `118.87 req/s` (chỉ gấp ~3.1 lần so với `c = 10`), `p95` bắt đầu nhích lên `302.6 ms` do có hiện tượng xếp hàng (queueing) trên 1 process uvicorn duy nhất.
- Lên `concurrency = 100`, hệ thống vượt ngưỡng bão hòa (saturation): RPS **giảm mạnh xuống còn `51.64 req/s`**, `p50` tăng lên `684.2 ms` và `p95` vọt lên `4273.2 ms` (gấp >8 lần SLO) do hàng đợi kết nối và chi phí chuyển ngữ cảnh (context switching) trên single-worker event loop/HTTP connection pool.

---

### 2.2 Tail latency (`MOCK_SLOW_RATE`, agent v2, 300 requests, `concurrency = 20`)

Nguồn dữ liệu: `reports/load_v2_slow_0.json`, `reports/load_v2_slow_0.03.json`, `reports/load_v2_slow_0.1.json`.

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---:|---:|---:|
| `0` | 193.2 | 221.5 | 240.0 |
| `0.03` (mặc định) | 233.8 | 237.2 | 1684.7 |
| `0.1` | 385.5 | 1701.2 | 1721.1 |

**Nhận xét:**
- **Chỉ số nhạy nhất với request chậm là `p99` (và tiếp theo là `p95` khi tỉ lệ chậm vượt 5%):** Khi `MOCK_SLOW_RATE` tăng từ `0` lên `0.03`, `avg` chỉ tăng nhẹ `+40.6 ms` (`193.2 → 233.8 ms`), nhưng `p99` nhảy vọt gấp **7 lần** (`240.0 → 1684.7 ms`). Khi `MOCK_SLOW_RATE` tăng lên `0.1` (10% request chậm), `avg` vẫn chỉ `385.5 ms` (nhìn qua tưởng đạt ngưỡng 500 ms), nhưng `p95` đã vọt lên **`1701.2 ms`** (vi phạm SLO nghiêm trọng).
- **Vì sao SLO không nên đặt theo average?** Giá trị trung bình bị 90–97% request nhanh kéo xuống nên che giấu trải nghiệm tệ ở đuôi phân phối (*tail latency*). Đặt SLO theo `p95`/`p99` đảm bảo đo đúng mức chờ tối đa mà đa số người dùng thật phải chịu.

---

## 3. Benchmark chất lượng (`develop`, `eval/run_eval.py`)

Nguồn dữ liệu: `reports/eval_v1.json`, `reports/eval_v2.json`, `reports/eval_v2_fixed.json` (chạy trên 23 câu của `golden_dataset.jsonl`).

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---:|---:|---:|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 57.1 | 109.0 | 113.9 |
| Tổng cost (USD) | $0.000404 | $0.000760 | $0.000793 |
| Cost / câu đúng (USD) | $0.00040395 | $0.00003619 | $0.00003446 |
| Quality gate | FAIL | PASS (vs v1, 0 regression) | PASS (vs v2, ≥ 100%, 0 regression) |

**Những câu v2 trả lời sai ban đầu và cách sửa:**

| ID | Keyword bị thiếu | Đã sửa gì |
|---|---|---|
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry từ khóa `["jwt"]` giải thích sự khác biệt giữa JWT (token có chữ ký số, có thời hạn hết hạn, xác minh stateless) và API key vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` (đồng bộ sang `production/utils/mock_llm.py`) |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry từ khóa `["hpa", "kubernetes", "autoscal"]` mô tả Kubernetes HPA tự động scale pod dựa trên CPU, memory và custom metrics vào `KNOWLEDGE_BASE` |

**Quality gate & cách chặn merge trong CI:**
- Script `eval/run_eval.py` kiểm tra 2 điều kiện: `accuracy >= --min-accuracy` **và** `len(regressions) == 0` so với `--baseline`. Nếu vi phạm, script trả về **exit code `1`** (đã kiểm chứng: chạy eval cho `v1` với `--baseline reports/eval_v2.json` trả **exit code `1`** do 20 câu regression và accuracy chỉ `4.3%`).
- Đã cấu hình GitHub Actions workflow tại `.github/workflows/eval.yml` chạy trên mỗi `pull_request` vào `main`: khởi động agent v2 và chạy `python eval/run_eval.py --url http://localhost:8002 --min-accuracy 0.85 --baseline ../../../reports/eval_v2.json`. Khi `run_eval.py` trả exit code `1`, job CI tự động fail và chặn merge PR cho tới khi lỗi chất lượng được khắc phục.

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
- So với `v1`, `v2` (có bước retrieval) tăng token trung bình gần gấp đôi (`57.1 → 109.0–113.9 tokens/câu`), tổng chi phí tăng ~1.9× (`$0.000404 → $0.000793`) và độ trễ trung vị `p50` tăng thêm ~15–24 ms (tốn thêm bước tìm kiếm tài liệu ~20 ms).
- Đổi lại, độ chính xác nhảy vọt từ **`4.3%` lên `91.3%` và `100.0%`** sau khi bổ sung KB. Khi đánh giá bằng chỉ số chuẩn **`cost / câu đúng`**, `v2` (`$0.00003446`) **rẻ hơn gần 12 lần** so với `v1` (`$0.00040395`). Vì vậy, việc đánh đổi thêm một ít latency và token cho RAG là hoàn toàn xứng đáng.

---

## 4. Observability stack (`production`)

Unit test alert rules (`promtool test rules /p/alert_rules_test.yml`): **`SUCCESS`**.

### 4.1 Screenshot & trả lời Exercise 7.4

- [x] Dashboard Grafana khi đang có tải ([screenshots/grafana-dashboard.png](screenshots/grafana-dashboard.png))
- [x] Một trace chậm trong Jaeger ([screenshots/jaeger-slow-trace.png](screenshots/jaeger-slow-trace.png))
- [x] Một trace lỗi trong Jaeger ([screenshots/jaeger-error-trace.png](screenshots/jaeger-error-trace.png))
- [x] Trang Alerts của Prometheus với **cả 4/4 alert cùng đang firing** ([screenshots/prometheus-alert-firing.png](screenshots/prometheus-alert-firing.png))

**Trả lời câu hỏi Exercise 7.4 (số liệu thực tế từ Prometheus & Grafana lúc chạy tải):**
1. **`p95` và `avg` đang là bao nhiêu? Khoảng cách nói lên điều gì?**
   - Trong cửa sổ 5 phút có tải: **`avg = 241.1 ms`**, **`p95 = 298.7 ms`** (trên Grafana panel Golden Signals hiển thị `Latency p95 = 292.99 ms`), trong khi đường **`p99` nhảy lên ~`1.7–1.8 s`**. Khoảng cách rất lớn giữa `avg`/`p50` (~200–240 ms) và `p99` (~1.8 s) phản ánh rõ hiện tượng **tail latency** (~3% request gặp LLM chậm +1500 ms).
2. **Panel "Requests/s theo instance": Nginx có chia đều traffic không?**
   - **Có, rất đều (~50/50):** Prometheus ghi nhận `172.22.0.4:8000` đạt `18.16 req/s` và `172.22.0.8:8000` đạt `18.17 req/s` (hai đường trên biểu đồ Grafana gần như chồng khít ở mức ~30 req/s mỗi instance lúc cao điểm).
3. **Vì sao `input tokens/s` lớn hơn `output tokens/s`?**
   - Prometheus đo được **`input = 2,797.2 tokens/s`** so với **`output = 1,466.6 tokens/s`** (gần gấp đôi) vì ở agent v2 (RAG), mỗi input prompt gửi tới LLM gồm **system prompt + đoạn tài liệu retrieve được từ `KNOWLEDGE_BASE` + câu hỏi người dùng**, trong khi câu trả lời đầu ra ngắn gọn hơn.
4. **`curl -i http://localhost:8080/metrics` trả về gì? Vì sao?**
   - Trả về **`HTTP 404 Not Found`**. Trong `nginx/nginx.conf`, route `/metrics` bị chặn ở tầng reverse proxy nhằm không công khai dữ liệu vận hành nội bộ (throughput, chi phí, lỗi, instance) ra ngoài internet; chỉ **Prometheus** bên trong mạng Docker `obs_net` mới scrape trực tiếp `agent:8000/metrics`.

---

### 4.2 Thí nghiệm "phá hệ thống"

Áp dụng cấu hình fault injection (`MOCK_ERROR_RATE=0.2`, `MOCK_SLOW_RATE=0.3`, `LLM_MODEL=mock-llm-large`, `docker pause k5-day14-observability-agent-1`) dưới tải liên tục qua Nginx (`POST /ask`), đo thời gian từ lúc áp dụng đến lúc alert chuyển từ `pending` → `firing` qua API `/api/v1/alerts`:

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` | **`AgentHighErrorRate`** (`Error rate = 21.03% > 5%`, `for: 1m`) | **~70.2 giây** (chuyển `pending` ở `+10s`, `firing` ở `+70.2s`) | Golden Signals *Error rate* (đỏ) & *Requests/s theo status code* (`503` tăng mạnh) |
| B | `MOCK_SLOW_RATE=0.3` (+ `mock-llm-large`) | **`AgentHighLatencyP95`** (`p95 = 1.959s > 1s`, `for: 2m`) | **~140.3 giây** (chuyển `pending` ở `+10s`, `firing` ở `+140.3s`) | Golden Signals *Latency p95* & *Latency /ask — p50/p95/p99* |
| C | `LLM_MODEL=mock-llm-large` | **`LLMCostBurnRateHigh`** (`cost > $2/giờ`, `for: 2m`) | **~155 giây** (chuyển `pending` ở `+30.1s`, `firing` sau đủ `for: 2m` và hiển thị `FIRING (1)` trong ảnh) | *Cost burn rate (USD/giờ)* & *LLM cost (1h)* |
| D | `docker pause k5-day14-observability-agent-1` | **`AgentInstanceDown`** (`up == 0` với `172.22.0.4:8000`, `for: 30s`) | **~45–50.2 giây** (lần chạy 1: `45.2s`, lần chạy 2: `50.2s`; `pending` ở `+10s`) | Golden Signals *Instances up* (giảm) & *Requests/s theo instance* |
| E | `AGENT_VERSION=v1` | **Không có alert nào firing** | Không firing | *Retrieval hit ratio (agent v2)* mất dữ liệu, *Tokens/s* giảm mạnh, bảng version chuyển `v1` |

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**
- Các metric hạ tầng (latency, RPS, HTTP 2xx) vẫn xanh khi chất lượng câu trả lời giảm mạnh (v1 thậm chí còn nhanh và rẻ hơn v2!). Trong production cần kết hợp thêm **observability tầng chất lượng (AI/LLM quality monitoring)**:
  1. **CI/CD Quality Gate:** chạy eval tự động trên golden dataset (`eval/run_eval.py`) trước mỗi lần deploy để chặn phiên bản làm tụt accuracy hoặc gây regression.
  2. **Online evaluation & phản hồi người dùng:** lấy mẫu (sampling) traffic thật chấm điểm bằng LLM-as-judge, theo dõi tỉ lệ thumbs-down / retry / bỏ cuộc của người dùng và **alert trên chỉ số nghiệp vụ** như `retrieval_hit_ratio` giảm đột ngột về 0 hoặc `agent_info{version}` thay đổi ngoài kế hoạch.

---

### 4.3 Debug bằng trace

Chọn trace chậm nhất tìm được trong Jaeger (`screenshots/jaeger-slow-trace.png`) và đối chiếu với log JSON của container `agent`:

- **`trace_id`:** `73624ef055cafa8321fed27696efe4b2`
- **Tổng thời gian (`POST /ask`):** **`1953.3 ms`** (`agent.run`: `1943.6 ms`)
- **Span chiếm nhiều thời gian nhất:** **`chat mock-llm-small`** (**`1923.4 ms`**, chiếm **`98.5%`** tổng thời gian; trong khi `agent.retrieve_context` chỉ mất **`20.1 ms`**, chiếm `1.0%`) → khẳng định nút thắt nằm ở lời gọi LLM upstream chứ không phải tầng FastAPI hay retrieval.
- **Dòng log JSON tương ứng (grep theo `trace_id` từ `docker compose -p k5-day14-observability logs agent`):**

```json
{"ts": "2026-11-26T14:29:27.813346+00:00", "level": "INFO", "service": "observable-agent", "instance": "85e6de4b74de", "event": "http_request", "trace_id": "73624ef055cafa8321fed27696efe4b2", "span_id": "688fc9cfff9a3550", "request_id": "efa3d6171925", "method": "POST", "route": "/ask", "status": 200, "ms": 1949.0}
```

*(Tham khảo thêm trace lỗi `screenshots/jaeger-error-trace.png` — `trace_id`: `fbb5864a63004d296859b56428685182`, log JSON: `{"ts": "2026-11-26T14:28:41.306417+00:00", "level": "INFO", "service": "observable-agent", "instance": "85e6de4b74de", "event": "llm_error", "trace_id": "fbb5864a63004d296859b56428685182", "span_id": "965919edab2ff857", "request_id": "873fda5e7bb1", "error": "Upstream LLM error: 503 Service Unavailable (mock)"}`.)*

---

## 5. Benchmark scaling (`production`, Locust headless, 100 users, 2 phút)

Nguồn dữ liệu: `benchmark-results/scale_1_stats.csv` và `benchmark-results/scale_3_stats.csv` (dòng `Aggregated` và riêng `POST /ask`):

| Số instance | Scope | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---:|---|---:|---:|---:|---:|---|
| 1 | `Aggregated` (`POST /ask`) | 62.23 (56.25) | 200 (200) | 320 (350) | 1700 (1700) | 79 / 7775 — 1.02% (79 / 7028 — 1.12%) |
| 3 | `Aggregated` (`POST /ask`) | 62.18 (56.76) | 190 (200) | 290 (320) | 1700 (1700) | 68 / 7767 — 0.88% (68 / 7090 — 0.96%) |

**Giải thích kết quả:**
- Khi tăng từ `1` lên `3` instance, RPS gần như giữ nguyên (~`62.2 req/s`), `p95` chỉ cải thiện nhẹ (`320 → 290 ms` trên `Aggregated`, `350 → 320 ms` trên `POST /ask`), còn `p99` giữ nguyên ở **`1700 ms`**.
- **Nút thắt nằm ở đâu?** Nút thắt nằm ở **độ trễ I/O của upstream LLM** (xác nhận qua Jaeger: span `chat mock-llm-small` chiếm ~98.5% tổng thời gian, ~150–210 ms cho request thường và +1500 ms cho 3% request chậm), chứ không phải CPU của FastAPI. Do FastAPI dùng `async/await` xử lý I/O không block, 1 instance đã đủ gánh 100 Locust users (có `wait_time` giữa các request nên tổng lưu lượng sinh ra bị chặn ở ~62 req/s).
- Vì vậy, **scale ngang số instance agent giúp tăng tính sẵn sàng (HA), chịu lỗi khi 1 node chết và giảm nhẹ hàng đợi, nhưng không giảm được tail latency của nhà cung cấp LLM** — muốn giảm `p95`/`p99` thật sự cần áp dụng semantic caching, streaming response, đổi model nhanh hơn, hoặc timeout + fallback provider.

---

## 6. Kết luận

- **3 điều học được về benchmark & observability:**
  1. **Đo đúng chỉ số thay vì cảm tính:** `average` latency che giấu tail latency rất mạnh (`MOCK_SLOW_RATE=0.03` khiến `p99` tăng 7× trong khi `avg` chỉ tăng 40 ms); SLO phải đặt theo `p95`/`p99` và đánh giá chất lượng theo `cost / câu đúng` trên golden dataset cố định.
  2. **Ba trụ cột Metrics – Traces – Logs phải liên kết chặt bằng `trace_id`:** Grafana (metrics) báo có vấn đề ở đâu → Jaeger (traces) chỉ ra chính xác span gây chậm (`chat mock-llm-small` chiếm 98.5%) → grep `trace_id` trong JSON log xác nhận nguyên nhân chi tiết.
  3. **Hạ tầng xanh ≠ AI trả lời đúng:** Mọi alert hạ tầng đều im lặng khi đổi `AGENT_VERSION=v1` dù accuracy tụt từ 100% xuống 4.3%. Cần kết hợp CI eval quality gate + giám sát metric đặc thù cho AI (retrieval hit ratio, token/cost burn rate).
- **Nếu đưa agent này lên production thật, sẽ bổ sung thêm metric / alert:**
  1. **Metric & alert tầng chất lượng / RAG:** `agent_retrieval_hit_ratio` (alert khi tụt dưới 70% trong 5 phút), tỉ lệ fallback/empty answer và điểm đánh giá online (user thumbs-down rate).
  2. **Metric & alert tầng bảo vệ & hạ tầng phụ thuộc:** số lượt bị chặn `401`/`429`/`402` (phát hiện tấn công brute-force hoặc abuse), độ trễ & tỉ lệ lỗi kết nối **Redis**, cùng **synthetic probe** từ bên ngoài Nginx để bắt được lỗi `502`/`504` mà metric bên trong app không tự nhìn thấy.
