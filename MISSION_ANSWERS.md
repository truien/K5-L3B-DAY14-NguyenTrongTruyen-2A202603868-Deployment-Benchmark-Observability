# Day 14 Lab — Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns tìm được trong `01-localhost-vs-production/develop/app.py`

Đọc file `01-localhost-vs-production/develop/app.py`, phát hiện **9 anti-pattern** khiến code không thể đưa thẳng lên production:

1. **Hardcode secrets trong mã nguồn (dòng 17–18):**
   - `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"`
   - `DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"`
   - *Rủi ro:* Khi push lên GitHub (đặc biệt repo public), bot quét key tự động thu thập trong vài giây → lộ dữ liệu DB, bị lạm dụng API key gây đội chi phí; muốn xoay key (rotate) phải sửa code và deploy lại.
2. **In secret thẳng ra stdout/log (dòng 34):**
   - `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")`
   - *Rủi ro:* Khi chạy thực tế, log được đẩy về hệ thống tập trung (Loki, Datadog, CloudWatch). Bất kỳ ai có quyền xem log đều thấy toàn bộ API key.
3. **Không có cấu hình tập trung / hardcode tham số (dòng 21–22):**
   - `DEBUG = True`, `MAX_TOKENS = 500` gắn cứng trong code, không đọc từ biến môi trường và không có bước validate fail-fast khi khởi động.
4. **Dùng `print()` thay cho structured logging (dòng 33–34, 38, 48):**
   - Không có timestamp, không có log level chuẩn (`INFO`/`WARN`/`ERROR`), không có cấu trúc JSON nên công cụ giám sát không thể lọc/tìm kiếm/cảnh báo tự động.
5. **Không có health check / readiness endpoint (dòng 42–43):**
   - Thiếu `GET /health` (liveness) và `GET /ready` (readiness). Nền tảng cloud (Railway, Render, Kubernetes) không biết tiến trình có bị treo hay đã sẵn sàng nhận traffic chưa để tự restart hoặc điều hướng load balancer.
6. **Bind cố định `host="localhost"` (dòng 51):**
   - Chỉ lắng nghe trên loopback `127.0.0.1` bên trong máy/container. Khi đóng gói vào Docker hoặc chạy trên cloud, traffic từ bên ngoài container không thể kết nối tới app (cần `0.0.0.0`).
7. **Cố định `port=8000` (dòng 52):**
   - Không đọc biến môi trường `PORT`. Các nền tảng PaaS (Railway, Render, Cloud Run) tự cấp phát cổng qua `PORT`, và ngay cả khi chạy local, nếu cổng 8000 bị dịch vụ khác chiếm thì `python app.py` sẽ lỗi ngay.
8. **Bật cứng `reload=True` (dòng 53):**
   - Auto-reload dành riêng cho môi trường dev. Trên production, `reload=True` gây tốn CPU/RAM để theo dõi file, không chạy được multi-worker và dễ khiến server khởi động lại ngoài ý muốn.
9. **Không xử lý graceful shutdown & thiếu kiểm soát input/CORS:**
   - Không bắt tín hiệu `SIGTERM`, không có `lifespan` cleanup → khi nền tảng dừng/deploy phiên bản mới, các request đang xử lý bị cắt ngang đột ngột. Ngoài ra `/ask` nhận `question` qua query string thay vì JSON body chuẩn và không cấu hình CORS.

**Ví dụ đối chiếu cụ thể anti-pattern đã được sửa trong `production/`:**
- **Config & Secrets:** `develop/app.py` dòng 17–18 hardcode `OPENAI_API_KEY` và `DATABASE_URL` → `production/config.py` dòng 14–50 gom toàn bộ cấu hình vào dataclass `Settings`, đọc qua `os.getenv(...)`, và gọi `.validate()` (dòng 37–46) để fail-fast nếu `ENVIRONMENT=production` mà thiếu `AGENT_API_KEY`.
- **Health check & Graceful shutdown:** `develop/app.py` không có endpoint kiểm tra sức khỏe hay xử lý `SIGTERM` → `production/app.py` bổ sung `GET /health` (dòng 135–149), `GET /ready` (dòng 152–161), quản lý vòng đời qua `@asynccontextmanager async def lifespan` (dòng 39–67) và đăng ký `signal.signal(signal.SIGTERM, handle_sigterm)` (dòng 180–189).
- **Host/Port/Reload:** `develop/app.py` dòng 49–54 cố định `host="localhost"`, `port=8000`, `reload=True` → `production/app.py` dòng 194–199 đọc `host=settings.host` (mặc định `0.0.0.0`), `port=settings.port` (từ `PORT`), `reload=settings.debug`.

---

### Exercise 1.2: Chạy và kiểm thử bản `develop`

Môi trường chạy: WSL2 Ubuntu (`Python 3.12.3`, `os.name = posix`).  
*(Ghi chú thực tế: trên máy đang có container khác chiếm cổng 8000 — đây cũng là minh chứng trực tiếp cho bất cập của việc hardcode `port=8000` trong `develop/app.py`. Để không làm ảnh hưởng dịch vụ đang chạy, bản `develop` được khởi chạy qua `uvicorn app:app --host localhost --port 8010`, còn bản `production` đổi cổng trực tiếp qua biến môi trường `PORT=8011 python3 app.py`.)*

**1. Gọi `GET /`:**
```text
HTTP/1.1 200 OK
content-type: application/json

{"message":"Hello! Agent is running on my machine :)"}
```

**2. Gọi `POST /ask?question=Hello` (đúng định dạng query param của bản `develop`):**
```text
HTTP/1.1 200 OK
content-type: application/json

{"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
```

**3. Gọi `POST /ask` với JSON body (minh họa lỗi 422 vì endpoint khai báo `question: str` là query param):**
```text
HTTP/1.1 422 Unprocessable Entity
content-type: application/json

{"detail":[{"type":"missing","loc":["query","question"],"msg":"Field required","input":null}]}
```

**4. Quan sát log phía server bản `develop`:**
```text
[DEBUG] Got question: Hello
[DEBUG] Using key: sk-hardcoded-fake-key-never-do-this
[DEBUG] Response: Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic.
```
→ **Nhận xét:** App chạy được trên máy cá nhân nhưng **chưa sẵn sàng cho production**: API key giả bị in thẳng ra console, log dạng text rời rạc không có timestamp/JSON, không có `/health`, `/ready` hay xử lý tắt an toàn.

---

### Exercise 1.3: Chạy bản `production` và bảng so sánh

**Kết quả kiểm thử nhanh bản `production` (`PORT=8011 python3 app.py`):**
- `GET /health` → `200 OK`:
  `{"status":"ok","uptime_seconds":0.2,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T08:09:35.135299+00:00"}`
- `GET /ready` → `200 OK`: `{"ready":true}`
- `POST /ask` với JSON `{"question": "Hello"}` → `200 OK`:
  `{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","model":"gpt-4o-mini"}`
- Gửi `SIGTERM` → server thực thi shutdown lifecycle (`Waiting for application shutdown` → `Application shutdown complete`) và thoát sạch.

**Bảng so sánh `develop` vs `production`:**

| Feature | Develop (`develop/app.py`) | Production (`production/app.py` + `config.py`) | Tại sao quan trọng? |
|---|---|---|---|
| **Config** | Hardcode trực tiếp trong code (`DEBUG = True`, `MAX_TOKENS = 500`, `port=8000`) | Tập trung trong `config.py`, đọc từ biến môi trường (`os.getenv`) kèm `.env.example` và `validate()` | Tách cấu hình khỏi mã nguồn (12-Factor): thay đổi hành vi giữa dev/staging/prod mà không cần sửa code hay rebuild image; fail-fast nếu thiếu biến bắt buộc |
| **Secrets** | Hardcode `OPENAI_API_KEY`, `DATABASE_URL` trong code và in ra `print()` | Đọc từ env vars (`OPENAI_API_KEY`, `AGENT_API_KEY`), không log secret, `.env` nằm trong `.gitignore` | Tránh lộ thông tin nhạy cảm qua Git history và hệ thống log; cho phép xoay (rotate) key độc lập với mã nguồn |
| **Network binding & Port** | `host="localhost"`, `port=8000`, `reload=True` | `host="0.0.0.0"`, `port` đọc từ `PORT`, `reload=settings.debug` | Container/cloud yêu cầu bind `0.0.0.0` để nhận kết nối ngoài và tuân theo `PORT` do nền tảng cấp phát; tắt reload để ổn định và hỗ trợ multi-worker |
| **Health & Readiness check** | Không có | `GET /health` (liveness: uptime, version, status), `GET /ready` (readiness: trả 503 khi chưa sẵn sàng), `GET /metrics` | Nền tảng cloud dựa vào `/health` để phát hiện app chết và tự restart; load balancer dựa vào `/ready` để chỉ đẩy traffic khi app đã khởi tạo xong và chưa shutdown |
| **Logging** | `print("[DEBUG] ...")` dạng chuỗi tự do, in cả secret | `logging` cấu hình định dạng JSON (`time`, `level`, `msg`), chỉ ghi metadata (`question_length`, `client_ip`, `response_length`) | Log có cấu trúc giúp các công cụ (Loki, ELK, Datadog) dễ parse, lọc lỗi, dựng biểu đồ và cảnh báo, đồng thời bảo vệ dữ liệu nhạy cảm |
| **Shutdown lifecycle** | Tắt đột ngột, không có cleanup | `lifespan` context manager (đặt `is_ready = False`, chờ request hoàn thành) + bắt `SIGTERM` | Khi deploy phiên bản mới hoặc scale down, server ngừng nhận request mới nhưng vẫn hoàn tất request đang chạy, tránh lỗi 502/504 và mất dữ liệu cho người dùng |
| **API & Security** | `POST /ask` nhận query param, không CORS, không validate rõ ràng | `POST /ask` nhận JSON body, validate trả 422 rõ ràng, cấu hình `CORSMiddleware` theo `ALLOWED_ORIGINS` | Chuẩn hóa giao tiếp API (không lộ câu hỏi nhạy cảm trên URL/access log) và giới hạn nguồn gọi hợp lệ từ trình duyệt |

---

## Part 2: Docker

### Exercise 2.1: Phân tích `02-docker/develop/Dockerfile`

1. **Base image là gì?**
   - `python:3.11` (dòng 8) — bản phân phối Python đầy đủ trên nền Debian, đi kèm nhiều thư viện hệ thống và build tools nên dung lượng rất lớn (> 1 GB).
2. **Working directory là gì?**
   - `/app` (`WORKDIR /app`, dòng 11) — thư mục làm việc mặc định bên trong container; mọi lệnh `COPY`, `RUN`, `CMD` phía sau đều chạy tương đối theo thư mục này.
3. **Tại sao `COPY 02-docker/develop/requirements.txt .` và `RUN pip install ...` phải đặt trước `COPY 02-docker/develop/app.py .`?**
   - Để tận dụng **Docker build layer cache**. File `requirements.txt` ít thay đổi hơn rất nhiều so với source code (`app.py`). Khi chỉ sửa code mà không đổi dependencies, Docker tái sử dụng cache của layer `pip install`, rút ngắn thời gian build từ hàng chục giây/vài phút xuống còn chưa tới 1 giây. Nếu copy source code trước, mỗi lần sửa 1 dòng code sẽ làm mất cache và buộc cài lại toàn bộ thư viện.
4. **`CMD` vs `ENTRYPOINT` khác nhau thế nào?**
   - **`CMD`** định nghĩa lệnh hoặc tham số mặc định khi chạy container và **bị ghi đè hoàn toàn** nếu người dùng truyền lệnh mới vào cuối `docker run <image> <new-cmd>` (ví dụ `docker run -it my-agent:develop bash`).
   - **`ENTRYPOINT`** cố định chương trình thực thi chính của container; các tham số truyền sau tên image ở `docker run` sẽ được nối thêm làm đối số cho `ENTRYPOINT` (chỉ bị đổi khi dùng cờ `--entrypoint`). Khi kết hợp cả hai, `ENTRYPOINT` giữ lệnh chính còn `CMD` cung cấp tham số mặc định.

---

### Exercise 2.2: Build và chạy container `my-agent:develop`

Lệnh build từ thư mục gốc repo:
```bash
docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
```

Chạy container (map sang cổng `8012:8000` do cổng `8000` đang dùng cho dịch vụ khác trên máy) và gọi kiểm thử:
```text
# GET http://localhost:8012/health
HTTP/1.1 200 OK
content-type: application/json

{"status":"ok","uptime_seconds":1.6,"container":true}

# POST http://localhost:8012/ask?question=What+is+Docker
HTTP/1.1 200 OK
content-type: application/json

{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
```

---

### Exercise 2.3: Multi-stage build và so sánh kích thước image

Phân tích `02-docker/production/Dockerfile`:
- **Stage 1 (`builder` — `FROM python:3.11-slim AS builder`):** Cài các công cụ biên dịch hệ thống (`gcc`, `libpq-dev`), copy `requirements.txt` và chạy `pip install --no-cache-dir --user -r requirements.txt` để cài toàn bộ gói Python vào `/root/.local`. Stage này chỉ phục vụ quá trình build, không được đưa vào image cuối.
- **Stage 2 (`runtime` — `FROM python:3.11-slim AS runtime`):** Tạo user non-root `appuser`, chỉ copy kết quả đã biên dịch từ stage 1 (`COPY --from=builder /root/.local /home/appuser/.local`), copy `main.py` và `utils/mock_llm.py`, phân quyền cho `appuser`, chuyển sang `USER appuser`, khai báo `HEALTHCHECK` và khởi chạy `uvicorn main:app --host 0.0.0.0 --port 8000 --workers 2`.
- **Tại sao image nhỏ hơn nhiều?**
  1. Đổi base image từ `python:3.11` (full) sang `python:3.11-slim`.
  2. Toàn bộ compiler (`gcc`), header C (`libpq-dev`) và dữ liệu tạm khi build ở stage `builder` bị loại bỏ khỏi image `runtime` cuối cùng. Điều này vừa giảm mạnh dung lượng (tăng tốc độ pull/deploy), vừa giảm bề mặt tấn công (không có compiler trong container production, chạy bằng non-root user).

**Số liệu đo thực tế bằng `docker images my-agent`:**
```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
my-agent:advanced   dd48d51e0972        240MB         57.4MB
my-agent:develop    25b274e46ee1       1.67GB          426MB   U
```

- **Develop (`my-agent:develop`):** `1.67 GB` (~`1,670 MB` disk usage; `426 MB` content size)
- **Production (`my-agent:advanced`):** `240 MB` (disk usage; `57.4 MB` content size)
- **Chênh lệch:** Giảm **`1,430 MB` (~`85.6%`)** theo disk usage (và giảm **`86.5%`** theo content size: `426 MB` → `57.4 MB`), đạt yêu cầu `< 500 MB`.

---

### Exercise 2.4: Docker Compose stack (`02-docker/production/docker-compose.yml`)

**Sơ đồ kiến trúc các service:**

```text
                    +-------------------------------------------------------+
                    |           Docker Bridge Network: internal             |
                    |                                                       |
  Client            |   +-------------------+        +------------------+   |
 (Host :80/:443) -----> |  nginx (:80/443)  | -----> |  agent (:8000)   |   |
                    |   |  (Reverse Proxy,  |  HTTP  |  FastAPI/Uvicorn |   |
                    |   |  LB, Rate Limit,  |        |  (no host port)  |   |
                    |   |  Security Header) |        +--------+---------+   |
                    |   +-------------------+           |           |       |
                    |                                   |           |       |
                    |                redis://redis:6379 |           | http://qdrant:6333
                    |                                   v           v       |
                    |                         +------------+  +-----------+ |
                    |                         |   redis    |  |  qdrant   | |
                    |                         |   (:6379)  |  |  (:6333)  | |
                    |                         +-----+------+  +-----+-----+ |
                    |                               |               |       |
                    +-------------------------------|---------------|-------+
                                                    v               v
                                           [vol: redis_data] [vol: qdrant_data]
```

**Các service được khởi động & cách giao tiếp:**
- **`nginx` (`nginx:alpine`):** Điểm vào duy nhất mở cổng ra host (`80:80`, `443:443`). Chuyển tiếp request vào `upstream agent_backend` (`agent:8000`), áp dụng rate limit (`10 req/s`, burst 20, trả `429`), gắn security headers (`X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`) và tắt log cho `/health`.
- **`agent` (build từ `02-docker/production/Dockerfile`, target `runtime`):** Chạy FastAPI trên cổng nội bộ `8000` (không mở port trực tiếp ra host), chỉ khởi động sau khi `redis` và `qdrant` đều đạt trạng thái `service_healthy`.
- **`redis` (`redis:7-alpine`):** Cache session/rate limit trên cổng nội bộ `6379`, giới hạn RAM `256MB` (`allkeys-lru`), gắn named volume `redis_data`.
- **`qdrant` (`qdrant/qdrant:v1.9.0`):** Vector database cho RAG trên cổng nội bộ `6333`, gắn named volume `qdrant_data`.
- Tất cả các service giao tiếp qua mạng bridge nội bộ `internal` bằng Docker DNS (tên service làm hostname: `agent`, `redis`, `qdrant`).

**Kết quả kiểm thử qua Nginx (`docker compose -p k5-day14-docker up -d --build`):**
```text
# GET http://localhost/health
HTTP/1.1 200 OK
Server: nginx
Content-Type: application/json
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

{"status":"ok","uptime_seconds":78.3,"version":"2.0.0","timestamp":"2026-11-26T08:40:49.397670"}

# POST http://localhost/ask  -d '{"question": "Explain microservices"}'
HTTP/1.1 200 OK
Server: nginx
Content-Type: application/json
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```
*(Đã dọn sạch stack sau khi kiểm thử bằng `docker compose -p k5-day14-docker down -v`.)*

---

## Part 3: Cloud Deployment

### Exercise 3.1 / 3.2: Deploy agent Part 6 (`06-lab-complete/`) lên Cloud (Akamai Cloud / Linode)

- **Nền tảng deploy:** Akamai Cloud (Linode VPS — Ubuntu 24.04 LTS, Singapore, Docker Compose `agent` + `redis` + Caddy Reverse Proxy HTTPS)
- **Public URL:** https://139-162-46-182.sslip.io
- **Kết quả kiểm tra 4 lệnh chuẩn CP6:**
  - `GET /health` → **`200`** (`{"status":"ok",...}`)
  - `GET /ready` → **`200`** (`{"status":"ready"}`, Redis đã kết nối)
  - `POST /ask` (không có `X-API-Key`) → **`401`** (`{"detail":"Invalid or missing API key"}`)
  - `POST /ask` (có `X-API-Key` hợp lệ) → **`200`**
- **Screenshots:**
  - [Dashboard](screenshots/dashboard.png)
  - [Service running](screenshots/running.png)
  - [Test results (4 lệnh CP6)](screenshots/test.png)
- **Chi tiết triển khai & lệnh kiểm thử:** xem [DEPLOYMENT.md](DEPLOYMENT.md).

---

### So sánh `railway.toml` vs `render.yaml`

Cả hai file đều được cấu hình sẵn trong `06-lab-complete/` để mô tả cách build và chạy cùng một Docker image, nhưng khác nhau rõ về **cú pháp**, **phạm vi quản lý (single-service vs IaC multi-service)** và **cách khai báo biến môi trường / secrets**:

| Tiêu chí | `railway.toml` (Railway) | `render.yaml` (Render Blueprint) | Vì sao có sự khác biệt này? |
|---|---|---|---|
| **Định dạng** | TOML (`[build]`, `[deploy]`, `key = value`) | YAML phân cấp (`services: - type: web ...`) | TOML gọn nhẹ, ít lỗi thụt lề cho config 1 service; YAML dễ diễn đạt cấu trúc lồng nhau nhiều tầng (nhiều service + envVars + database) |
| **Phạm vi khai báo** | Cấu hình cho **1 service duy nhất** gắn với thư mục chứa file (`builder`, `healthcheckPath`, `restartPolicy`) | **Blueprint (Infrastructure as Code)**: khai báo được cả danh sách nhiều service (`web`, `worker`, `keyvalue`/Redis, `postgres`) trong cùng 1 file | Railway ưu tiên thiết lập kiến trúc project trực quan trên canvas dashboard (kéo thả thêm Redis và nối bằng `${{Redis.REDIS_URL}}`), còn Render hỗ trợ tái tạo toàn bộ stack chỉ từ một file YAML |
| **Cấu hình build & health check** | `[build] builder = "DOCKERFILE"`, `[deploy] healthcheckPath = "/health"`, `healthcheckTimeout`, `restartPolicyType` | `type: web`, `runtime: docker`, `healthCheckPath: /health` | Cùng mục đích báo nền tảng build từ `Dockerfile` và gọi `/health` để kiểm tra sống còn, nhưng Railway cho cấu hình trực tiếp `restartPolicy` ngay trong TOML |
| **Biến môi trường & Secrets** | **Không** khai báo danh sách biến/secret trong `railway.toml`; toàn bộ biến đặt trên Railway Dashboard hoặc `railway variables set` | Khai báo trực tiếp `envVars` ngay trong `render.yaml`; riêng secret **không** ghi `value:` mà dùng `generateValue: true` (Render tự sinh chuỗi ngẫu nhiên) hoặc `sync: false` (nhập tay trên dashboard) | Render muốn document đầy đủ schema biến môi trường ngay trong Blueprint mà vẫn đảm bảo nguyên tắc 12-Factor (không commit secret vào Git) |
| **Xử lý cổng (`PORT`)** | Railway inject `PORT`, app đọc `${PORT:-8000}` trong `Dockerfile` | Render inject `PORT` (mặc định `10000`), app đọc `${PORT:-8000}` trong `Dockerfile` | Cả hai đều buộc `CMD` không được hardcode cổng cố định; dùng `exec uvicorn ... --port ${PORT:-8000}` giúp chạy được trên mọi nền tảng |

---

### Exercise 3.3: Google Cloud Run CI/CD Pipeline (`03-cloud-deployment/production-cloud-run/`)

Đọc `cloudbuild.yaml` và `service.yaml`, pipeline CI/CD tự động hóa triển khai AI Agent lên Cloud Run đi qua **4 bước tuần tự** (`waitFor`) mỗi khi push code lên nhánh `main`:

1. **Step 1 (`test`):** Dùng image `python:3.11-slim` cài `requirements.txt` + `pytest` và chạy `pytest tests/ -v`; nếu test fail sẽ chặn ngay pipeline (quality gate).
2. **Step 2 (`build`):** Dùng `cloud-builders/docker` build Docker image, gắn 2 tag (`:$COMMIT_SHA` để truy vết phiên bản chính xác và `:latest`) và tận dụng `--cache-from=...:latest` để tăng tốc build.
3. **Step 3 (`push`):** Đẩy toàn bộ tag của image lên Container Registry (`gcr.io/$PROJECT_ID/ai-agent`).
4. **Step 4 (`deploy`):** Gọi `gcloud run deploy` triển khai đúng image `:$COMMIT_SHA` lên Cloud Run (`asia-southeast1`), cấu hình tài nguyên (`512Mi` RAM, `1 CPU`, `timeout=60s`), tự động scale (`min-instances=1` tránh cold start, `max-instances=10`) và nạp secret an toàn từ **Google Secret Manager** (`--set-secrets`). File `service.yaml` bổ sung đặc tả Knative dạng IaC chi tiết hơn với `containerConcurrency: 80`, `livenessProbe` (`/health`) và `startupProbe` (`/ready`).

---

## Part 4: API Security

### Exercise 4.1: API Key Authentication (`04-api-gateway/develop/app.py`)

**Phân tích mã nguồn:**
- **API key được kiểm tra ở đâu?** Trong hàm dependency `verify_api_key` (dòng 39–54) dùng `APIKeyHeader(name="X-API-Key", auto_error=False)` để lấy header `X-API-Key` và so sánh với biến môi trường `AGENT_API_KEY` (dòng 35). Dependency này được gắn vào endpoint cần bảo vệ `POST /ask` qua `_key: str = Depends(verify_api_key)` (dòng 70); riêng `/` và `/health` mở công khai cho health check.
- **Điều gì xảy ra nếu thiếu hoặc sai key?**
  - Thiếu header `X-API-Key` → trả `401 Unauthorized` (`Missing API key. Include header: X-API-Key: <your-key>`).
  - Gửi sai key → trả `403 Forbidden` (`Invalid API key.`).
- **Làm sao rotate key an toàn?**
  - Vì key đọc từ biến môi trường `AGENT_API_KEY`, ta cập nhật giá trị mới trên dashboard nền tảng và restart/rolling deploy mà không sửa mã nguồn.
  - Để **zero-downtime rotation** (không cắt kết nối đột ngột các client đang dùng key cũ): hỗ trợ đồng thời 2 key (`AGENT_API_KEY_CURRENT` và `AGENT_API_KEY_PREVIOUS`), cập nhật dần client sang key mới rồi mới xóa key cũ.

**Kết quả kiểm thử `curl -i` (`AGENT_API_KEY=secret-key-123 PORT=8013 python3 app.py`):**

1. Không có API key → **401 Unauthorized**:
```text
HTTP/1.1 401 Unauthorized
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}
```

2. Sai API key (`X-API-Key: wrong-key`) → **403 Forbidden**:
```text
HTTP/1.1 403 Forbidden
content-type: application/json

{"detail":"Invalid API key."}
```

3. Đúng API key (`X-API-Key: secret-key-123`) → **200 OK**:
```text
HTTP/1.1 200 OK
content-type: application/json

{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

---

### Exercise 4.2: JWT Authentication (`04-api-gateway/production/`)

**Luồng xác thực JWT (`auth.py` & `app.py`):**
1. Client gửi `POST /auth/token` kèm `{"username": "student", "password": "demo123"}`.
2. `authenticate_user` xác thực tài khoản; `create_token` ký một JWT bằng thuật toán `HS256` + `JWT_SECRET` chứa payload `{sub: username, role, iat, exp}` (hết hạn sau 60 phút).
3. Các request tiếp theo tới `POST /ask` đính kèm `Authorization: Bearer <token>`.
4. `verify_token` giải mã và kiểm tra chữ ký + hạn dùng một cách **stateless** (không cần tra DB ở mỗi request). Thiếu token hoặc token hết hạn → `401 Unauthorized`; token bị sửa/sai chữ ký → `403 Forbidden`.

**Kết quả kiểm thử `curl -i` (`PORT=8014 python3 app.py`, đã che token):**

1. Lấy token tại `POST /auth/token` với `student / demo123`:
```text
Token received (masked): eyJhbGciOiJIUzI1Ni...<REDACTED>
```

2. Gọi `POST /ask` không có token → **401 Unauthorized**:
```text
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"detail":"Authentication required. Include: Authorization: Bearer <token>"}
```

3. Gọi `POST /ask` có JWT hợp lệ (`Authorization: Bearer eyJhbGciOiJIUzI1Ni...<REDACTED>`) → **200 OK**:
```text
HTTP/1.1 200 OK
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"question":"Explain JWT","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":9,"budget_remaining_usd":1.6e-05}}
```

---

### Exercise 4.3: Rate Limiting (`04-api-gateway/production/rate_limiter.py`)

**Phân tích thuật toán:**
- **Thuật toán:** **Sliding Window Log** sử dụng `collections.deque` để lưu timestamp của từng request theo từng `user_id`. Mỗi khi có request mới, hàm `check()` loại bỏ các timestamp cũ nằm ngoài cửa sổ 60 giây (`while window and window[0] < now - self.window_seconds: window.popleft()`), rồi kiểm tra `len(window) >= self.max_requests`.
- **Ngưỡng giới hạn:**
  - Role `user` (`student`): **10 requests / 60 giây** (`rate_limiter_user`).
  - Role `admin` (`teacher`): **100 requests / 60 giây** (`rate_limiter_admin`).
- **Cách bypass / phân quyền limit cho admin:** Trong `app.py` dòng 141, ứng dụng đọc `role` từ JWT payload để chọn limiter riêng (`limiter = rate_limiter_admin if role == "admin" else rate_limiter_user`); nếu muốn bypass hoàn toàn cho admin thì chỉ cần bỏ qua `limiter.check()` khi `role == "admin"`.

**Kết quả vòng lặp kiểm thử (gửi liên tiếp request #1 đến #12 bằng token của `student`):**
```text
Request #1  -> HTTP 200 (remaining: 9)
Request #2  -> HTTP 200
Request #3  -> HTTP 200
Request #4  -> HTTP 200
Request #5  -> HTTP 200
Request #6  -> HTTP 200
Request #7  -> HTTP 200
Request #8  -> HTTP 200
Request #9  -> HTTP 200
Request #10 -> HTTP 200
Request #11 -> HTTP 429 (chặn ngay khi vượt 10 req/phút)
Request #12 -> HTTP 429
```

Chi tiết response `curl -i` ở Request #11 (**429 Too Many Requests**):
```text
HTTP/1.1 429 Too Many Requests
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
x-ratelimit-reset: 1795684718
retry-after: 59
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

---

### Exercise 4.4: Cost Guard (`04-api-gateway/production/cost_guard.py`)

**Quan sát bản mẫu hiện tại (`GET /me/usage` sau 10 request thành công):**
```text
HTTP/1.1 200 OK
content-type: application/json

{"user_id":"student","date":"2026-11-26","requests":10,"input_tokens":40,"output_tokens":304,"cost_usd":0.000188,"budget_usd":1.0,"budget_remaining_usd":0.999812,"budget_used_pct":0.0}
```
Trong bản mẫu, `CostGuard` tính tiền dựa trên `input_tokens` (`$0.00015 / 1K`) và `output_tokens` (`$0.0006 / 1K`), chặn khi vượt ngân sách cá nhân (`402 Payment Required`), chặn toàn hệ thống khi vượt ngân sách tổng (`503 Service Unavailable`) và log cảnh báo khi đạt `80%`. Tuy nhiên, trạng thái hiện lưu trong RAM (`self._records` dict) nên sẽ mất khi restart và không đồng bộ khi chạy nhiều instance.

**Cách thiết kế Cost Guard chuẩn production bằng Redis (ngân sách $10/tháng/user):**
1. **Đặt khóa theo tháng:** `key = f"budget:{user_id}:{YYYY-MM}"` (dùng UTC) để mỗi user tách biệt ngân sách và tự động sang khóa mới khi bước qua tháng mới.
2. **Kiểm tra trước khi gọi LLM (`check_budget`):** Đọc tổng chi phí hiện tại từ Redis (`current = float(r.get(key) or 0.0)`). Nếu `current + estimated_cost > MONTHLY_BUDGET_USD` (hoặc `current >= budget`), từ chối ngay với `HTTP 402 Payment Required` trước khi phát sinh chi phí LLM.
3. **Ghi nhận chi phí atomically (`record_cost`):** Dùng lệnh `INCRBYFLOAT` của Redis để cộng dồn chi phí (tránh race condition khi nhiều request/instance chạy song song) và đặt `EXPIRE` khoảng 32–35 ngày (hoặc 2 ngày nếu là daily budget) để Redis tự dọn key cũ.
4. **Cảnh báo sớm:** Nếu tổng chi phí vượt ngưỡng 80% budget, ghi structured log mức `WARNING` để vận hành biết trước khi user bị chặn.

**Vì sao hệ thống AI Agent bắt buộc phải có cả Rate Limit lẫn Cost Guard?**
- **Rate Limit** bảo vệ **tốc độ truy cập và tải hệ thống** (requests/phút), chống spam, brute-force và DoS làm nghẽn CPU/worker.
- **Cost Guard** bảo vệ **ngân sách tài chính** ($/ngày hoặc $/tháng), chống trường hợp user gửi số lượng request rất ít (vẫn qua được rate limit) nhưng mỗi request chứa ngữ cảnh dài hàng chục nghìn token hoặc kích hoạt nhiều vòng lặp tool-calling làm đội hóa đơn LLM. Hai cơ chế này bổ trợ cho nhau ở hai chiều độc lập (tần suất vs chi phí).

---

## Part 5: Scaling & Reliability

### Exercise 5.1: Health Check vs Readiness Check (`05-scaling-reliability/develop/app.py`)

**Phân biệt Liveness (`/health`) và Readiness (`/ready`):**

| Tiêu chí | `GET /health` (Liveness Probe) | `GET /ready` (Readiness Probe) |
|---|---|---|
| **Câu hỏi kiểm tra** | Tiến trình (process) agent còn sống không? | Agent đã sẵn sàng nhận traffic từ người dùng chưa? |
| **Khi nào trả lỗi** | Process treo/chết (timeout hoặc non-200) | Đang khởi động chưa load xong, đang shutdown (`_is_ready = False`), hoặc mất kết nối dependency (Redis/DB → `503`) |
| **Hành động của nền tảng** | Orchestrator / Cloud platform **khởi động lại (restart)** container | Load balancer **tạm rút instance khỏi danh sách nhận traffic** (không restart ngay) |
| **Lưu ý quan trọng** | Khi Redis chết, `/health` **vẫn nên trả `200`** để tránh vòng lặp restart vô ích (crash loop) | Khi Redis chết, `/ready` **phải trả `503`** để báo hệ thống chưa sẵn sàng phục vụ |

**Kết quả kiểm thử thực tế (`PORT=8015 python3 app.py` trên WSL2 Ubuntu):**
```text
# GET http://localhost:8015/health
HTTP/1.1 200 OK
content-type: application/json

{"status":"ok","uptime_seconds":0.3,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T09:49:22.411239+00:00","checks":{"memory":{"status":"ok","note":"psutil not installed"}}}

# GET http://localhost:8015/ready
HTTP/1.1 200 OK
content-type: application/json

{"ready":true,"in_flight_requests":1}
```

---

### Exercise 5.2: Graceful Shutdown (`05-scaling-reliability/develop/app.py`)

**Cơ chế hoạt động:**
1. Middleware `track_requests` (dòng 72–81) tăng `_in_flight_requests` khi có request mới và giảm trong khối `finally` khi hoàn tất.
2. Đăng ký signal handler cho `SIGTERM` và `SIGINT` (dòng 186–187) và cấu hình `timeout_graceful_shutdown=30` ở `uvicorn.run(...)` (dòng 198).
3. Khi nền tảng gửi `SIGTERM`, uvicorn ngừng nhận kết nối mới, chạy phần shutdown của `lifespan` (dòng 54–66): đặt `_is_ready = False` (khiến `/ready` trả `503`), chờ các request đang chạy hoàn tất (`_in_flight_requests == 0`, tối đa 30 giây), rồi mới thoát sạch với exit code `0`.

**Kết quả kiểm thử thực tế (gửi 2 request `POST /ask` song song, sau 0.4 giây gửi `kill -SIGTERM <PID>`):**

Response nhận được ở client — **cả 2 request đều hoàn tất `200 OK`, không bị cắt ngang:**
```text
# Request 1 (POST /ask?question=hello)
HTTP/1.1 200 OK
{"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}

# Request 2 (POST /ask?question=graceful)
HTTP/1.1 200 OK
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

Log phía server xác nhận thứ tự tắt an toàn:
```text
INFO:     Shutting down
INFO:     127.0.0.1:33694 - "POST /ask?question=hello HTTP/1.1" 200 OK
INFO:     127.0.0.1:33700 - "POST /ask?question=graceful HTTP/1.1" 200 OK
INFO:     Waiting for application shutdown.
2026-11-26 16:49:28,652 INFO 🔄 Graceful shutdown initiated...
2026-11-26 16:49:28,652 INFO ✅ Shutdown complete
INFO:     Application shutdown complete.
INFO:     Finished server process [14241]
2026-11-26 16:49:28,653 INFO Received signal 15 — uvicorn will handle graceful shutdown
```

---

### Exercise 5.3: Stateless Design (`05-scaling-reliability/production/app.py`)

- **Tại sao lưu state trong RAM bị lỗi khi scale?** Khi chạy nhiều instance sau load balancer (ví dụ 3 container `agent`), mỗi container có vùng nhớ RAM riêng. Nếu Request 1 của User A lưu `conversation_history` vào dict trong RAM của Instance 1, thì Request 2 rơi vào Instance 2 sẽ không tìm thấy lịch sử hội thoại; ngoài ra, mọi restart/deploy sẽ làm mất sạch state.
- **Cách thiết kế Stateless trong `production/app.py`:**
  - Chuyển toàn bộ session ra kho lưu trữ ngoài **Redis** (`REDIS_URL=redis://redis:6379/0`).
  - `save_session()` (dòng 59–65) dùng `_redis.setex(f"session:{session_id}", 3600, json.dumps(data))` (có TTL 1 giờ để tự dọn session cũ).
  - `load_session()` (dòng 68–73) đọc lại JSON từ Redis theo `session:{session_id}`.
  - Mọi instance đều bình đẳng: bất kỳ instance nào cũng xử lý được mọi request và trả về `served_by: INSTANCE_ID` để dễ quan sát phân tải.

---

### Exercise 5.4 & 5.5: Load Balancing (3 instances) và Kiểm thử Stateless (`test_stateless.py`)

**Triển khai stack (`05-scaling-reliability/production/`):**
```bash
docker compose -p k5-day14-scaling up -d --build --scale agent=3
python test_stateless.py
```
- Stack chạy **Nginx** mở cổng `8080` (`nginx.conf` cấu hình `upstream agent_cluster` trỏ `agent:8000` với Docker DNS round-robin và `proxy_next_upstream error timeout http_503`), **3 container `agent`**, và **1 container `redis`**.

**Kết quả chạy `python test_stateless.py` với 3 instance đang hoạt động:**
```text
Session ID: d40e50a0-6800-419d-9ecd-346d22e64ca9

Request 1: [instance-0e79ad]  Q: What is Docker?
Request 2: [instance-12753e]  Q: Why do we need containers?
Request 3: [instance-ccc0f4]  Q: What is Kubernetes?
Request 4: [instance-0e79ad]  Q: How does load balancing work?
Request 5: [instance-12753e]  Q: What is Redis used for?

Total requests: 5
Instances used: {'instance-ccc0f4', 'instance-0e79ad', 'instance-12753e'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

**Kiểm thử chịu lỗi (tắt 1 instance `docker stop k5-day14-scaling-agent-1` rồi chạy lại `python test_stateless.py`):**
```text
Session ID: dda10f01-0ce8-4257-92a5-4863c6445418
Total requests: 5
Instances used: {'instance-12753e', 'instance-0e79ad'}
✅ All requests served despite different instances!
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

**Giải thích kết quả:**
1. Nginx chia đều 5 request qua cả 3 container (`instance-0e79ad`, `instance-12753e`, `instance-ccc0f4`), nhưng khi đọc `GET /chat/{session_id}/history` vẫn còn đủ 10 tin nhắn (5 câu hỏi + 5 câu trả lời) vì toàn bộ lịch sử nằm tập trung trên Redis.
2. Khi tắt đột ngột 1 container `agent`, nhờ `proxy_next_upstream error timeout http_503` của Nginx và thiết kế stateless, 2 container còn lại tiếp tục phục vụ 100% request không lỗi và không mất dữ liệu phiên.
*(Đã dọn sạch stack bằng `docker compose -p k5-day14-scaling down -v`.)*

---

## Part 6: Final Project — Output `check_production_ready.py`

Chạy đầy đủ (có Docker) trong WSL2 Ubuntu (`os.name = posix`, `Python 3.12.3`, `Docker 29.1.3`) tại `06-lab-complete/`:

```bash
python3 check_production_ready.py
```

Kết quả đạt **`PASS 12/12` (43/43 checks passed)** — Docker image multi-stage chỉ `69 MB` (`< 500 MB`), `docker stop` thoát êm với `exit code 0` trong `0.7s`:

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 43/43 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

---

## AI Log

| Phần | Hỏi AI gì | AI hỗ trợ gì | Tự kiểm tra & chỉnh sửa |
|---|---|---|---|
| CP1 (Part 1) | Hướng dẫn làm bài và thực hiện Checkpoint 1 (phân tích anti-pattern, chạy thử bản `develop` và `production`, lập bảng so sánh) | Đọc đối chiếu `develop/app.py`, `production/app.py`, `production/config.py`; hỗ trợ chạy kiểm thử trên WSL2 Ubuntu và tổng hợp bảng so sánh vào `MISSION_ANSWERS.md` | Đã trực tiếp đối chiếu từng dòng code trong `01-localhost-vs-production/`, chạy thật các lệnh `curl` trên WSL2 (`Python 3.12.3`, `os.name = posix`), xác nhận kết quả HTTP 200/422 và log server trước khi đưa vào báo cáo |
| CP2 (Part 2) | Gỡ lỗi `docker build` sai ngữ cảnh, thiếu `.env.local` khi chạy `docker compose` và điền kết quả CP2 | Giải thích build context từ gốc repo, lệnh tạo `.env.local` + cờ `-p`, đọc `Dockerfile`/`docker-compose.yml`/`nginx.conf` và tổng hợp phần Part 2 | Đã tự build 2 image (`my-agent:develop` 1.67 GB, `my-agent:advanced` 240 MB), chạy và kiểm thử trực tiếp container `develop` và Docker Compose stack qua Nginx (`GET /health`, `POST /ask`), rồi dọn sạch stack |
| CP3 (Part 4) | Thực hiện Checkpoint 3 (API Key auth, JWT, Rate Limiting, Cost Guard) | Đọc đối chiếu `04-api-gateway/develop` và `production`, chạy kiểm thử `curl -i` trong WSL2 và tổng hợp phần Part 4 vào `MISSION_ANSWERS.md` | Đã kiểm chứng trực tiếp các mã phản hồi thực tế 401/403/200 (API Key), 401/200 (JWT), vòng lặp 12 request hit 429 ở request #11 (kèm header `Retry-After`) và `/me/usage`, đã che JWT token trước khi ghi vào bài |
| CP4 (Part 5) | Hướng dẫn và thực hiện Checkpoint 4 (Health/Readiness check, Graceful shutdown, Stateless + Redis + Nginx 3 instances) | Đọc đối chiếu `05-scaling-reliability/develop` và `production`, chạy kiểm thử SIGTERM trong WSL2, chạy Docker Compose `--scale agent=3` + `test_stateless.py` và điền mục Part 5 | Đã kiểm chứng trực tiếp `/health` & `/ready` (200), 2 request in-flight vẫn hoàn tất 200 khi nhận `SIGTERM`, 5 request chia đều qua 3 instance (`instance-0e79ad`, `instance-12753e`, `instance-ccc0f4`) và vẫn giữ đủ 10 message khi tắt 1 instance, rồi dọn stack |
| CP5 (Part 6) | Hướng dẫn chi tiết theo 4 nhóm cho `06-lab-complete/` và hỗ trợ hoàn thiện Nhóm 4 (`lifespan`, `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `railway.toml`, `render.yaml`) | Phân tích yêu cầu 12 tiêu chí trong `06-lab-complete/README.md`, review code Nhóm 1–3 (`config.py`, `redis_client.py`, `auth.py`, `rate_limiter.py`, `cost_guard.py`, `main.py`) và hoàn thiện cấu hình Nhóm 4 | Đã tự viết Nhóm 1–3, kiểm tra từng bước qua `--static-only` và `--skip-docker`, cuối cùng chạy bản chấm đầy đủ `python3 check_production_ready.py` trong WSL2 (có Docker) đạt `PASS 12/12` (`43/43 checks passed`, image `69 MB`, `docker stop` `0.7s`) |
| CP6 (Part 3) | Hướng dẫn triển khai `06-lab-complete/` lên Akamai Cloud (Linode), cấu hình Firewall/Caddy HTTPS, so sánh `railway.toml` vs `render.yaml` và phân tích pipeline Cloud Run | Hướng dẫn mở Inbound Firewall (`22/80/443`), cấu hình Docker Compose + Caddy `sslip.io`, viết bảng so sánh `railway.toml` vs `render.yaml`, mô tả 4 bước `cloudbuild.yaml`/`service.yaml` và tạo `DEPLOYMENT.md` | Đã tự tạo VPS Linode `Lab14`, cấu hình Firewall `lab14`, dựng Docker Compose (`agent` + `redis`) và Caddy HTTPS tại `https://139-162-46-182.sslip.io`, kiểm chứng trực tiếp `/health` (200), `/ready` (200), `/ask` không key (401) và có key (200) |
| CP7 (Part 7 — Bước 1) | Thực hiện load test 4 mức concurrency, so sánh `MOCK_SLOW_RATE`, eval v1/v2, sửa `KNOWLEDGE_BASE` đạt 23/23 và viết `BENCHMARK_REPORT.md` mục 1–3 | Chạy script load test & eval thực tế trong WSL2, bổ sung 2 mục `jwt` và `hpa` vào `KNOWLEDGE_BASE`, tạo `.github/workflows/eval.yml` và tổng hợp số liệu khớp 100% file JSON vào `BENCHMARK_REPORT.md` | Đã kiểm chứng trực tiếp cả 10 file JSON trong `reports/`, xác nhận `eval_v2_fixed.json` đạt `23/23 (100%)` không regression (exit code 0) và đối chiếu từng con số trong báo cáo với file JSON |
| CP8 (Part 7 — Bước 2) | Chạy full Observability stack (Prometheus, Grafana, Jaeger, Locust), sửa lỗi `PYTHONUSERBASE` ở `production/Dockerfile`, chạy Locust scale 1 vs 3, thí nghiệm phá hệ thống và hoàn thiện `BENCHMARK_REPORT.md` | Phát hiện và sửa thiếu `ENV PYTHONUSERBASE=/home/agent/.local` trong `production/Dockerfile`, chạy `promtool test rules`, chạy Locust headless `scale_1` & `scale_3`, trích xuất slow/error trace + log `trace_id`, kích hoạt đồng thời 3 alert firing và chụp 4 ảnh Part 7 | Đã kiểm tra trực quan từng ảnh (`grafana-dashboard.png`, `jaeger-slow-trace.png`, `jaeger-error-trace.png`, `prometheus-alert-firing.png`), đối chiếu khớp 100% số liệu trong `BENCHMARK_REPORT.md` với `scale_1_stats.csv`/`scale_3_stats.csv` và dọn sạch Docker stack (`down -v`) |
