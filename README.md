# Switchboard: Enterprise Voice AI Platform

Stack: Azure · FastAPI · React · Supabase · Kubernetes · Docker

A voice agent platform for phone-based sales and claims workflows. A GPT-4o router classifies the caller's intent mid-conversation and hands the call to a specialized sales or claims agent. Every turn it handles is saved as a transcript, and call outcomes are counted into stats. The Twilio endpoint accepts a call and records it, but speech-to-text and text-to-speech aren't wired in yet, so the part you can talk to today is a browser simulator that follows keyword rules.

**Live demo:**
- Dashboard: https://ca-enterprise-frontend.icymeadow-6921df90.eastus.azurecontainerapps.io
- API (Swagger): https://ca-enterprise-backend.icymeadow-6921df90.eastus.azurecontainerapps.io/docs

---

## Architecture

```
 caller ──► Twilio Media Streams ──► FastAPI /ws/twilio (WebSocket)
                                          │
                                          ▼
                                    AgentRouter (GPT-4o)
                                    router → sales | claims
                                          │
                          ┌───────────────┼──────────────────┐
                          ▼               ▼                  ▼
                     PostgreSQL      trigger engine     analytics jobs
                  (calls, transcripts)  (close call,    (failed-call reason
                                        escalate)        extraction, stats)
                                          │
                                          ▼
                              React dashboard (Supabase auth)
```

| Component | Technology | Role |
|-----------|-----------|------|
| Voice ingress | Twilio Media Streams over WebSocket | Receives the call's start, media and stop events (audio isn't transcribed yet) |
| Agent engine | OpenAI GPT-4o with JSON-contract prompts | Intent routing, sales and claims conversations, outcome triggers |
| API | FastAPI (Python 3.12) | WebSocket handling, authenticated REST endpoints |
| Persistence | PostgreSQL + SQLAlchemy | Call records, transcripts, outcomes |
| Auth | Supabase (JWT, asymmetric JWKS) | Email/password sessions; backend verifies tokens against the project's JWKS signing keys (cached hourly), with an HS256 legacy fallback |
| Dashboard | React 19 + Vite | Call simulator in the browser (keyword rules, Web Speech API) |
| Infrastructure | Terraform, AKS / Azure Container Apps | Reproducible cloud environments |
| CI/CD | GitHub Actions, Azure Pipelines config | Tests gate every PR; the Azure pipeline's deploy stage targets ACR + AKS |

### Agent design

The conversation engine is a state machine with three modes. Every LLM response is forced into a JSON contract (`response_format: json_object`) carrying the spoken message plus machine-readable `route` and `trigger` fields:

- `router`: first contact; classifies the caller and swaps in the specialist system prompt
- `sales`: product Q&A and closing; a `payment` trigger marks the call `sale_closed`
- `claims`: warranty handling; fire/injury/legal language forces an `escalate_legal_risk` trigger and immediate human handoff

Failed calls can get a second pass: `analyze_failed_calls` re-reads the transcript and asks GPT-4o for the reason the call was lost. Nothing schedules it yet, and the reason is only printed to the log.

---

## Quickstart

### Option A: Docker (recommended)

```bash
git clone https://github.com/rajanshxrma/switchboard-ai.git
cd switchboard-ai
docker compose up --build
```

- Dashboard: http://localhost:8080
- API docs: http://localhost:8000/docs

Postgres is included; no local database setup needed.

### Option B: run services directly

```bash
# backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in keys
uvicorn main:app --reload

# frontend (separate terminal)
cd frontend
npm install
cp .env.example .env.local  # fill in Supabase keys
npm run dev
```

### Configuration

| Variable | Where | Purpose |
|----------|-------|---------|
| `DATABASE_URL` | backend | PostgreSQL connection string |
| `OPENAI_API_KEY` | backend | GPT-4o agent engine |
| `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` | backend | Live call ingress (read by config, not used yet) |
| `DEEPGRAM_API_KEY` / `CARTESIA_API_KEY` | backend | Speech-to-text / text-to-speech (read by config, not used yet) |
| `SUPABASE_URL` | backend | Fetches the project's JWKS signing keys to verify session tokens (asymmetric ES256/RS256) |
| `SUPABASE_JWT_SECRET` | backend | Optional legacy HS256 fallback for older Supabase projects |
| `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` | frontend | Supabase client for login |

Without Supabase keys the dashboard runs in open demo mode (no login); without Twilio/OpenAI keys the simulator still works fully in the browser via the Web Speech API.

---

## Authentication

Supabase issues a JWT on sign-in; the React app attaches it as a bearer token and FastAPI verifies the signature before serving protected data. New Supabase projects sign tokens with asymmetric keys (ES256), so the backend pulls the project's public signing keys from its JWKS endpoint (`/auth/v1/.well-known/jwks.json`) and caches them for an hour: no auth-service round trip per request. Projects still on the legacy shared secret are supported through an HS256 fallback.

```
POST supabase /auth  ──► session JWT ──► Authorization: Bearer <token>
                                              │
                              FastAPI dependency verifies signature + expiry
                                              │
                              401 unauthenticated ── 200 authenticated
```

Protected endpoints: `GET /api/stats` (dashboard aggregates), `GET /api/me` (identity smoke test). `GET /health` stays public for container probes.

---

## Testing & CI

```bash
cd backend && pytest tests/ -v
cd frontend && npm run lint && npm run build
```

GitHub Actions runs both suites on every PR and every push to `main` (`.github/workflows/ci.yml`), and branch protection on `main` requires both jobs to pass. `.azure-pipelines/ci-cd.yml` defines the same two jobs for Azure DevOps, plus a deploy stage that only runs on pushes to `main`, never on PR validation runs.

Deployment: images build into Azure Container Registry, then roll out to AKS via the checked-in manifest, or to Azure Container Apps through `deploy_aca.sh`. Terraform for the AKS cluster lives in `infrastructure/terraform/`. The capacity trade-offs behind the ACA migration are documented in [ENGINEERING_LOG.md](ENGINEERING_LOG.md).

---

## Project structure

```
backend/
  main.py                 # FastAPI app: websocket + REST endpoints
  config.py               # env-driven settings
  database.py             # SQLAlchemy models: CallRecord, Transcript
  services/
    twilio_ws.py          # Twilio Media Streams connection handler
    llm_router.py         # agent state machine + trigger engine
    prompts.py            # system prompts (JSON output contracts)
    analytics.py          # dashboard stats + failed-call analysis
    auth.py               # Supabase JWT verification dependency
  tests/                  # pytest suite (runs on every PR)
frontend/
  src/App.jsx             # dashboard + voice simulator
  src/Login.jsx           # Supabase email/password auth
  src/lib/supabase.js     # client bootstrap
infrastructure/
  terraform/              # AKS cluster definition
  k8s/                    # deployment manifest
.azure-pipelines/ci-cd.yml
docs/agile/               # sprint planning, retros, board imports
```

---

## Roadmap

- Wire Deepgram STT and Cartesia TTS into the Twilio audio path (currently the browser simulator uses the Web Speech API)
- Persist failed-call analysis to an `analytics_insights` table and chart it on the dashboard
- Role-based access (admin vs. analyst) on top of Supabase claims
- Load testing the WebSocket path before advertising concurrency numbers

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs must pass the pipeline before merge.
