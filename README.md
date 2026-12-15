<p align="center">
  <img src="assets/logo/logo.png" alt="Intellex logo" width="120"/>
</p>

<h1 align="center">Intellex</h1>

<p align="center"><b>A news intelligence platform: it turns scattered articles into clustered, searchable events.</b></p>

<p align="center">
  <a href="https://github.com/crystalknife/Intellex/actions"><img alt="Backend CI" src="https://github.com/crystalknife/Intellex/actions/workflows/backend-ci.yml/badge.svg"></a>
  <img alt="Python 3.13" src="https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

Most news apps show articles in the order they were published. Intellex answers a different question: **what is actually happening?** It collects articles from many RSS sources, cleans and de-duplicates them, extracts the people, organizations and keywords in each one, and groups related articles into events you can browse and search.

## What it does

| Area | What is implemented (v0.1) |
|---|---|
| **Ingestion** | Multi-source RSS collection on a background schedule or on demand, with sources managed through the API |
| **Processing pipeline** | Normalization, duplicate detection (RapidFuzz), entity and keyword extraction (spaCy), keyword-overlap event clustering |
| **API** | FastAPI REST API for events, documents, search, sources, feeds, collections, analytics and organizations, with OpenAPI docs |
| **Auth and tenancy** | JWT authentication with bcrypt password hashing; each organization's documents and events are kept separate (covered by isolation tests) |
| **Live updates** | Server-Sent Events push ingestion progress to the dashboard, so it refreshes when new data lands instead of polling |
| **AI workspace** | Optional LLM features through OpenRouter, with an ordered list of fallback models when one is rate-limited or unavailable |
| **Storage** | SQLite for zero-config local development, PostgreSQL in Docker (SQLAlchemy) |
| **Quality** | pytest suite (auth, organization isolation, AI fallback) and a GitHub Actions pipeline that tests the backend and builds its Docker image |
| **Dashboard** | Next.js web dashboard for events, documents, sources, analytics and settings |

## Architecture

```text
RSS sources
    │  scheduled or manual collection
    ▼
Ingestion pipeline ── normalize ─► de-duplicate ─► entities + keywords (spaCy) ─► cluster into events
    │
    ▼
PostgreSQL / SQLite  (SQLAlchemy, per-organization data)
    │
    ▼
FastAPI  ── REST API (JWT) ── SSE live channel ── AI workspace (OpenRouter, model failover)
    │
    ▼
Next.js dashboard
```

More detail: [Architecture](docs/ARCHITECTURE.md) · [API reference](docs/API.md) · [AI model fallback](intellex-backend/docs/AI_FALLBACK.md)

## Quickstart

### Option 1: everything in Docker (PostgreSQL, backend, dashboard)

```bash
git clone https://github.com/crystalknife/Intellex.git
cd Intellex/intellex-backend
# create .env with at least JWT_SECRET (generate one with:
#   python -c "import secrets; print(secrets.token_urlsafe(48))")
docker compose up --build
```

Dashboard: http://localhost:3000 · API: http://localhost:8000 · API docs: http://localhost:8000/docs

### Option 2: run the backend locally (SQLite, no database setup)

```bash
cd Intellex/intellex-backend
python -m venv venv
venv\Scripts\activate            # macOS/Linux: source venv/bin/activate
pip install -r backend/requirements.txt
copy backend\.env.example backend\.env   # macOS/Linux: cp backend/.env.example backend/.env
uvicorn backend.app.api.app:app --reload --app-dir .
```

Then start the dashboard:

```bash
cd Intellex/intellex-frontend/frontend
npm install
npm run dev
```

The AI workspace is optional: set `OPENROUTER_API_KEY` (and optionally `OPENROUTER_MODELS`, an ordered fallback list) in `.env`. Everything else works without it.

### Run the tests

```bash
cd Intellex/intellex-backend
pip install -r backend/requirements-dev.txt
pytest backend/tests -v
```

## Repository layout

```text
intellex-backend/     FastAPI app, ingestion pipeline, database layer, tests, Dockerfile, docker-compose.yml
intellex-frontend/    Next.js dashboard
docs/                 Architecture, API, development guide, design system, vision
assets/               Logo and banners
```

## Roadmap

Next up: semantic and vector search, timeline views of how a story develops, a knowledge graph of entities, and cloud deployment. See [ROADMAP.md](ROADMAP.md).

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues as described in [SECURITY.md](SECURITY.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).

Built by [Balasubrahmanya A G](https://github.com/crystalknife).
