## fintrade IQ — Stock Market Analysis, Prediction & AI Chatbot

Full-stack app with:
- **Backend**: FastAPI + PostgreSQL + Redis + yfinance + scikit-learn + JWT auth (user/admin)
- **Data provider**: Upstox WebSocket realtime streaming with Yahoo Finance polling fallback
- **Frontend**: Next.js (App Router) + Tailwind (dark glass UI) + Lucide + ApexCharts

### Prerequisites
- **Docker Desktop**: required for the full stack (`docker compose`)
- **Python**: 3.11+ (only if you run the API locally instead of Docker)
- **Node.js**: 18+ (only if you run the frontend locally instead of Docker)

### Quickstart (full stack in Docker)

From the **repo root**:

```bash
docker compose up -d --build
```

This starts:

| Service    | Port | URL |
|------------|------|-----|
| **Web** (Next.js) | 3000 | `http://localhost:3000` |
| **API** (FastAPI) | 8000 | `http://localhost:8000/docs` |
| **PostgreSQL** | 5432 | (for local tools / migrations) |
| **Redis** | 6379 | |

Optional: create a `.env` next to `docker-compose.yml` to set `JWT_SECRET` or `CORS_ORIGINS` (see compose file).

### Quickstart (Backend + Infra only, no Docker UI)

**Option A — API + databases in Docker (no Next.js container)**

From the repo root:

```bash
docker compose up -d --build postgres redis api
```

This starts **Postgres**, **Redis**, and the **FastAPI** app on **`http://localhost:8000`**.

API docs: `http://localhost:8000/docs`

Then run the frontend locally: `cd frontend && npm install && npm run dev`.

**Option B — databases in Docker, API on your machine**

1) Start databases + build is optional; you only need Postgres + Redis:

```bash
docker compose up -d postgres redis
```

2) Create a virtualenv and install backend deps:

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

3) Configure env:
- Copy `.env.example` to `.env` and fill values (especially `JWT_SECRET` and `LLAMA_API_URL` if using the chatbot).

4) Run the API:

```bash
uvicorn app.main:app --reload --port 8000
```

API docs: `http://localhost:8000/docs`

### Quickstart (Frontend)
1) Install Node.js 18+.
2) Install deps and run:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:3000`

API calls from the browser go to **`/api/*` on the same origin**; Next.js proxies them to the backend (`BACKEND_URL`, default `http://127.0.0.1:8000`). **Keep the FastAPI server running** while using the UI, or you’ll see connection / “failed to fetch” errors.

Optional: copy `frontend/.env.example` to `frontend/.env.local` and adjust `BACKEND_URL` if your API is not on port 8000.

### Roles
- **user**: search stocks, charts, prediction, chatbot, manage watchlist
- **admin**: user management, API usage metrics, refresh data

