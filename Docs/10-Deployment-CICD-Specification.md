# Deployment / CI-CD Specification

## 1. Source Control & Branching
- GitHub (free, private repo) — `main` (production), `develop` (staging), feature
  branches → PR into `develop`, then `develop` → `main` via PR after staging
  validation.

## 2. CI Pipeline (GitHub Actions — free tier)
Triggered on every PR:
```yaml
jobs:
  lint-and-typecheck:
    steps: [ruff check, mypy, eslint, tsc --noEmit]
  backend-tests:
    services: { postgres: pgvector/pgvector:pg15, redis: redis:7-alpine }
    steps: [pytest --cov, pip-audit]
  frontend-tests:
    steps: [npm test, npm audit]
  build:
    steps: [docker build backend, docker build frontend, playwright e2e (staging preview)]
```

## 3. CD Pipeline
- **Frontend**: Vercel's native GitHub integration auto-deploys every push to
  `develop` (preview URL) and `main` (production) — zero extra config, free.
- **Backend**: Render/Fly.io GitHub-integrated auto-deploy on push to `main`
  (production service) and `develop` (staging service) — both free-tier services,
  no custom deployment scripting required beyond a `render.yaml`/`fly.toml`.
- **Database migrations**: Alembic migrations run as a **pre-deploy release step**
  (Render "Deploy Hooks" / Fly.io `release_command`), so schema changes apply
  before new app code starts serving traffic.

## 4. Environment Promotion
```
feature branch → PR → CI checks → merge to develop
   → auto-deploy to staging (free Render/Vercel preview envs)
   → manual smoke test / Playwright E2E against staging
   → PR develop → main → CI checks → merge
   → auto-deploy to production
```

## 5. Rollback Strategy
- Render/Fly.io/Vercel all retain previous deploy artifacts; rollback is a
  one-click "redeploy previous version" action (free, no extra tooling).
- Database migrations written to be **backward-compatible for one release** (old
  code can run against new schema) to make rollback safe.

## 6. Secrets in CI/CD
- GitHub Actions Encrypted Secrets (free) store CI-only test keys (fixtures/mocked
  provider calls, so no real provider keys needed in CI at all — see Testing
  Strategy §3).
- Production secrets live only in Render/Fly.io/Vercel's encrypted env var stores,
  never in the repo or CI logs.

## 7. Release Versioning
- Semantic versioning tags (`vX.Y.Z`) created on merge to `main` via a free GitHub
  Action (`release-please` or similar, free/open-source).
- Changelog auto-generated from conventional commits.

## 8. Feature Flags (Free Approach)
No paid flag service needed — a simple `feature_flags` table in Postgres (already
free) read at request time, with an in-memory cache (short TTL) to avoid extra
DB round-trips. Sufficient at this scale; documented as an explicit trade-off vs.
a dedicated flag service.
