# AI Real Estate Assistant

Production-ready FastAPI backend + Next.js frontend providing RAG-enabled real-estate workflows, agents, and automation.

---

## 🚀 Quick overview
- Backend: FastAPI (Python 3.11+) with modular routers under `api/`
- Frontend: Next.js (React) in `frontend/`
- Agents & Workflows: `agents/`, `workflows/` (DevPipeline, hybrid agents)
- Vector store: ChromaDB (adapters under `vector_store/`)
- Notifications: `notifications/` (scheduler + email)

This repository is designed for production deployments and developer-centric extensibility (model providers, RAG pipelines, scheduled notifications).

---

## 🔧 Quickstart — development (recommended)
Prereqs: Python 3.11+, Node 18+, Git, (optional) Docker

1) Clone

```bash
git clone <repo-url>
cd ai-assistant
```

2) Python (venv) — Windows example

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -e .[dev]
```

3) Run backend (dev)

```bash
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
# Open http://localhost:8000/docs
```

4) Run frontend

```bash
cd frontend
npm install
npm run dev
# Open http://localhost:3000
```

5) Docker (all-in-one)

```bash
docker compose up --build
```

---

## ⚙️ Environment (important)
Minimum envs for basic operation:
- `API_ACCESS_KEY` / header `X-API-Key` — required for protected API endpoints (see `api/auth.py` and tests)
- Model providers (optional): `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `GROK_API_KEY`, `DEEPSEEK_API_KEY`
- Email (optional): `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `SMTP_SERVER`, `SMTP_PORT`, `FROM_EMAIL`
- Monitoring / cache: `UPTIME_MONITOR_ENABLED`, `UPTIME_MONITOR_HEALTH_URL`, `CACHE_REDIS_URL`

See `config/settings.py` for full configuration and defaults.

> Tip: Use a secrets manager (HashiCorp / AWS Secrets Manager / GCP Secret Manager) in production — avoid plain env vars for long-lived credentials. 🔐

---

## 📦 Common commands
- Run tests: `pytest -q`
- Lint: `ruff .`
- Type-check: `mypy .`
- Start backend: `uvicorn api.main:app --reload`
- Build frontend: `cd frontend && npm run build`

---

## 🧪 Tests & CI
- Unit + integration tests live in `tests/` (extensive coverage for API, RAG, and workflows).
- Recommended CI pipeline (suggested):
  1. ruff (lint)
  2. mypy (type checks)
  3. pytest (unit + integration)
  4. pip-audit (dependency vulnerabilities)
  5. detect-secrets (prevent secret leaks)

---

## 🔬 Notable endpoints (examples)
- Health: `GET /health`
- Metrics: `GET /metrics`
- Verify API key: `GET /api/v1/verify-auth` (requires `X-API-Key`)
- RAG upload: `POST /api/v1/rag/upload` (see `api/routers/rag.py`)

Example:

```bash
curl -H "X-API-Key: dev-secret-key" http://localhost:8000/api/v1/verify-auth
```

---

## 🛡 Security & hardening (recommended)
- Do not run background schedulers in production without validated credentials — background jobs should fail-fast on misconfiguration (`api/main.py`).
- Use SecretStr / Pydantic models (already used in providers) and ensure logging redacts secrets.
- Enforce HTTPS/TLS and place the app behind an API gateway (rate-limiting, WAF).
- CI gates: `detect-secrets`, `pip-audit`, `bandit` (SAST).

---

## 🏗 Architecture (short)
- `api/` — FastAPI app, routers, middleware, observability
- `agents/` — agent implementations (hybrid, research, recommendation)
- `workflows/` — pipelines (DevPipeline and others)
- `vector_store/` — adapters for embeddings and retrieval
- `notifications/` — scheduler, email service, uptime monitor
- `frontend/` — Next.js UI

See `docs/ARCHITECTURE.md` for detailed diagrams and component flows.

---

## ✅ Developer workflows
- Adding a model provider: follow `models/providers/*` and add provider config + tests
- Adding a router: add under `api/routers/`, include in `api/main.py`, and add OpenAPI docs
- Adding RAG data: use `/api/v1/rag/upload` and the adapter in `vector_store/`

---

## 🐛 Troubleshooting
- Scheduler/email fails on startup: verify `EMAIL_*` envs and check logs (JSON logging via `utils/json_logging.py`).
- Vector store errors: check `CACHE_REDIS_URL` and Chromadb adapter logs.
- To reproduce CI locally: run `ruff . && mypy . && pytest -q`.

---

## ♻️ Contributing
- See `docs/CONTRIBUTING.md` and `DEVELOPER_NOTES.md` for PR checklist, testing, and release notes.
- Run `pre-commit` locally before submitting PRs.

---

## 📜 License & authors
- MIT — see `LICENSE`
- Project metadata in `pyproject.toml`

---

## Next steps (recommended)
- Add CI workflow that enforces lint, types, tests, dependency audit, and secret scanning ✅
- Add startup guard so scheduler/email **do not** run in production without validated credentials ✅
- Expand README with architecture diagram and screenshots (frontend)

---

If you'd like, I can: (A) commit this README and open a PR, (B) implement the scheduler guard + tests in a follow-up PR, or (C) generate a short user-facing README variant.
