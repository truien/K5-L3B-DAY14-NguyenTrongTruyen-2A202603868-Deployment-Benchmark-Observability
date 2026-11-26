# Deployment Information

## Public URL
https://139-162-46-182.sslip.io

## Platform
Akamai Cloud (Linode — Ubuntu 24.04 LTS, Singapore region) chạy Docker Compose (`06-lab-complete/docker-compose.yml`: FastAPI Agent + Redis 7 Alpine) phía sau Caddy Reverse Proxy (tự động cấp chứng chỉ HTTPS Let's Encrypt).

*(Repo đồng thời cung cấp sẵn file cấu hình nền tảng [06-lab-complete/railway.toml](06-lab-complete/railway.toml) và [06-lab-complete/render.yaml](06-lab-complete/render.yaml) đã đạt `PASS 12/12`.)*

## Test Commands

### 1. Health Check (Liveness — expected `200`)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' "https://139-162-46-182.sslip.io/health"
# Expected: 200
# Body: {"status":"ok","environment":"development","uptime_seconds":...}
```

### 2. Readiness Check (Redis connected — expected `200`)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' "https://139-162-46-182.sslip.io/ready"
# Expected: 200
# Body: {"status":"ready"}
```

### 3. API Test without API Key (expected `401`)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://139-162-46-182.sslip.io/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
# Expected: 401
# Body: {"detail":"Invalid or missing API key"}
```

### 4. API Test with API Key (expected `200`)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://139-162-46-182.sslip.io/ask" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{"user_id": "test", "question": "Hello"}'
# Expected: 200
```

## Environment Variables Set (trên server, không commit vào Git)
- `PORT`
- `ENVIRONMENT`
- `AGENT_API_KEY`
- `REDIS_URL`
- `RATE_LIMIT_PER_MINUTE`
- `DAILY_BUDGET_USD`
- `MONTHLY_BUDGET_USD`

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
