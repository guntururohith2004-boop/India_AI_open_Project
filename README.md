# Tomato Live — Order Dispatch & Live Tracking Platform

Full-stack order dispatch and live tracking system built with FastAPI, PostgreSQL, Redis GEO, SSE/WebSockets, and React + Vite.

- **`tomato_backend/`** — Order API, async queue dispatch worker, Redis GEO location store, SSE/WebSocket live tracking, signed payment webhooks, and tool-grounded AI support.
- **`tomato_frontend/`** — React + Vite operations and customer portal.
- **Architecture Details:** See [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Setup

### Backend (`tomato_backend/`)
```bash
cd tomato_backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```
- OpenAPI / Swagger UI: `http://127.0.0.1:8000/docs`
- Health Check: `GET /health`
- Run Integration Tests: `python -m pytest -v`
- Run 200-order / 100-rider Simulator: `python scripts/simulator.py --in-process`

### Frontend (`tomato_frontend/`)
```bash
cd tomato_frontend
npm install
cp .env.example .env
npm run dev
```

---

## Environment Variables (`.env.example`)
See [tomato_backend/.env.example](tomato_backend/.env.example) and [tomato_frontend/.env.example](tomato_frontend/.env.example):
- `ENABLE_EVAL_HOOKS=true` (enables `POST /api/eval/actors`)
- `PAYMENT_WEBHOOK_SECRET=whsec_aiopen_r2_test`
- `DATABASE_URL` (PostgreSQL in production; SQLite default locally)
- `REDIS_URL` (Redis GEO; automatic in-memory Haversine fallback if unset)

---

## Test Logins & Actor Seeding
- **Automated / Demo Seeding:** `POST /api/eval/actors` with `{"riders": 2, "restaurants": 1, "customers": 1, "near": {"lat": 12.9716, "lng": 77.5946}, "rider_capacity": 2}` returns ready-to-use JWT `token`s and `id`s for all roles.
- **Manual Signup / Login:** `POST /api/auth/signup` and `POST /api/auth/login` (`customer`, `restaurant`, `rider`, `admin`).

---

## Feature Status

| Requirement | Status | Details |
| :--- | :--- | :--- |
| M1 Auth, Roles & Error Format | Done | JWT roles + unified `{"error": {"code", "message"}}` |
| M2 Order State Machine & Idempotency | Done | `Idempotency-Key` + `PLACED → ACCEPTED → READY → PICKED_UP → DELIVERED` |
| M3 Rider Locations & 60s Offline | Done | Redis GEO + `SETEX` TTL (with in-memory fallback) |
| M4 Async Queue Dispatch & Concurrency | Done | 4-worker `asyncio.Queue`, 30s timeout, atomic SQL locks |
| M5 Live Tracking & ETA | Done | SSE (`GET /api/orders/:id/track`) + WebSocket (`/ws/orders/:id`) |
| M6 Signed Payment Webhook | Done | HMAC-SHA256 `X-Signature`, replay window, event deduplication |
| M7 AI Support | Done | `POST /api/support/ask` via live tool calls + delay classification |
| G1 Dispatch Race Tests | Done | 5/5 `pytest` integration tests passing |
| G2 200-Order / 100-Rider Simulator | Done | `tomato_backend/scripts/simulator.py` |
| Bonus: 2-Order Batching, Surge, Rate Limit | Done | Route batching (`<= 3km`), demand surge, `slowapi` rate limiting |

---

## AI Usage Log
- AI coding assistance was used to scaffold FastAPI routers, SQLAlchemy models, React UI components, pytest integration tests, and documentation; all dispatch concurrency, webhook verification, and live Render + PostgreSQL + Redis GEO deployments were verified end-to-end.
