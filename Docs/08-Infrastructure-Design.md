# Infrastructure Design — 100% Free-Tier Stack

## 1. Guiding Rule
Every piece of infrastructure must run on a **free tier with no time-limited trial**
(i.e., "free forever" tiers, not 30-day trials), and each has a documented, painless
upgrade path if usage outgrows it.

## 2. Component-by-Component Mapping
| Need | Free Service | Free Tier Limits (approx.) | Upgrade Path |
|---|---|---|---|
| Backend hosting (FastAPI) | **Render Free Web Service** or **Fly.io free allowance** | Render: sleeps after 15min idle, 750 free instance-hours/mo; Fly.io: small free VM allowance | Paid tier / always-on plan |
| Background worker | **Render Free Background Worker** or Fly.io free VM | Similar limits to web service | Paid worker dyno |
| Frontend hosting | **Vercel Free (Hobby)** | Generous bandwidth/build minutes for personal projects | Vercel Pro |
| Database (Postgres + pgvector) | **Supabase Free Tier** (or Neon Free Tier) | ~500MB–1GB storage, 2 free projects (Supabase); Neon: 0.5GB storage, autosuspend | Supabase Pro / Neon paid compute |
| Cache / queue broker | **Upstash Redis Free Tier** | 10,000 commands/day (approx.), 256MB | Upstash pay-as-you-go |
| Object storage | **Supabase Storage Free Tier** | 1GB storage bundled with free project | Supabase Pro / Cloudflare R2 (10GB free) |
| Auth | **Supabase Auth Free Tier** | 50,000 MAUs free | Supabase Pro |
| Movie/TV metadata | **TMDB API** | Free for non-commercial use w/ attribution | N/A (stays free) |
| Book metadata | **Open Library API** | Free, no key, documented rate-limit etiquette | N/A |
| Music metadata | **Spotify Web API** (free developer app) + **MusicBrainz** (free) | Spotify: free tier rate limits; MusicBrainz: 1 req/sec etiquette | N/A |
| LLM (chat/reasoning) | **Google Gemini API free tier** (primary) / **Groq free tier** (Llama models, fallback) | Daily/RPM request caps | Paid LLM tier or self-hosted Ollama |
| Embeddings | **Gemini embedding free tier**, fallback: self-hosted `sentence-transformers` on the free worker VM | Same as above | Paid embedding API |
| CI/CD | **GitHub Actions Free Tier** | 2,000 free minutes/mo (private repos), unlimited public | GitHub Team |
| Error tracking | **Sentry Free (Developer) Tier** | 5k errors/mo | Sentry Team |
| Metrics/dashboards | **Grafana Cloud Free Tier** | 10k series, 14-day retention | Grafana paid |
| Uptime/logs | **Better Stack Free Tier** or Render/Fly.io built-in logs | Limited retention | Paid observability |
| Domain (optional) | Free subdomain from Vercel/Render, or a low-cost domain if desired | — | — |

## 3. Environments
- **Local dev**: Docker Compose spins up Postgres+pgvector, Redis (via
  `redis:alpine` locally, mirroring Upstash), FastAPI, Next.js — fully free, no
  cloud dependency required for development.
- **Staging**: second free Supabase project + second free Render service, using
  free-tier limits (kept small — staging data only).
- **Production**: as mapped in §2.

## 4. Docker Compose (local dev) — outline
```yaml
services:
  api:
    build: ./backend
    env_file: .env
    depends_on: [postgres, redis]
  worker:
    build: ./backend
    command: dramatiq app.workers.tasks
    depends_on: [postgres, redis]
  postgres:
    image: pgvector/pgvector:pg15
    environment: [POSTGRES_PASSWORD=devpass]
  redis:
    image: redis:7-alpine
  web:
    build: ./frontend
    ports: ["3000:3000"]
```

## 5. Cold-Start Mitigation (Free-Tier Trade-off)
Render/Fly.io free web services sleep after inactivity, causing a multi-second
cold start on the next request. Mitigations (all free):
- A free external uptime pinger (e.g., a GitHub Actions scheduled workflow hitting
  `/healthz` every 10 minutes) keeps the service warm during expected usage hours.
- Frontend shows a lightweight "waking up the librarian…" loading state on cold
  start rather than a blank screen.

## 6. Scaling Triggers (When to Leave Free Tier)
| Signal | Action |
|---|---|
| Supabase storage > 80% of free quota | Upgrade Supabase plan or prune old embeddings/raw payloads |
| Upstash command count consistently near daily cap | Upgrade Upstash or introduce more aggressive caching |
| LLM free-tier rate limits routinely hit | Add paid LLM quota or additional free-tier provider in the router rotation |
| Render free instance-hours exhausted | Move to paid always-on instance |

## 7. CI/CD Pipeline (Free)
GitHub Actions workflow (per PR): lint → type-check → unit tests → integration
tests (against ephemeral Postgres service container) → build Docker image →
(on merge to `main`) deploy to Render/Vercel via their free GitHub-integrated
auto-deploy (no separate deployment tooling cost). Full detail in the
Deployment/CI-CD Specification doc.

## 8. Cost Summary
At MVP/small-user-base scale, **total recurring infrastructure cost: $0/month**,
excluding an optional custom domain. All quotas and upgrade triggers above are
monitored via the free Observability stack (§2, Observability doc).
