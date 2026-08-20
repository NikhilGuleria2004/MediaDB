# Implementation.md — MediaDB (Personal Media Graph Platform)

**Purpose of this document:** This is the single build plan for a coding agent to
implement the platform described in `/Docs/00-README-Index.md` through
`/Docs/22-Frontend-Testing-Strategy.md`. It translates those 22 specification
documents into an ordered, phase-by-phase execution plan with concrete file
structures, schemas, interfaces, and acceptance criteria.

**Golden rule: the `/Docs/*.md` files are the source of truth.** Every phase
below cites the doc section(s) it implements. If anything in this file and the
`/Docs/*.md` files ever conflict, the `/Docs/*.md` files win — stop and
reconcile before continuing, don't silently pick one. Two known doc
inconsistencies are already resolved below (see §0.4) so the agent does not
have to guess.

**Hard constraint carried through every phase: $0 recurring infrastructure
cost.** Every technology choice in this document uses a genuinely free-forever
tier (never a time-limited trial). Do not substitute a paid service, a trial
tier, or a service that requires a credit card for anything beyond identity
verification, without explicit human sign-off. See §1 for the locked stack.

---

## 0. How to Use This Document

### 0.1 Execution model
Build in the phase order given (§3 onward). Each phase:
- Lists **doc references** — read those sections before starting the phase.
- Lists **deliverables** — the concrete artifacts (files, endpoints, tables,
  screens) that must exist when the phase is done.
- Lists **steps** — an ordered checklist.
- Lists **acceptance criteria** — how to know the phase is actually done
  (tests, not vibes).
- Does not move to the next phase until acceptance criteria pass.

Phases are ordered so that every phase only depends on previously-completed
phases (no forward dependencies). Within backend phases, always: schema →
repository → service → API route → tests. Within frontend phases, always:
types/client → hooks → primitives → composite/feature components → pages →
tests.

### 0.2 Repository layout (create this first, Phase 0)
```
mediadb/
├── Docs/                        # the 22 source-of-truth docs (already provided)
├── Implementation.md            # this file
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── db/
│   │   │   ├── session.py
│   │   │   └── base.py
│   │   ├── models/               # SQLAlchemy ORM models
│   │   ├── schemas/               # Pydantic schemas (API + LLM structured output)
│   │   ├── repositories/          # Repository pattern (LLD §4)
│   │   ├── services/
│   │   │   ├── media/
│   │   │   ├── search/
│   │   │   ├── ai/
│   │   │   └── import_export/
│   │   ├── providers/              # MetadataProvider + LLMProvider impls (LLD §1, §9)
│   │   ├── routers/                # FastAPI routers, one per API Spec section
│   │   ├── workers/                # Dramatiq actors (LLD §10)
│   │   ├── core/                   # auth, security, logging, rate limiting
│   │   └── tools/                  # LLM tool-calling layer (LLD §7)
│   ├── alembic/
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── fixtures/
│   ├── pyproject.toml
│   ├── Dockerfile
│   └── render.yaml (or fly.toml)
├── frontend/
│   ├── app/                       # Next.js App Router (Frontend Architecture §2)
│   ├── components/
│   ├── lib/
│   │   ├── api-client/             # generated from OpenAPI
│   │   ├── hooks/
│   │   ├── stores/
│   │   └── utils/
│   ├── tests/
│   ├── package.json
│   └── vercel.json
├── .github/workflows/             # CI/CD (Deployment/CI-CD Spec)
├── docker-compose.yml             # local dev (Infra Design §4)
└── .env.example
```

### 0.3 Definition of Done (applies to every phase)
A phase is not done until:
1. All acceptance criteria in that phase pass.
2. `ruff check` / `mypy` (backend) or `eslint` / `tsc --noEmit` (frontend) pass
   with zero errors on new code.
3. New/changed behavior has unit and (where applicable) integration test
   coverage per **09-Testing-Strategy.md** / **22-Frontend-Testing-Strategy.md**.
4. No secret, API key, or credential is committed (`.env` git-ignored,
   `.env.example` updated instead — Security Design §5).
5. Nothing in the phase required a paid tier, trial tier, or credit-card-gated
   quota increase.

### 0.4 Two doc inconsistencies — resolved for this build
These were found during doc analysis and are locked in here so the agent
doesn't have to re-derive them:
1. **Embedding dimensionality:** Database Design §3 declares
   `embedding vector(768)`. HLD §3 mentions "under 1536-dim" only as a loose
   storage-budget illustration. **Build with `vector(768)`**, matching the
   free embedding model actually specified in LLD §8
   (`text-embedding-004` / `sentence-transformers` fallback, both 768-dim-class
   models). If a different embedding model is substituted later, the column
   dimension and the `ivfflat` index must be migrated together.
2. **"Product Vision §N" citations:** Several docs (05, 12, 14) cite a
   "Product Vision" document that is not part of this doc set — only
   `01-Product-Specification-PRD.md` (10 sections) exists. **Treat every
   "Product Vision §N" citation as referring to the intent of
   `01-Product-Specification-PRD.md`** (vision statement, goals, user stories,
   core concepts) rather than a literal section lookup. Do not block
   implementation waiting for a document that doesn't exist in this repo.

---

## 1. Locked Technology Stack (100% Free Tier — Infrastructure Design §2)

| Layer | Choice | Why / Free-tier note |
|---|---|---|
| Backend framework | **FastAPI** (Python 3.11+) | Free, OpenAPI auto-generated |
| Frontend framework | **Next.js 14+ (App Router, TypeScript)** | Free, deploys natively to Vercel |
| Backend hosting | **Render Free Web Service** (primary) — Fly.io free allowance as alternative | No time limit; sleeps after 15 min idle (mitigated §8 below) |
| Background worker | **Render Free Background Worker** (or Fly.io free VM) | Same account, same repo |
| Frontend hosting | **Vercel Free (Hobby)** | Native GitHub integration |
| Database | **Supabase Free Tier** (Postgres 15+, pgvector, pg_trgm, uuid-ossp) — Neon Free Tier as alternative | ~500MB–1GB storage; includes Auth + Storage + RLS |
| Auth | **Supabase Auth Free Tier** | 50,000 MAUs free, OAuth2/OIDC + JWT |
| Object storage | **Supabase Storage Free Tier** | 1GB bundled |
| Cache / queue broker | **Upstash Redis Free Tier** | 10,000 commands/day, 256MB |
| Background jobs | **Dramatiq** + Upstash Redis broker | Free, open-source |
| Movie/TV metadata | **TMDB API** | Free, non-commercial, attribution required |
| Book metadata | **Open Library API** (primary), **Google Books API** (fallback) | Free, no key for Open Library |
| Music metadata | **Spotify Web API** (free dev app), **MusicBrainz** (fallback) | MusicBrainz: 1 req/sec etiquette — must rate-limit |
| LLM (chat/reasoning) | **Google Gemini API free tier** (primary), **Groq free tier** (Llama, fallback), optional **local Ollama** | Provider-agnostic abstraction (ADR-006) |
| Embeddings | **Gemini `text-embedding-004` free tier**, fallback **`sentence-transformers`** self-hosted on the worker | 768-dim (§0.4) |
| Migrations | **Alembic** | Free |
| CI/CD | **GitHub Actions Free Tier** | 2,000 min/mo private, unlimited public |
| Error tracking | **Sentry Free (Developer) Tier** | 5,000 events/mo |
| Metrics | **Grafana Cloud Free Tier** | 10k series, 14-day retention |
| Logs | Render/Fly.io built-in + **Better Stack Free Tier** | Limited retention |
| Rate limiting | **slowapi** + Upstash Redis | Free |
| Frontend data layer | **TanStack Query**, **Zustand** (global client state), **openapi-typescript** + **openapi-fetch** | All free/OSS |
| Styling / components | **Tailwind CSS**, **shadcn/ui**, **lucide-react** | Free/OSS |
| Charts | **Recharts** | Free/OSS |
| Testing (backend) | **pytest**, **pytest-asyncio**, **httpx.AsyncClient**, **respx/vcrpy**, **factory_boy/polyfactory**, **Playwright**, **Locust** | Free/OSS |
| Testing (frontend) | **Vitest**, **React Testing Library**, **MSW**, **Storybook**, **Playwright**, **@axe-core** | Free/OSS |
| Feature flags | Postgres `feature_flags` table (no paid service) | Free |

**No component in this table has a paid-only path required to reach a working
production deployment.** Any time a phase below tempts a paid shortcut (e.g. a
managed vector DB, a paid LLM key, a paid uptime monitor), stop and use the
free-tier equivalent above instead, or the self-hosted fallback named in
Infrastructure Design §2/§6.

---

## 2. Accounts & Secrets Checklist (do this before Phase 0 code)

Create these free accounts and collect keys into a local `.env` (never
committed — `.env.example` documents the variable names only):

- [x] GitHub account + new private repo `mediadb`
- [x] Supabase account → new project (collect: `SUPABASE_URL`,
      `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, DB connection string)
- [x] Render account (or Fly.io) — connect GitHub, no service created yet
- [x] Vercel account — connect GitHub, no project imported yet
- [x] Upstash account → new Redis database (collect REST URL + token)
- [x] TMDB account → API key (v3 auth)
- [x] Spotify Developer account → app → client ID/secret (client-credentials,
      read-only scope per Security Design §5)
- [x] Google AI Studio → Gemini API free-tier key
- [x] Groq account → free-tier API key
- [x] Google Cloud (Google Books API) → free API key (optional but planned as
      book fallback provider)
- [x] Sentry account → new project (backend) + new project (frontend)
- [x] Grafana Cloud free account
- [x] Better Stack free account (optional; Render/Fly.io logs are sufficient
      to start)

`.env.example` (backend) must list every variable name with no values:
```
DATABASE_URL=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_JWT_JWKS_URL=
UPSTASH_REDIS_URL=
UPSTASH_REDIS_TOKEN=
TMDB_API_KEY=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
GOOGLE_BOOKS_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
SENTRY_DSN_BACKEND=
JWT_SIGNING_AUDIENCE=
ENV=local|staging|production
```
`.env.example` (frontend) — only public-safe values (Frontend Architecture §9):
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_API_BASE_URL=
NEXT_PUBLIC_SENTRY_DSN=
```

---

## 3. Phase 0 — Repository & Local Dev Scaffolding

**Doc refs:** Infrastructure Design §3–4, Deployment/CI-CD Spec §1, Frontend
Architecture §1–2.

**Deliverables**
- Monorepo skeleton exactly matching §0.2.
- `docker-compose.yml` bringing up Postgres+pgvector, Redis, FastAPI, Next.js
  locally with zero cloud dependency.
- `backend/pyproject.toml` with FastAPI, SQLAlchemy(async), asyncpg, Alembic,
  pydantic v2, dramatiq, structlog, sentry-sdk, slowapi, pytest stack.
- `frontend/package.json` with Next.js 14+, TypeScript, Tailwind, TanStack
  Query, Zustand, shadcn/ui, lucide-react, Recharts, Vitest, Playwright, MSW.
- GitHub repo with `main` and `develop` branches, branch protection on `main`
  requiring PR + CI green (Deployment Spec §1).

**Steps**
1. `git init`, create `main`/`develop`, push empty scaffold.
2. Write `docker-compose.yml` per Infrastructure Design §4 exactly (postgres
   image `pgvector/pgvector:pg15`, redis `redis:7-alpine`).
3. Scaffold FastAPI app (`app/main.py`) with a `/healthz` route returning
   `{"status": "ok"}` — this is the endpoint the keep-warm pinger will hit
   later (§13).
4. Scaffold Next.js app with the route-group structure from Frontend
   Architecture §2 (empty pages are fine for now).
5. Add `.env.example` (backend + frontend) per §2 above.
6. Verify `docker compose up` boots Postgres, Redis, API, and web with no
   errors and `/healthz` returns 200.

**Acceptance criteria**
- `docker compose up` succeeds from a clean clone with only `.env` filled in.
- `GET /healthz` → `200 {"status":"ok"}`.
- Frontend home page renders with no console errors.
- No secrets present in git history.

---

## 4. Phase 1 — Database Schema & Row-Level Security

**Doc refs:** Database Design (all), ADR-001, ADR-002, ADR-005, ADR-007,
Security Design §3–4.

**Deliverables**
- Alembic migration chain creating every table listed in Database Design §2.
- Extensions enabled: `vector`, `pg_trgm`, `uuid-ossp`.
- Indexes exactly as specified: `idx_media_items_title_trgm`,
  `idx_media_items_fts`, `idx_user_media_user`,
  `idx_embeddings_ivfflat` (`lists = 100`), `idx_embeddings_user`,
  `idx_relationships_source`.
- `embeddings.embedding` column typed `vector(768)` (§0.4).
- RLS policies enabled on every per-user table (`user_media`, `user_ratings`,
  `user_reviews`, `user_notes`, `user_tags`, `collections`,
  `collection_items`, `consumption_events`, `watch_history`,
  `reading_progress`, `listening_history`, `embeddings` where `user_id` is
  not null, `ai_interactions`, `recommendations`, `taste_profiles`).
- Global/shared tables (`media_items`, `media_types`, `people`, `genres`,
  `themes`, `media_people`, `media_genres`, `media_relationships`,
  `external_sources`, `external_identifiers`, public-scope `embeddings` rows)
  remain readable by all authenticated users but not writable by clients
  directly (writes go through the service layer only).
- SQLAlchemy ORM models mirroring every table 1:1 in `backend/app/models/`.

**Steps**
1. Write the full DDL from Database Design §3 as the first Alembic migration
   (`0001_initial_schema.py`), extended to cover every table named in §2 (the
   doc gives a DDL excerpt for the core tables — write the remaining tables
   — `media_types`, `people`, `genres`, `themes`, `media_people`,
   `media_genres`, `user_ratings`, `user_reviews`, `user_notes`, `user_tags`,
   `collections`, `collection_items`, `consumption_events`, `watch_history`,
   `reading_progress`, `listening_history`, `external_sources`,
   `ai_interactions`, `recommendations`, `taste_profiles`, `feature_flags` —
   following the same conventions: `uuid` PK via `uuid_generate_v4()`,
   `created_at`/`updated_at timestamptz default now()`, FK `on delete cascade`
   for per-user data).
2. Second migration: enable RLS + policies per Database Design §4, applied to
   every per-user table listed above (not just the two shown in the doc
   excerpt — replicate the same `using (user_id = auth.uid())` pattern, and
   `using (user_id is null or user_id = auth.uid())` for the embeddings table).
3. Third migration: seed `media_types` lookup table with the full type list
   from SRS FR-1.1 (movie, tv_series, tv_season, tv_episode, documentary,
   anime, book, comic, manga, audiobook, artist, album, track, ep, playlist,
   podcast, podcast_episode).
4. Build SQLAlchemy models 1:1 with schema; keep `media_type`-specific
   attributes in JSONB per ADR-001 rather than per-type tables.
5. Write the tenant-isolation integration test class immediately (Security
   Design §6): two seeded users, assert cross-tenant reads are impossible at
   the DB level even with RLS bypassed at the app layer (simulate a missing
   `WHERE user_id=` clause and confirm Postgres still refuses).

**Acceptance criteria**
- `alembic upgrade head` runs clean against a fresh Supabase (or local
  Docker) Postgres.
- Every per-user table has RLS enabled (`SELECT relrowsecurity FROM
  pg_class` check in a test) — CI fails the build if a new per-user table is
  added without RLS (this becomes a permanent CI lint step, Security Design
  §6).
- Tenant isolation test suite passes.
- `ivfflat` index exists and a `pgvector` cosine query executes without error
  against a seeded 768-dim vector.

---

## 5. Phase 2 — Backend Core: Config, Auth, Repository Pattern

**Doc refs:** LLD §4, Security Design §2–3, API Spec §1.

**Deliverables**
- `app/config.py` — typed settings (pydantic-settings) loading every `.env`
  variable from §2.
- `app/core/auth.py` — JWT validation via Supabase JWKS endpoint (cached),
  producing an authenticated `user_id` dependency for every protected route.
- `app/core/rate_limit.py` — slowapi + Upstash Redis backend: 100 req/min/user
  default, 20 req/min/user on `/v1/ai/*` (API Spec §10).
- Repository interfaces (`Protocol`) exactly as LLD §4:
  `MediaRepository`, `EmbeddingRepository`, plus additional repositories
  needed for full coverage: `UserMediaRepository`, `CollectionRepository`,
  `RelationshipRepository`, `ExternalIdentifierRepository`,
  `AIInteractionRepository`, `TasteProfileRepository`.
- Postgres/pgvector concrete implementations of all repositories, every
  method taking an authenticated `user_id` and enforcing the
  `WHERE user_id = :user_id OR user_id IS NULL` pattern for shared/private
  data (Security Design §4).
- Global error handler producing RFC7807 responses (API Spec §1).

**Steps**
1. Implement settings + `.env` loading; fail fast if a required var is
   missing in non-local `ENV`.
2. Implement JWT auth dependency: validate signature via cached Supabase
   JWKS, extract `user_id`/`role`; reject expired/invalid tokens with 401.
3. Implement rate limiter middleware, keyed by `user_id`, backed by Upstash.
4. Implement every repository Protocol + Postgres implementation. Every
   repository method must take `user_id: UUID` explicitly (never trust a
   client-supplied scope) — this is the single most security-critical
   convention in the whole backend (Security Design §3–4).
5. Implement RFC7807 exception handlers registered on the FastAPI app.
6. Unit tests: JWT validation (valid/expired/malformed/wrong-audience),
   rate-limit boundary behavior, every repository method against the
   tenant-isolation fixture from Phase 1.

**Acceptance criteria**
- A request with no/invalid JWT to any protected route returns 401 with
  RFC7807 body.
- A request exceeding rate limit returns 429 with RFC7807 body and a
  `Retry-After` header.
- 100% of repository methods have an explicit `user_id` parameter — enforced
  by a CI static-analysis check (grep/AST check) per Security Design §6
  ("CI fails the build if any new endpoint lacks an explicit `user_id` scope
  in its repository query").

---

## 6. Phase 3 — Metadata Providers, Normalization, Entity Resolution

**Doc refs:** LLD §1–3, SRS FR-1, Infrastructure Design §2 (provider row),
Testing Strategy §3 (VCR fixtures).

**Deliverables**
- `app/providers/metadata/base.py` — `MetadataProvider` ABC exactly as LLD §1.
- Concrete providers: `TMDBProvider`, `OpenLibraryProvider`,
  `SpotifyProvider`, `MusicBrainzProvider`, `GoogleBooksProvider`.
- `app/services/media/normalization.py` — field-mapper tables per provider
  per media type (LLD §2), with the source-priority conflict-resolution
  table (TMDB wins runtime, Open Library wins first-publish-year, manual
  override always wins).
- `app/services/media/entity_resolution.py` — the 5-step pipeline from LLD §3
  exactly, including the LLM-assisted disambiguation step (structured output
  `{"match_id": str|null, "confidence": float, "new_entity": bool}`) and the
  `< 0.85` confidence → manual-confirmation queue.
- Rate limiting per provider (MusicBrainz: hard 1 req/sec via a token
  bucket — this is required by MusicBrainz's usage policy, not optional).
- VCR-style recorded fixtures (`respx`/`vcrpy`) for every provider so CI
  never makes live calls (Testing Strategy §3).

**Steps**
1. Implement the ABC and each provider's `search`/`get_item`/`get_related`,
   storing raw payloads into `external_sources`/`external_identifiers` for
   provenance (FR-1.3).
2. Implement the normalization field-mapper table from LLD §2 as data (not
   scattered if/else), so it's testable as a pure function per
   provider×media_type.
3. Implement entity resolution exactly per the 5 steps; step 4's LLM call
   uses the `LLMProvider.structured_output()` interface (built in Phase 7,
   stub/mock it here with a fake provider so this phase isn't blocked).
4. Record VCR fixtures by making the real free-tier API calls once locally,
   then freeze them for CI.
5. Add MusicBrainz token-bucket rate limiter (1 req/sec) as a reusable
   utility any MusicBrainz-calling code must go through.

**Acceptance criteria**
- Given a known TMDB title, `search()` + `get_item()` return a
  `CanonicalMediaItem` with correct field mapping (unit test against
  fixture).
- Duplicate-import test: importing the same movie twice (same `tmdb_id`)
  results in exactly one `media_items` row (step 1 dedup).
- Fuzzy-match test: two near-identical titles with same year ±1 correctly
  flag as a candidate match (step 3) without auto-merging.
- No live network calls occur during `pytest` in CI (verified by fixture
  enforcement / network-block in the integration test config).

---

## 7. Phase 4 — Media Catalog & Library API

**Doc refs:** API Spec §2–4, SRS FR-1–FR-3, UI/UX Spec §2.2–2.3 (for shape
expectations only, not UI itself).

**Deliverables**
- Routers implementing every endpoint in API Spec §2 (Media Catalog), §3
  (Library), §4 (Collections) verbatim — same paths, methods, semantics.
- `POST /v1/media/import` enqueues a Dramatiq job and returns `202` + job id
  (background worker implemented in Phase 9; stub the enqueue here and wire
  it fully once Phase 9 lands).
- Collections AI-generate flow returns a **preview only**
  (`POST /v1/collections/ai-generate`) — never persists until
  `POST /v1/collections/{id}/confirm` (ADR-009). This can call a stub AI
  service until Phase 8 lands; wire the real Librarian call in Phase 8.

**Steps**
1. Implement `/v1/media/search`, `/v1/media/{id}`, `/v1/media/import`,
   `/v1/media/import/{job_id}` using the Phase 3 providers + Phase 2
   repositories.
2. Implement `/v1/library/*` (add/list/patch/delete/rating/notes/tags) using
   `UserMediaRepository`, always scoped by the authenticated `user_id`.
3. Implement `/v1/collections/*` including the propose/confirm two-step flow.
4. OpenAPI schema auto-generated by FastAPI must be complete and accurate at
   `/docs` — this becomes the frontend's type-generation source (Phase 15).
5. Integration tests: full request → repository → ephemeral Postgres
   (service container) for every endpoint, plus the two-step AI-collection
   confirm flow explicitly testing "must not persist before confirm."

**Acceptance criteria**
- Every endpoint in API Spec §2–4 exists, is documented in `/docs`, and has
  at least one integration test.
- `POST /v1/collections/ai-generate` never writes to `collections`/
  `collection_items` before `/confirm` is called (regression-guarded test,
  mirrors ADR-009 and the frontend's later `AIActionCard` test).
- Pagination (`?cursor=&limit=`, default 20 / max 100) works on `/v1/library`.

---

## 8. Phase 5 — Search Service (Hybrid Retrieval)

**Doc refs:** HLD §5, §7, LLD §5, API Spec §5, SRS FR-4, ADR-004.

**Deliverables**
- `app/services/search/` implementing the hybrid pipeline from HLD §7:
  lexical (Postgres `tsvector`) → vector (`pgvector` cosine, `user_id`-filtered)
  → structured filters (SQL `WHERE`) → graph traversal (recursive CTE over
  `media_relationships`) → rank fusion (40% semantic / 30% lexical / 20%
  metadata / 10% personalization).
- `SearchPlan`/`SearchFilters` Pydantic models exactly per LLD §5.
- `POST /v1/search` (direct hybrid search) and `POST /v1/search/natural`
  (LLM parses free text → `SearchPlan` → hybrid retrieval, LLM never touches
  the DB — FR-4.5/ADR-003).
- Validation: max 2 retries on malformed LLM `SearchPlan` output, then
  deterministic fallback to lexical-only search (ADR-004).

**Steps**
1. Implement lexical search using the `idx_media_items_fts` GIN index.
2. Implement vector search using `idx_embeddings_ivfflat`, always injecting
   `WHERE user_id = :user_id OR user_id IS NULL` server-side (Security §4) —
   never accept a client- or LLM-supplied scope.
3. Implement structured filter application (`runtime_max`, `year_min/max`,
   `mood_exclude`, `user_status_exclude`).
4. Implement recursive-CTE graph traversal over `media_relationships` for
   cross-media queries (SRS FR-6.2 example: "movies based on books rated
   highly").
5. Implement rank fusion with the exact weights above.
6. Implement `/v1/search/natural`: call `LLMProvider.structured_output()`
   with the `SearchPlan` schema, validate with Pydantic, retry ≤2 times on
   failure, fall back to lexical-only on exhaustion — never crash the
   request (Testing Strategy §4).
7. Acceptance-test the SRS §5 example directly: searching "Dune" ranks the
   exact title match first (lexical weight dominates exact matches).

**Acceptance criteria**
- SRS Acceptance Criteria §5 (Dune exact-match ranking) passes as an
  automated test.
- A structured-output contract test proves malformed LLM JSON never crashes
  the request and correctly falls back (Testing Strategy §4).
- Vector search integration test proves a user never receives another
  user's private (`user_interaction`/`collection`) embeddings in results.

---

## 9. Phase 6 — LLM Provider Abstraction & Embedding Generation

**Doc refs:** LLD §8–9, ADR-006, Infrastructure Design §2 (LLM/embedding
rows).

**Deliverables**
- `app/providers/llm/base.py` — `LLMProvider` ABC exactly per LLD §9
  (`generate`, `embed`, `structured_output`).
- `GeminiProvider` (primary), `GroqProvider` (fallback), `LocalOllamaProvider`
  (optional self-hosted fallback).
- `ProviderRouter` selecting by config, falling back to the next provider in
  priority order on `429`.
- Embedding generation for the four types from LLD §8: `metadata`,
  `semantic_summary`, `user_interaction`, `collection` — each a row in
  `embeddings` keyed by `(media_id, user_id nullable, embedding_type)`,
  768-dim (§0.4).
- Fallback to self-hosted `sentence-transformers` on the worker CPU if the
  Gemini embedding free quota is exhausted (Infrastructure Design §2).

**Steps**
1. Implement the ABC and both hosted providers against their real free-tier
   APIs (Gemini, Groq).
2. Implement `ProviderRouter` with 429-triggered failover, logged (this feeds
   Observability §8's "LLM provider rate-limited" runbook later).
3. Implement `sentence-transformers`-based local embedding fallback,
   dimension-matched to 768 (pick a 768-dim-class open model, e.g. a
   `sentence-transformers` MiniLM/BGE-small variant — verify the actual
   output dimension equals 768 before wiring it in, or add a linear
   projection layer if not, so the `embeddings` table schema never has to
   change).
4. Wire embedding generation into the entity-resolution LLM step (Phase 3)
   now that this abstraction is real (unstub it).

**Acceptance criteria**
- Unit test: `ProviderRouter` fails over from Gemini→Groq on a simulated 429
  without the caller needing to know.
- Embedding output from every configured provider path (Gemini and the
  self-hosted fallback) is exactly 768-dim before insertion — enforced by a
  runtime assertion + test, not just convention.
- `structured_output()` round-trips a Pydantic schema correctly for at least
  two different schemas (`SearchPlan` from Phase 5, entity-resolution match
  schema from Phase 3).

---

## 10. Phase 7 — Tool-Calling Layer (LLM Actions)

**Doc refs:** LLD §7, ADR-003, ADR-009, Security Design §3/§7, SRS FR-5.2.

**Deliverables**
- `app/tools/` implementing the exact tool set from LLD §7: `search_media`,
  `get_media`, `search_library`, `create_collection`, `add_to_collection`,
  `rate_media`, `add_note`, `get_user_statistics`, `recommend_media`.
- Execution flow enforced exactly: LLM proposes tool_call → Pydantic-validate
  args → authorization check (resource ownership re-verified server-side,
  independent of LLM claims) → execute via Repository → structured result
  returned to LLM.
- Mutating tools not unambiguously/explicitly requested by the user are
  surfaced as `pending_confirmation`, never auto-executed (ADR-009).

**Steps**
1. Define each tool's Pydantic argument schema and implementation, each
   calling only the Phase 2 repositories (never raw SQL, never a DB
   connection directly — ADR-003).
2. Implement the authorization re-check: even if the LLM's tool_call args
   name a `media_id`/`collection_id` the user doesn't own, the repository
   call must fail with a 403-equivalent, not silently succeed.
3. Implement the `pending_confirmation` surfacing convention shared with the
   `/v1/ai/actions/{action}/confirm` endpoint (built in Phase 8).
4. Security test (Testing Strategy §4): "LLM proposes an action on another
   user's resource → must be rejected by the authorization layer" —
   automate this exact scenario.

**Acceptance criteria**
- Every tool has a unit test for valid args, invalid args (Pydantic
  rejection), and cross-tenant resource abuse (must be rejected).
- No tool implementation contains a raw SQL string or a bypass of the
  Repository layer (code-review checklist item + grep-based CI check).

---

## 11. Phase 8 — RAG Pipeline & Librarian Chat Endpoint

**Doc refs:** LLD §6, §11, Security Design §7, SRS FR-5, API Spec §6,
UI/UX Spec §2.5 (response-shape expectations only).

**Deliverables**
- `app/services/ai/rag.py` implementing the exact 10-step pipeline from
  LLD §6 (classify intent → rewrite/expand query → extract `SearchPlan` →
  hybrid retrieval top-K≈30 → spoiler filter → rerank → dedupe by media_id →
  compress to top 8–12 chunks → build prompt with citations → call LLM →
  parse `answer`+`sources[]`).
- Spoiler enforcement (LLD §11): exclude any chunk tagged `contains_ending`
  unless `spoiler_level == "full"`.
- Privacy enforcement (LLD §11): per-user `ai_access_flags` bitmask checked
  in the context builder itself (not just a prompt instruction) before
  including `private_notes`/`history` chunk types — defense in depth.
- Prompt-injection containment (Security Design §7): content from external
  providers or user notes is always framed as data, never instructions;
  system prompt explicitly instructs the model to ignore embedded
  instructions; tool-calls remain subject to the Phase 7 authorization layer
  regardless of what the model "decides."
- `POST /v1/ai/chat` (streaming), `POST /v1/ai/actions/{action}/confirm`,
  `GET /v1/ai/conversations/{id}` exactly per API Spec §6, including the
  exact response shape (`answer`, `sources[]`, `actions[]`,
  `conversation_id`).
- Every `/v1/ai/*` interaction logged to `ai_interactions` with the fields
  from Observability §5 (query, retrieved_document_ids, model +
  prompt_version, latency_ms, tokens_in/out, cost_estimate, user_feedback).

**Steps**
1. Implement intent classification + query rewriting via
   `LLMProvider.structured_output()`.
2. Wire hybrid retrieval (Phase 5) as the retrieval step.
3. Implement spoiler filtering against a `contains_ending` chunk tag (add
   this tag to relevant embedding metadata during ingestion/enrichment,
   Phase 9).
4. Implement privacy-flag filtering by checking `ai_access_flags` before
   including private chunk types — write a dedicated test proving a
   disabled category is never present in the LLM context even if retrieval
   would otherwise surface it.
5. Implement context compression/citation-chunk-ID mapping so `sources[]`
   in the response can be traced back to concrete `media_id`s.
6. Implement SSE/streaming response for `/v1/ai/chat`.
7. Wire the Phase 7 tool-calling layer into the agent loop so the Librarian
   can propose actions inline with its answer.
8. Implement `ai_interactions` logging with PII scrubbing (private
   notes/reviews never logged in plaintext — Observability §6, Security §7).
9. Unwire the stub AI service from Phase 4's `/v1/collections/ai-generate`
   and connect it to this real pipeline.

**Acceptance criteria**
- SRS acceptance criterion: given a spoiler-sensitive question without
  opting into spoilers, the response contains no plot-resolution content —
  automated test using a fixture item with a tagged `contains_ending` chunk.
- Golden-query test set (Testing Strategy §4) run against a mocked LLM
  provider for deterministic prompt/context assertions, plus a smaller
  periodic run against the real free-tier LLM for quality regression.
- Privacy-flag test: disabling "private notes" access is reflected in the
  next Librarian answer's available context (mirrors frontend E2E journey 5
  in 22-Frontend-Testing-Strategy.md).
- Every response includes a non-empty `sources[]` when the answer is
  grounded in retrieved data (FR-5.1).
- `ai_interactions` rows contain zero plaintext private-note/review content
  (scrub test).

---

## 12. Phase 9 — Background Jobs (Dramatiq Workers)

**Doc refs:** LLD §10, HLD §9 (worker topology), SRS FR-8.2/NFR-8,
Infrastructure Design §2 (worker row).

**Deliverables**
- `app/workers/tasks.py` with the four actors from LLD §10:
  `import_media` (queue `metadata_import`, max_retries=5),
  `enrich_media` (queue `enrichment` — AI tags/themes/mood/`contains_ending`
  tagging used by Phase 8's spoiler filter),
  `generate_embeddings` (queue `embedding`),
  `recompute_taste_profile` (queue `taste_profile`, periodic daily).
- Dramatiq configured against Upstash Redis as broker.
- Import reconciliation pipeline (SRS FR-8) with preview-before-commit
  (`POST /v1/import`, `GET /v1/import/{id}`, `POST /v1/import/{id}/commit`)
  supporting CSV/JSON/Letterboxd export/Goodreads export/Spotify playlist
  export (FR-8.1).
- Export endpoint (`GET /v1/export`) returning full user data as JSON
  (FR-8.3, right-to-portability).

**Steps**
1. Wire Dramatiq to the Upstash broker; confirm actors dequeue locally via
   docker-compose Redis first, then against real Upstash.
2. Implement `import_media`: calls Phase 3 providers + entity resolution,
   never blocks the API request/response cycle (NFR-8).
3. Implement `enrich_media`: LLM-generates tags/themes/mood and the
   `semantic_summary` embedding type; tags plot-resolution chunks as
   `contains_ending` for Phase 8's spoiler filter to consume.
4. Implement `generate_embeddings` for all four embedding types.
5. Implement `recompute_taste_profile` as a daily periodic job populating
   `taste_profiles` (this defines the actual TasteProfile computation the
   docs reference in FR-7.1/FR-7.3 but don't fully specify — implement it as:
   weighted genre/theme affinity from ratings ≥7 minus dislikes from ratings
   ≤3, decayed by recency, persisted per user per time window, with the
   exact weighting documented in code comments and covered by a unit test
   pinning expected output for a fixed input history).
6. Implement CSV/Letterboxd/Goodreads/Spotify-export parsers producing a
   reconciliation preview (matches to existing catalog vs. new items vs.
   ambiguous — reusing Phase 3 entity resolution) before any commit.
7. Implement `/v1/export` cascading through all per-user tables.

**Acceptance criteria**
- Enqueuing `import_media` returns `202` immediately; the import completes
  asynchronously and is pollable via `/v1/media/import/{job_id}` (NFR-8
  automated test: API responds well under the latency budget even while the
  job is still running).
- `recompute_taste_profile` unit test pins expected affinity output for a
  fixed rating history fixture.
- Import commit test: reconciliation preview → commit produces exactly the
  reviewed set of `media_items`/`user_media` rows, no duplicates (entity
  resolution reused correctly).
- `/v1/export` + account-deletion cascade test: deleting a user removes all
  per-user rows via FK `on delete cascade` (GDPR-style, Security §9).

---

## 13. Phase 10 — Security Hardening Pass

**Doc refs:** Security Design (all), ADR-003, ADR-009.

**Deliverables**
- Full tenant-isolation test suite (two users, every per-user endpoint,
  including AI chat context) — this is the CI gate referenced throughout
  the docs; make it comprehensive now that every feature exists.
- `pip-audit`/`npm audit` wired into CI (done fully in Phase 18, but run
  locally now as a checkpoint).
- Secrets audit: confirm no key/token is logged anywhere (grep
  `ai_interactions`, Sentry breadcrumbs, structured logs).
- Object storage bucket policy review: per-user signed URLs, no cross-user
  access on Supabase Storage.
- Final review of the CI "no endpoint without explicit `user_id` scope"
  lint rule — verify it actually catches a deliberately-broken test
  endpoint (mutation test the lint itself).

**Acceptance criteria**
- Zero cross-tenant data leaks across every endpoint, including AI chat
  (SRS Success Metric, PRD §8).
- The CI static-analysis check for unscoped queries fails on a deliberately
  unscoped test route and passes once fixed (proves the check works, not
  just that it's present).

---

## 14. Phase 11 — Observability

**Doc refs:** Observability & Operations (all).

**Deliverables**
- `structlog` JSON logging with `request_id`/`conversation_id` correlation,
  end-to-end.
- Sentry integrated (backend `sentry-sdk`, frontend `@sentry/nextjs` in
  Phase 21).
- `prometheus-fastapi-instrumentator` exposing `/metrics`, scraped by
  Grafana Cloud free tier; dashboards for the metrics list in Observability
  §4.
- `ai_interactions` logging already built in Phase 8 — add the Grafana
  dashboards on top (retrieval count trend, avg relevance score, LLM
  error/rate-limit rate, feedback ratio).
- Privacy-aware log scrubbing middleware (unit-tested — Observability §6).
- Alerting: Sentry email/Slack on new error types; Grafana alert rules for
  p95 latency, queue depth, LLM 429 rate; GitHub Actions scheduled synthetic
  health-check workflow hitting `/healthz` + a smoke `/v1/ai/chat` query,
  opening a GitHub Issue on failure.
- 90-day `ai_interactions` retention + purge/aggregation job (Observability
  §9) — implement as an additional Dramatiq periodic actor.

**Acceptance criteria**
- A deliberately-thrown backend exception appears in Sentry within the free
  tier's expected latency.
- `/metrics` is reachable and scraped successfully by a local Grafana Cloud
  agent config.
- Log-scrubbing unit test proves private note/review text never appears in
  emitted logs.
- Synthetic health-check GitHub Action runs on schedule and correctly opens
  an Issue on a simulated `/healthz` failure.

---

## 15. Phase 12 — Backend Testing Completion

**Doc refs:** Testing Strategy (all).

**Deliverables**
- Full pyramid: unit (field mappers, entity resolution scoring, `SearchPlan`
  validation, rank fusion, spoiler filtering, TasteProfile math) →
  integration (API→repo→ephemeral Postgres, provider fixtures, RLS suite,
  background-job harness) → E2E (Playwright, the 5 journeys in Testing
  Strategy §6).
- Contract test: OpenAPI schema is the single source of truth; a CI step
  fails if backend changes break the schema without a corresponding
  frontend type regeneration (wired fully once frontend exists, Phase 19).
- Load test script (`Locust`) validating NFR-1 (<800ms P95 non-AI) and
  NFR-2 (<3s AI first-token) — run manually/periodically against staging,
  not on every PR (respects free-tier provider rate limits).
- Chaos/degradation tests: mocked 5xx/429 from providers/LLM, asserting the
  system degrades per HLD §8 (metadata imports queue+retry; AI chat shows
  degraded-mode message with fallback to non-AI hybrid search; vector search
  unavailable falls back to lexical+structured).

**Acceptance criteria**
- CI gate (Testing Strategy §9) enforced: PR cannot merge unless lint,
  type-check, unit+integration suites, tenant-isolation suite all pass, and
  OpenAPI schema diff is reviewed.
- Locust run against local/staging environment demonstrates NFR-1/NFR-2
  targets are met under realistic MVP load.
- All 5 E2E journeys from Testing Strategy §6 pass against a running stack.

---

## 16. Phase 13 — Frontend Scaffolding & Design System

**Doc refs:** Frontend Architecture (all), Frontend Design System (all).

**Deliverables**
- Next.js App Router structure exactly per Frontend Architecture §2.
- Design tokens exactly per Design System §2 (CSS variables — colors,
  spacing, radius, typography, media-type accent colors).
- Typography scale per Design System §3.
- `shadcn/ui` primitives themed to the tokens; `lucide-react` icon set;
  dark-first with light theme token set (Design System §8), toggle persisted
  via non-sensitive `localStorage` (State Management §7 exception).
- BFF layer (Next.js Route Handlers) per Frontend Architecture §4: attaches
  Supabase session JWT server-side, enables SSE pass-through for
  `/v1/ai/chat`.
- `openapi-typescript` + `openapi-fetch` pipeline generating the typed API
  client from the backend's live OpenAPI schema (Data/API Integration §1).

**Steps**
1. Scaffold route groups: `(marketing)/`, `(app)/{dashboard,library,
   media/[id],search,collections,librarian,analytics,settings/privacy}`.
2. Implement design tokens as CSS variables in `globals.css`; wire Tailwind
   config to reference them, not hardcoded hex values.
3. Install and theme `shadcn/ui` primitives catalog: Button, Input, Select,
   Textarea, Checkbox, Toggle, Badge, Avatar, Card, Tabs, Tooltip,
   Dialog/Sheet, Toast, Skeleton (Design System §4 — RatingControl,
   StarDisplay, Chip/TagPill, ProgressBar are custom, built in Phase 14).
4. Implement the BFF Route Handler proxy layer with JWT attachment and SSE
   pass-through.
5. Add a CI step (or local script) that regenerates typed API client from
   the running backend's OpenAPI schema and fails the build on drift.
6. Set up Storybook for the primitive catalog (used as the visual-regression
   baseline later, Frontend Testing Strategy §6).

**Acceptance criteria**
- Every route in the App Router structure exists (can be a stub page) and
  renders without console errors.
- Storybook boots and shows every primitive with default/interactive states.
- The typed API client compiles with zero `any` leakage from the OpenAPI
  schema for at least the endpoints built so far.
- Dark/light toggle persists across reload and does not affect any
  security-sensitive state.

---

## 17. Phase 14 — Core Screens: Dashboard, Library, Media Detail, Search

**Doc refs:** UI/UX Design Spec §2.1–2.4, Frontend Component Architecture
(all), Frontend State Management §1–4, Frontend Routing §1–4,
Frontend Data/API Integration §2–4.

**Deliverables**
- Composite components: `MediaCard`, `MediaTypeIcon`, `RatingControl`,
  `TagInput`, `SourceCitationList` (used later in Librarian), `ProviderBadge`
  — exactly per Component Architecture §3, following the slot/variant
  pattern (§5) so `MediaCard` is reused across grids/search/collections
  without forking.
- Feature blocks: `LibraryGrid`, `LibraryFilterBar` with server-state hooks
  (`useLibrary`, `useRateMedia`, etc.) per State Management §3, using
  optimistic updates only for low-risk mutations (rating, favoriting, status
  change — §4).
- Dashboard screen: Continue rail, library counts by type, "Because you
  liked…" rail, AI insights card, recent activity feed, pinned collections
  (UI/UX §2.1).
- Library screen: unified grid/list toggle, filters (type/status/tag/rating),
  bulk actions with AI-suggested-tag confirmation per ADR-009 (UI/UX §2.2).
- Media Item Detail screen: core metadata, user activity, personal notes, AI
  Context panel with the exact sub-sections from UI/UX §2.3 ("Why you like
  it", "Similar in your library", "Related books", "Related music", "People
  connected to this", "Collections containing this", "Ask AI about this"
  deep link into `/librarian?context=media_id`).
- Search screen: single bar, auto-classified lexical vs. natural-language
  (no mode switch, FR-4.5), result cards with match-type badge (UI/UX §2.4).
- URL-encoded state for search/library filters/pagination (Routing §3).
- Route protection: server-side Supabase session check on `(app)/` layout,
  redirect unauthenticated users to `/login` (Routing §2).
- `loading.tsx`/`error.tsx` per route segment, including the distinct
  "waking up the librarian…" cold-start state (Routing §5, Frontend
  Architecture §7).

**Steps**
1. Build primitives → composite → feature blocks in that order (Component
   Architecture §1 layering — never let a primitive import a domain type).
2. Implement `useLibrary`/`useRateMedia`/etc. hooks exactly per the code
   pattern in State Management §3, including the cache-invalidation map
   (§6): rating → invalidates `library`, `media/{id}`, eventually
   `analytics/taste`; add-to-collection → invalidates `collections`,
   `collection/{id}`; confirm-AI-collection → invalidates `collections`.
3. Build each of the 4 screens, wiring URL state for shareable/bookmarkable
   views per Routing §3.
4. Implement the cold-start handling: 401→silent redirect to `/login`,
   429→"the librarian is a bit busy" toast, cold-start timeout→retry once
   automatically with "waking up…" state before surfacing an error (Data/API
   Integration §5).
5. Implement empty states with an action per UI/UX §3 (e.g., empty library →
   Import CTA).

**Acceptance criteria**
- E2E journey 1 from Testing Strategy §6 passes: sign up → search "Arrival"
  → add to library → rate 9/10.
- E2E journey 2 passes: natural-language search returns filtered,
  non-watched results.
- Bulk AI-suggested tagging requires explicit confirmation before applying
  (ADR-009 regression test at the frontend layer, mirroring the backend one
  from Phase 4).
- Search/library filter state survives a page reload (URL is source of
  truth, Routing §3).
- Unauthenticated access to any `(app)/` route redirects to `/login` before
  any protected data fetch fires (verified via network-tab assertion in an
  integration test, not just visual redirect).

---

## 18. Phase 15 — Librarian Chat (Streaming AI Interface)

**Doc refs:** UI/UX Spec §2.5, Frontend Architecture §6, Frontend State
Management §5, Data/API Integration §3/§6, Design System §6.

**Deliverables**
- `librarian/` feature module, isolated per module-boundary rule (Frontend
  Architecture §8 — never imports directly from `library/` internals).
- Conversational thread UI with streamed token rendering via `ReadableStream`
  (Data/API Integration §3).
- `SourceCitationList` expandable "Based on N items in your library" panel
  on every assistant message (FR-5.1).
- `AIActionCard` rendering pending AI-proposed mutations with distinct
  Accept/Reject — never auto-applied, never optimistic (State Management
  §4, ADR-009). Confirming calls
  `POST /v1/ai/actions/{action}/confirm`; only on success does the relevant
  TanStack Query cache invalidate (Data/API Integration §6).
- `SpoilerToggle` per-conversation control.
- Streaming reducer: in-flight message held in local `useReducer` state,
  committed to the TanStack Query cache only once the stream completes
  including `sources`/`actions` (State Management §5) — the cache must never
  represent a partial/inconsistent message.
- `/librarian?context=media_id` deep link pre-scoping a new conversation
  (Routing §3).
- Visual language: `--color-accent` + distinct rounded "assistant" bubble
  shape used consistently for all AI surfaces (Design System §6).

**Steps**
1. Implement the streaming fetch + incremental decode per the exact pattern
   in Data/API Integration §3.
2. Implement the `useReducer`-based accumulator, committing to TanStack Query
   only on stream completion.
3. Implement `AIActionCard` with the confirm-then-invalidate flow, never
   before.
4. Implement `SourceCitationList` mapping backend `sources[]` → expandable
   chips.
5. Implement `SpoilerToggle` wired to `spoiler_level` on the chat request.
6. Implement the `context=media_id` deep link, pre-loading a scoped system
   context for the new conversation.

**Acceptance criteria**
- E2E journey 3 passes: ask a question → verify streamed answer renders →
  verify sources panel expands → verify a proposed action requires explicit
  confirm.
- E2E journey 4 passes: spoiler toggle changes chat behavior on a re-asked
  question.
- Integration test: `AIActionCard` blocks cache invalidation until explicit
  confirm (ADR-009 regression guard, Frontend Testing Strategy §4).
- `aria-live="polite"` region correctly announces streaming updates
  incrementally without flooding (verified in Phase 20 a11y pass, but wire
  it now).

---

## 19. Phase 16 — Collections, Analytics, Import Wizard, Privacy Settings

**Doc refs:** UI/UX Spec §2.6–2.8, API Spec §7–9, SRS FR-3/FR-7/FR-8/FR-9.

**Deliverables**
- Collections screen: manual creation (search→add) and AI-generate flow
  (prompt → proposed item list with rationale → user edits/approves →
  persists) per UI/UX §2.6 and FR-3.2.
- Analytics ("Your Taste") screen: `TasteAffinityChart` (genre/theme/style,
  Recharts-based) and taste-evolution timeline (UI/UX §2.7, FR-7.3),
  consuming `/v1/analytics/taste` and `/v1/analytics/taste/evolution`.
- Import wizard: source selection → upload → `ImportPreviewTable`
  reconciliation UI shared across CSV/Letterboxd/Goodreads/Spotify (UI/UX
  §2.6 pattern, Component Architecture §3) → commit, using the Phase 9
  backend flow.
- Privacy Settings screen: checklist UI for AI access flags (library /
  ratings / collections / notes / private notes / listening history) with
  plain-language explanations, matching PRD's privacy control intent
  (§0.4 note — "Product Vision §53" maps to this feature as described in
  PRD §7 user story 6 and SRS FR-5.4) — enforced in the backend RAG context
  builder (Phase 8), not just this UI.
- File upload streamed directly to the backend `/v1/import` endpoint via a
  Route Handler, never fully buffered in browser memory (Data/API
  Integration §7).

**Steps**
1. Build Collections screen with both flows; AI-generate flow renders
   proposals using `AIActionCard`-style confirmation before persisting.
2. Build Analytics screen; wire `staleTime: 10 min` caching (backed by the
   daily `recompute_taste_profile` job anyway, Data/API Integration §4).
3. Build Import wizard + `ImportPreviewTable`, reusable across all 4 import
   sources.
4. Build Privacy Settings; toggling a flag invalidates `user/me` and forces
   a fresh Librarian context on the next chat turn (State Management §6).

**Acceptance criteria**
- E2E journey 5 (Testing Strategy §6): import CSV → reconciliation preview →
  commit works end-to-end.
- E2E journey 5 (Frontend Testing Strategy §5): disabling "private notes"
  access is reflected in the next Librarian answer's available context
  (verified via mocked backend assertion, never by leaking real content).
- Taste-evolution chart renders correctly against a seeded multi-month
  rating history fixture.

---

## 20. Phase 17 — State Management, Performance & API Integration Hardening

**Doc refs:** Frontend State Management (all), Frontend Performance
Strategy (all), Frontend Data/API Integration §4–8.

**Deliverables**
- Full cache-invalidation map from State Management §6 implemented and
  tested for every mutation.
- Zustand store for auth session, privacy-settings cache, active
  spoiler-level preference (global client state only where genuinely
  cross-cutting — State Management §1–2).
- Performance budgets from Performance Strategy §1 met: LCP<2.5s, INP<200ms,
  CLS<0.1, initial route JS<200KB gzipped, AI first-token<3s.
- Server Components by default for data-heavy static views; Client
  Components only where interactive, kept leaf-level (Performance §2).
- `next/image` for all cover art; images proxied/cached rather than
  hot-linked where provider terms allow (Performance §3).
- `prefetchQuery` on hover/link-intent for library→media-detail navigation
  (Performance §4).
- Debounced (250ms) search-as-you-type with `AbortController` cancellation
  (Performance §4, also protects free-tier LLM/provider quotas).
- Route-based code splitting automatic; `analytics` and `import` wizard
  dynamically imported (Performance §5).
- Conversation history virtualization for long Librarian threads
  (Performance §6).
- Vercel Analytics wired for real-user Web Vitals monitoring (Performance
  §8).
- Rate-limit-aware Librarian input: client-side debounce + disabled state
  with countdown after a recent `429` (Data/API Integration §8).

**Acceptance criteria**
- Lighthouse (or equivalent) run against the production build meets every
  budget in Performance Strategy §1.
- Bundle analysis confirms `analytics`/`import` routes are not in the
  initial route's JS payload.
- A simulated `429` on `/v1/ai/chat` correctly disables the Librarian input
  with a visible countdown, re-enabling automatically.

---

## 21. Phase 18 — Accessibility

**Doc refs:** Frontend Accessibility Specification (all).

**Deliverables**
- WCAG 2.1 AA target across all authenticated and marketing surfaces.
- `eslint-plugin-jsx-a11y` in CI lint step.
- `@axe-core/react` runtime warnings in dev.
- `@axe-core/playwright` automated a11y assertions on critical E2E flows
  (library, media detail, librarian chat, import wizard).
- Contrast verified (4.5:1 text / 3:1 large text) via Storybook a11y addon;
  media-type accent colors never the sole differentiator (always
  icon+label).
- Full keyboard operability on every interactive element, visible focus
  rings using `--color-accent`; command palette (`Cmd+K`) fully
  keyboard-operable.
- Semantic HTML (`<nav>`, `<main>`, `<article>` for `MediaCard`, real
  `<button>` not `<div onClick>`).
- `aria-live="polite"` for streaming chat (already wired Phase 15 — verify
  here).
- `aria-label`s on all icon-only controls.
- Forms (import wizard, ratings/notes, privacy settings) have associated
  labels, `aria-describedby` error messaging, success/failure announcements.
- `AIActionCard`/`SourceCitationList` accept/reject actions have distinct
  accessible names, not icon-only.
- `prefers-reduced-motion` respected: streaming/transition animations
  degrade to near-instant.

**Acceptance criteria**
- Automated a11y checks pass on every PR (CI gate).
- Manual keyboard-only pass and one screen-reader pass (VoiceOver or NVDA,
  both free) completed and issues triaged with no severity downgrade.
- Zero critical/serious axe violations on the 4 critical flows listed above.

---

## 22. Phase 19 — Frontend Testing Completion

**Doc refs:** Frontend Testing Strategy (all).

**Deliverables**
- Unit (Vitest + RTL): every primitive tested for default render, keyboard
  interaction, disabled/error states; hooks tested via `renderHook` with the
  typed API client mocked.
- Component/Visual: Storybook stories for every Design System component,
  serving as the visual-regression baseline (Chromatic free tier, or manual
  PR screenshot review if quota insufficient).
- Integration (RTL + MSW): feature blocks tested against a mocked API layer
  matching the OpenAPI contract — MSW handlers generated from the same
  schema as the typed client so mocks can't silently drift.
- E2E (Playwright): all 6 journeys from Frontend Testing Strategy §5,
  running against the real Vercel preview deployment URL for each PR (not
  just localhost).
- Contract check: `openapi-typescript` diff in CI prevents frontend/backend
  type drift.
- Flake management: auto-waiting assertions only (no arbitrary sleeps), CI
  retries=2 to absorb free-tier cold-start variance without masking genuine
  failures.

**Acceptance criteria**
- Full frontend suite (unit + integration + a11y + contract) runs green on
  every PR.
- Playwright E2E runs against the actual Vercel preview URL and passes all
  6 journeys, including the responsive/mobile viewport smoke pass.
- A deliberate backend schema change without a corresponding frontend type
  regeneration fails CI (contract-check proof).

---

## 23. Phase 20 — CI/CD Pipeline

**Doc refs:** Deployment/CI-CD Specification (all).

**Deliverables**
- GitHub Actions workflow triggered on every PR: `lint-and-typecheck`
  (ruff, mypy, eslint, tsc), `backend-tests` (pytest+coverage, pip-audit,
  Postgres+Redis service containers), `frontend-tests` (npm test, npm
  audit), `build` (docker build backend+frontend, Playwright E2E against
  staging preview) — exactly per CI Spec §2.
- CD: Vercel auto-deploys `develop`→preview, `main`→production via native
  GitHub integration; Render/Fly.io auto-deploys `main`→production,
  `develop`→staging via GitHub integration + `render.yaml`/`fly.toml`.
- Alembic migrations run as a pre-deploy release step (Render Deploy Hooks /
  Fly.io `release_command`) so schema changes land before new app code
  serves traffic.
- Environment promotion flow exactly per CI Spec §4 (feature branch → PR →
  CI → merge to develop → staging auto-deploy → manual smoke/E2E → PR
  develop→main → CI → merge → production auto-deploy).
- Rollback: one-click redeploy-previous-version on all three platforms;
  migrations written backward-compatible for one release to make rollback
  safe.
- GitHub Actions Encrypted Secrets for CI-only test keys (fixtures only —
  no real provider keys needed in CI, Testing Strategy §3); production
  secrets live only in Render/Fly.io/Vercel encrypted env stores.
- Semantic version tags on merge to `main` via `release-please` (free/OSS);
  changelog auto-generated from conventional commits.
- Feature flags via the `feature_flags` Postgres table + short-TTL in-memory
  cache (CI/CD Spec §8) — no paid flag service.

**Acceptance criteria**
- A PR with a failing test cannot merge (branch protection + required
  status checks).
- Merge to `develop` triggers a real staging deploy on both Vercel and
  Render/Fly.io within their free-tier auto-deploy behavior.
- Merge to `main` triggers a real production deploy on both platforms, with
  the DB migration release step running before the new app version serves
  traffic (verified with a deliberate additive migration).
- A one-click rollback on Render/Fly.io/Vercel is exercised at least once in
  a dry run against staging.

---

## 24. Phase 21 — Production Free-Tier Operations

**Doc refs:** Infrastructure Design §5–8, Observability §7–8, ADR-008.

**Deliverables**
- Cold-start mitigation: a free GitHub Actions scheduled workflow pinging
  `/healthz` every 10 minutes during expected usage hours; frontend
  "waking up the librarian…" loading state (already built Phase 14) wired
  to real cold-start detection in production.
- Scaling-trigger monitoring dashboard (Grafana, built Phase 11) tracking
  the exact signals from Infrastructure Design §6 (Supabase storage >80% of
  quota, Upstash command count near daily cap, LLM free-tier rate limits
  routinely hit, Render free instance-hours exhausted) with each signal
  documented alongside its corresponding upgrade action — no signal without
  an action.
- Operational runbooks (Observability §8) documented in the repo wiki/README:
  LLM rate-limited → router failover + Grafana check; free-tier quota near
  exhaustion → prune data / throttle non-critical jobs (e.g., pause
  `taste_profile` recompute); cold-start complaints → verify keep-warm
  Action is running.
- `ai_interactions` 90-day retention + purge/aggregation (already
  implemented Phase 11 — verify it's actually running on schedule in
  production).
- Frontend Sentry (`@sentry/nextjs`) wired for production error tracking
  (backend Sentry already live from Phase 11).
- Final $0-cost audit: walk every row of §1's stack table against the live
  production deployment and confirm no paid tier, trial tier, or
  credit-card-gated quota was actually used anywhere.

**Acceptance criteria**
- Keep-warm Action demonstrably prevents a user-facing cold start during a
  simulated "expected usage hours" test window.
- Every scaling-trigger signal in Infrastructure Design §6 has a live
  Grafana panel and a documented, actionable response.
- Full production deployment (backend, frontend, DB, cache, workers, all
  metadata providers, LLM/embeddings, CI/CD, monitoring) runs at **$0/month**
  excluding an optional custom domain (Infrastructure Design §8) — confirm
  by reviewing billing pages on every provider account from §2.

---

## 25. Cross-Cutting Rules That Apply in Every Phase

These are not phase-specific; violating any of them in *any* phase is a
build defect, not a style preference:

1. **The LLM never queries the database directly, ever** (ADR-003). If a
   phase seems to need this as a shortcut, stop — use the tool-calling
   layer (Phase 7) instead.
2. **Every repository method takes an explicit `user_id`** and every
   `pgvector`/SQL query scoping is injected server-side, never trusted from
   client or LLM input (Security Design §3–4).
3. **AI-proposed mutations are never auto-applied** — always
   `pending_confirmation` until explicit user confirmation (ADR-009), and
   never optimistic on the frontend (State Management §4).
4. **Every LLM JSON output is Pydantic-validated**; invalid output retries
   (bounded) then falls back deterministically — never crashes a request,
   never gets executed unvalidated (ADR-004).
5. **No paid tier, ever**, without explicit human sign-off logged in the
   repo (e.g., an ADR update) — if a free tier's limit is hit, follow the
   documented upgrade *trigger*, don't silently swap in a paid shortcut
   mid-build (ADR-008).
6. **Private user content (notes, reviews, history) is never logged in
   plaintext** anywhere — Sentry, structured logs, `ai_interactions` — only
   IDs/metadata (Security §7, Observability §6).
7. **New tables that hold per-user data must have RLS enabled in the same
   PR that creates them** — this is a CI-enforced gate, not a follow-up
   task (Database Design §4, Security §6).
8. **Docs win.** If this Implementation.md and `/Docs/*.md` disagree on
   anything not explicitly resolved in §0.4, stop and reconcile against
   `/Docs/*.md` before writing code.

---

## 26. Phase Summary Table (quick reference)

| Phase | Name | Primary Docs |
|---|---|---|
| 0 | Repo & local dev scaffolding | Infra §3–4, CI/CD §1, Frontend Arch §1–2 |
| 1 | DB schema & RLS | Database Design, ADR-001/002/005/007 |
| 2 | Backend core: config/auth/repositories | LLD §4, Security §2–3 |
| 3 | Metadata providers, normalization, entity resolution | LLD §1–3, SRS FR-1 |
| 4 | Media catalog & library API | API Spec §2–4, SRS FR-1–3 |
| 5 | Hybrid search service | HLD §5/§7, LLD §5, SRS FR-4 |
| 6 | LLM provider abstraction & embeddings | LLD §8–9, ADR-006 |
| 7 | Tool-calling layer | LLD §7, ADR-003/009 |
| 8 | RAG pipeline & Librarian chat | LLD §6/§11, API Spec §6, SRS FR-5 |
| 9 | Background jobs & import/export | LLD §10, SRS FR-7/8 |
| 10 | Security hardening | Security Design |
| 11 | Observability | Observability & Operations |
| 12 | Backend testing completion | Testing Strategy |
| 13 | Frontend scaffolding & design system | Frontend Architecture, Design System |
| 14 | Core screens (dashboard/library/detail/search) | UI/UX §2.1–2.4, Component Arch |
| 15 | Librarian chat UI | UI/UX §2.5, Frontend Arch §6 |
| 16 | Collections/analytics/import/privacy screens | UI/UX §2.6–2.8 |
| 17 | State mgmt, performance, API hardening | State Mgmt, Performance Strategy |
| 18 | Accessibility | Accessibility Spec |
| 19 | Frontend testing completion | Frontend Testing Strategy |
| 20 | CI/CD pipeline | Deployment/CI-CD Spec |
| 21 | Production free-tier operations | Infra §5–8, ADR-008 |

**Build order is strict for backend (0→12) and can partially parallelize
frontend phases 13–19 alongside backend phases 5–12 once Phase 4's OpenAPI
schema is stable** — but no frontend phase should start consuming an
endpoint that hasn't passed its own backend phase's acceptance criteria yet.