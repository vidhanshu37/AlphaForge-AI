# AlphaForge AI — Setup and Run Guide

Everything you need to go from a fresh `git clone` to a running app on your
machine. For deployed/CI setup see [`docs/deployment.md`](docs/deployment.md);
for architecture see [`docs/architecture.md`](docs/architecture.md).

- [1. What you are running](#1-what-you-are-running)
- [2. Prerequisites](#2-prerequisites)
- [3. Environment files](#3-environment-files)
- [4. Database setup](#4-database-setup)
- [5. Run the backend](#5-run-the-backend)
- [6. Run the frontend](#6-run-the-frontend)
- [7. First run checklist](#7-first-run-checklist)
- [8. Run everything with Docker Compose](#8-run-everything-with-docker-compose)
- [9. Environment variable reference](#9-environment-variable-reference)
- [10. Troubleshooting](#10-troubleshooting)

---

## 1. What you are running

Two services plus a database:

| Piece | Folder | Default URL |
| --- | --- | --- |
| Backend (FastAPI + LangGraph) | `backend/` | `http://127.0.0.1:8000` — OpenAPI at `/docs` |
| Frontend (Next.js 16) | `frontend/` | `http://127.0.0.1:3000` |
| MongoDB | external | `mongodb://localhost:27017` |

The backend is stateless: users, portfolios, trades, memories and LangGraph
checkpoints all live in MongoDB. Gemini powers the agents and the embeddings.

---

## 2. Prerequisites

| Tool | Version | Why |
| --- | --- | --- |
| **Python** | 3.12 (pinned in `backend/.python-version`) | Backend runtime |
| **uv** | latest | Installs Python + dependencies from `uv.lock` |
| **Node.js** | 22.13+ (latest 22 LTS) | Frontend |
| **MongoDB** | 6+ local, or MongoDB Atlas | Data store |
| **Gemini API key** | free tier is fine | Every LLM call and embedding |

Install links: [uv](https://docs.astral.sh/uv/getting-started/installation/) ·
[Node.js](https://nodejs.org/) · [MongoDB Community](https://www.mongodb.com/try/download/community) ·
[Atlas](https://www.mongodb.com/cloud/atlas/register) · [Gemini key](https://aistudio.google.com/apikey)

Quick version check (PowerShell):

```powershell
python --version
uv --version
node --version
npm --version
```

`npm install` prints `EBADENGINE` warnings if you are on Node 22.0–22.12 (one dev
dependency wants `^22.13.0`). It is harmless for `npm run dev`; upgrade Node if
you also want a warning-free `npm run lint`.

`uv` manages the Python version itself, so a system Python of 3.13/3.14 is fine —
`uv sync` creates the project venv with 3.12 (downloading it if needed).

---

## 3. Environment files

Three example files are committed. Copy each to its real name; **never commit the
`.env` files** (they are git-ignored).

| Example | Copy to | Used by |
| --- | --- | --- |
| `backend/.env.example` | `backend/.env` | Backend when run locally |
| `frontend/.env.example` | `frontend/.env.local` | Frontend when run locally |
| `.env.example` (repo root) | `.env` | Docker Compose only |

```powershell
# from the repo root
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env.local
```

Then open `backend/.env` and set the two required values:

```dotenv
GOOGLE_API_KEY=your-gemini-api-key
JWT_SECRET=your-generated-random-secret
```

Generate a strong secret:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

> **Do not leave `JWT_SECRET` blank or as `mysecret`.** It signs session tokens;
> the default is published in this repo, so anyone could forge a login. The
> server logs a warning at startup if it detects the default.

The frontend example already points at `http://localhost:8000`, which is correct
for local development. You only need `frontend/.env.local` if you change that
port — and remember it is baked in **at build time**.

`CORS_ORIGIN` lists every origin the browser may use. The examples include both
`http://localhost:3000` and `http://127.0.0.1:3000`, because those are different
origins to a browser — add your deployed frontend URL when you get there.

---

## 4. Database setup

### Option A — local MongoDB (simplest)

`MONGODB_URI=mongodb://localhost:27017` is already the default. Start the
service (`MongoDB` on Windows services, `brew services start mongodb-community`
on macOS, `sudo systemctl start mongod` on Linux) and leave the DB name as
`alphaforge`. Beanie creates collections and indexes on first startup.

Everything works locally **except the learning loop**: memory recall needs Atlas
Vector Search. Lessons are still written, but recall reports
`index_unavailable`.

### Option B — MongoDB Atlas (full functionality, free tier works)

1. Create a free cluster at [cloud.mongodb.com](https://cloud.mongodb.com).
2. Create a database user and allow your IP (Network Access).
3. Copy the connection string into `backend/.env`:

   ```dotenv
   MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

4. Create the vector index (Atlas UI → your cluster → **Atlas Search** →
   **Create Search Index** → **Atlas Vector Search** → JSON editor) on the
   `alphaforge.memories` collection, named `memory_vector_index`:

   ```json
   {
     "fields": [
       { "type": "vector", "path": "embedding", "numDimensions": 1536, "similarity": "cosine" },
       { "type": "filter", "path": "user_id" },
       { "type": "filter", "path": "type" },
       { "type": "filter", "path": "ticker" }
     ]
   }
   ```

   It must be a **Vector Search** index (`fields`), not an Atlas Search index
   (`mappings`) — the wrong kind matches nothing, forever, with no error.
   `numDimensions` must equal `EMBEDDING_DIMENSIONS` (1536).

> The app connects once at startup and retries up to five times (Atlas can
> refuse TLS handshakes for a minute after a cluster resumes). If it still
> fails, check the URI, password and IP allow-list.

---

## 5. Run the backend

Run these **from `backend/`** — `.env` is read relative to the working directory.

```powershell
cd backend
uv sync
uv run uvicorn app.main:app --reload --port 8000
```

On startup you should see uvicorn serving on `http://127.0.0.1:8000`. Then:

- API root: <http://127.0.0.1:8000/> → `{"message": "AlphaForge AI API", ...}`
- Health: <http://127.0.0.1:8000/api/health>
- Swagger UI: <http://127.0.0.1:8000/docs>

> **Use `127.0.0.1`, not `localhost`.** On Windows, `localhost` can resolve to
> IPv6 `::1` first, while uvicorn listens on IPv4 only. If another service
> (another project's Docker container, for example) owns port 8000 on `::1`, the
> browser talks to *that* service and you get `{"detail":"Not Found"}` for
> `/api/health` even though your server is running fine. Check with
> `Get-NetTCPConnection -LocalPort 8000 -State Listen`, then either stop the other
> service or pick another port:
>
> ```powershell
> uv run uvicorn app.main:app --reload --host 127.0.0.1 --port 8010
> # then set NEXT_PUBLIC_API_URL=http://127.0.0.1:8010 in frontend/.env.local
> ```

Common `uv sync` issues:

- `No interpreter found for Python 3.12` → `uv python install 3.12`, then retry.
- `pandas-ta` / `yfinance` build failures → make sure you are on 64-bit Python
  (uv's managed build is) and that no proxy blocks PyPI.

---

## 6. Run the frontend

In a **second terminal**:

```powershell
cd frontend
npm install
npm run dev
```

Open <http://127.0.0.1:3000>. The app talks to `NEXT_PUBLIC_API_URL`
(`http://localhost:8000` by default) and appends `/api` internally — so do not
add `/api` to the variable. If port 8000 is shared with another service, set it
to `http://127.0.0.1:8010` (matching the backend port) in `frontend/.env.local`.

Useful frontend commands:

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Production build (`output: "standalone"`) |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Type check |

---

## 7. First run checklist

1. Both terminals are running and `http://127.0.0.1:8000/api/health` responds.
2. Open <http://127.0.0.1:3000> → you are redirected to `/login`.
3. **Sign up** (allowed while `ALLOW_REGISTRATION=true`). You get a paper book
   with `STARTING_CASH` in `BASE_CURRENCY`.
4. Go to **Scanner** and run a scan. It discovers movers live from Yahoo and
   ranks them with one Gemini call — the first request can take a few seconds.
5. Open a stock (e.g. `/stock/RELIANCE.NS` or `/stock/AAPL`), then **Analyze**.
   The LangGraph workflow streams over SSE; if the four agents disagree you get
   the Bull vs Bear debate.
6. Buy a little on paper, then sell it — the sell triggers the reflection agent
   that writes a lesson to memory (visible in **Reports** / memory endpoints).
7. Generate a **daily report** from the Reports page.

> Useful sanity checks while poking around:
> `GET /api/scanner/`, `GET /api/market/sessions`,
> `GET /api/memory/health` (tells you whether the Atlas index is live),
> `GET /api/reports/quota` (how much Gemini budget is left today).

Free-tier reality check: the defaults allow 12 Gemini requests/minute and 400/day
per backend process. A scan plus a couple of analyses can use a chunk of that.
If agents start returning fallbacks (`valid: false`), check quota first.

---

## 8. Run everything with Docker Compose

Requires Docker Desktop. Compose reads the **repo-root** `.env` — it does not
read `backend/.env`.

```powershell
Copy-Item .env.example .env
# edit .env: set GOOGLE_API_KEY, JWT_SECRET, and NEXT_PUBLIC_API_URL
docker compose up --build
```

Notes:

- `NEXT_PUBLIC_API_URL` is **required** by `docker-compose.yml` (it is a build
  arg baked into the frontend bundle). Compose refuses to build without it.
- Host ports default to 8000/3000 but can be remapped without editing the file:
  set `BACKEND_HOST_PORT` / `FRONTEND_HOST_PORT` in `.env` (and make
  `NEXT_PUBLIC_API_URL` use the same backend port).
- In the root example, `MONGODB_URI` uses `host.docker.internal:27017` so the
  container can reach a MongoDB running on the host. Use an Atlas URI instead
  if you prefer.
- The frontend container starts only after the backend passes its health check.
- Stop with `Ctrl+C`, or `docker compose down`.

> Local `uv run` and `npm run dev` never touch the Dockerfiles or Compose file —
> those are for the containerized/deployed path only. Nothing needs to be
> commented out to develop locally.

---

## 9. Environment variable reference

### Backend (`backend/.env`)

| Variable | Default | Notes |
| --- | --- | --- |
| `APP_NAME` / `APP_ENV` / `API_PREFIX` | `AlphaForge AI` / `development` / `/api` | |
| `JWT_SECRET` | `mysecret` | **Set it.** Signs session tokens |
| `JWT_ALGORITHM` | `HS256` | |
| `ACCESS_TOKEN_TTL_MINUTES` | `10080` | 7 days |
| `ALLOW_REGISTRATION` | `true` | Set `false` to lock sign-ups |
| `MONGODB_URI` | `mongodb://localhost:27017` | Atlas needed for recall |
| `MONGODB_DB` | `alphaforge` | |
| `VECTOR_INDEX_NAME` | `memory_vector_index` | Must match the Atlas index |
| `EMBEDDING_DIMENSIONS` | `1536` | Must match `numDimensions` |
| `CHECKPOINT_*` | `checkpoints` / `checkpoint_writes` / `259200` | LangGraph state, TTL 3 days |
| `CORS_ORIGIN` | `http://localhost:3000` | **Singular**; comma-separated |
| `GOOGLE_API_KEY` | — | **Required.** Chat + embeddings |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | |
| `EMBEDDING_MODEL` | `models/gemini-embedding-2` | |
| `GEMINI_RPM` / `GEMINI_TPM` / `GEMINI_RPD` | `12` / `200000` / `400` | Chat budget |
| `EMBEDDING_RPM` / `EMBEDDING_TPM` / `EMBEDDING_RPD` | `80` / `24000` / `800` | Embedding budget |
| `QUOTA_RESET_TIMEZONE` | `America/Los_Angeles` | Daily rollover |
| `NEWS_LANG` / `NEWS_COUNTRY` / `NEWS_DAYS` | `en` / *(empty)* / `7` | Country is a fallback |
| `FOREX_API_URL` / `FOREX_CACHE_TTL` / `FOREX_TIMEOUT` | Frankfurter / `3600` / `10.0` | FX rates |
| `STARTING_CASH` / `BASE_CURRENCY` | `100000` / `INR` | New books |

Two gotchas worth memorising:

- `CORS_ORIGIN` is **singular**. A plural `CORS_ORIGINS` is ignored, and the
  browser then blocks every API call once you deploy.
- A *blank* `JWT_SECRET=` overrides the default with an empty string — it does
  **not** trigger the "default secret" warning, but tokens are still forgeable.

### Frontend (`frontend/.env.local`)

| Variable | Default | Notes |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | No `/api` suffix; inlined at build time |

### Docker only (repo-root `.env`)

All of the backend variables above, plus `NEXT_PUBLIC_API_URL`, plus optional
`WEB_CONCURRENCY` (uvicorn workers, default `1`; more workers = more total
requests against the same Gemini quota) and `BACKEND_HOST_PORT` /
`FRONTEND_HOST_PORT` (host ports for Compose, default `8000` / `3000`).

---

## 10. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Backend exits with `MongoDB unreachable after 5 attempts` | Mongo is not running, wrong URI/password, or your IP is not allowed in Atlas. Test with MongoDB Compass or `mongosh`. |
| `/api/health` returns `{"detail":"Not Found"}` but your terminal shows no such request | Another service owns port 8000 on IPv6 `::1` (often a Docker container from another project). Check `Get-NetTCPConnection -LocalPort 8000 -State Listen` + `docker ps --filter publish=8000`, then stop that container or run the backend on 8010 and use `127.0.0.1`. |
| `localhost:PORT` fails while `127.0.0.1:PORT` works | `localhost` resolved to IPv6 `::1`; use `127.0.0.1` in both the browser and `NEXT_PUBLIC_API_URL`. |
| `JWT_SECRET is still the built-in default` warning | Set `JWT_SECRET` in `backend/.env` and restart. |
| Browser console: CORS / network errors | `CORS_ORIGIN` must exactly match the browser origin (`http://localhost:3000`), singular name. |
| Frontend calls the wrong API URL after changing env | `NEXT_PUBLIC_*` is baked in at build time — restart/rebuild the dev or production build. |
| Login works but every page 401s | Token expired (`ACCESS_TOKEN_TTL_MINUTES`) or the backend's `JWT_SECRET` changed — sign in again. |
| Analysis finishes with `valid: false` / fallbacks | Gemini quota or rate limits. Check `GET /api/reports/quota`; wait for the daily reset or raise the limits. |
| Recall shows `index_unavailable` | You are on a local `mongod`, or the Atlas index is the wrong type/name/dimensions. See [section 4](#4-database-setup). |
| `uv sync` cannot find Python 3.12 | `uv python install 3.12` then retry. |
| Port already in use | `--port 8001` for uvicorn and set `NEXT_PUBLIC_API_URL=http://localhost:8001` in `frontend/.env.local` + `CORS_ORIGIN=http://localhost:3000`. |
| Scanner is slow or returns fallback names | Yahoo's screener is rate-limited/blocked; the response's `universe_source` tells you whether it used `discovery` or `fallback`. Retry later. |
| `docker compose` refuses to build the frontend | Set `NEXT_PUBLIC_API_URL` in the repo-root `.env`. |

---

## Project layout

```
backend/            FastAPI app, agents, LangGraph workflow, services
  app/core/config.py    every setting (source of truth for env vars)
  README.md             layout, conventions, Atlas index JSON
frontend/           Next.js app
  src/lib/api.ts        API client; reads NEXT_PUBLIC_API_URL
  README.md             routes, scripts, conventions
docs/               architecture, agents/memory, market data, API, frontend,
                    setup, deployment
docker-compose.yml  Compose definition — reads repo-root .env
SETUP.md            this file
```

> Educational analysis on a paper book. Not financial advice.
