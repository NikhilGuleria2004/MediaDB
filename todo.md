# MediaDB — Coding Agent TODO

> **Purpose:** This file is the execution checklist for implementing MediaDB exactly as specified by `Docs/00-README-Index.md` through `Docs/22-Frontend-Testing-Strategy.md` and `Implementation.md`.
>
> **Execution rule:** Follow phases in order. Do not mark a phase complete until every checklist item and every acceptance criterion in that phase passes.
>
> **Source-of-truth rule:** The `Docs/*.md` files are authoritative. If this TODO or `Implementation.md` conflicts with the docs, stop, reconcile against the docs, and update the TODO before coding. The two explicitly resolved inconsistencies are: embeddings use `vector(768)`; references to a missing “Product Vision” document mean the intent in `01-Product-Specification-PRD.md`.
>
> **Hard constraint:** $0 recurring infrastructure cost. Do not introduce a paid service, trial tier, or credit-card-gated quota without explicit human sign-off recorded in the repository.
>
> **Backend order:** schema → repository → service → API route → tests.
>
> **Frontend order:** types/client → hooks → primitives → composite/feature components → pages → tests.

---

# 0. Global Definition of Done

- [ ] Every phase acceptance criterion passes before moving to the next phase.
- [ ] Backend `ruff check` passes with zero errors.
- [ ] Backend `mypy` passes with zero errors.
- [ ] Frontend `eslint` passes with zero errors.
- [ ] Frontend `tsc --noEmit` passes with zero errors.
- [ ] New/changed behavior has the required unit tests.
- [ ] New/changed backend behavior has integration tests where applicable.
- [ ] New/changed frontend behavior has component/integration/E2E tests where applicable.
- [ ] No secrets, API keys, tokens, credentials, or private provider data are committed.
- [ ] `.env` is git-ignored.
- [ ] `.env.example` is updated whenever configuration variables change.
- [ ] No phase introduces a paid-only dependency.
- [ ] No phase silently substitutes a paid service for a free-tier component.
- [ ] PostgreSQL remains the authoritative source of truth.
- [ ] The LLM never directly queries PostgreSQL.
- [ ] Every LLM database/data access path uses the validated tool/service layer.
- [ ] Every repository method receives an explicit authenticated `user_id`.
- [ ] Every private SQL/pgvector query is scoped server-side.
- [ ] AI mutations are never silently applied.
- [ ] AI mutations are never optimistic on the frontend.
- [ ] Every programmatically consumed LLM JSON output is Pydantic-validated.
- [ ] Invalid LLM structured output is retried only within the documented bound and then falls back deterministically.
- [ ] Private notes, reviews, and history never appear in plaintext in logs, Sentry, or `ai_interactions`.
- [ ] Every new per-user table has RLS in the same change that creates it.
- [ ] No production data is used in tests or staging.
- [ ] Provider calls are mocked/recorded in CI; CI never depends on live third-party metadata APIs.

---

# 1. Product Scope Checklist

## Product vision

- [ ] Implement the personal media database.
- [ ] Implement the intelligent Librarian.
- [ ] Implement the discovery engine.
- [ ] Unify movies, TV, books, music, podcasts, documentaries, and future media types in one Media Graph.
- [ ] Ground Librarian answers in the user's own library, ratings, notes, history, and taste profile.
- [ ] Support recommendations with concrete evidence/explanations.
- [ ] Support controlled AI actions such as rating, tagging, and collection creation.

## Product goals by maturity

### MVP

- [ ] Track movies.
- [ ] Track TV.
- [ ] Track books.
- [ ] Track music.
- [ ] Support manual metadata entry.
- [ ] Support API-assisted metadata entry.
- [ ] Support ratings.
- [ ] Support notes.
- [ ] Support collections.
- [ ] Support basic search.

### V1.5

- [ ] Implement hybrid lexical + vector search.
- [ ] Implement automatic tagging.
- [ ] Implement similar-item discovery.

### V2

- [ ] Implement RAG Librarian chat.
- [ ] Implement grounded recommendations.
- [ ] Implement persistent TasteProfile.

### V3

- [ ] Implement cross-media knowledge graph behavior.
- [ ] Implement AI-generated collections.
- [ ] Implement taste-evolution analytics.

### V4

- [ ] Implement Letterboxd import.
- [ ] Implement Goodreads import.
- [ ] Implement Spotify export import.
- [ ] Implement spoiler-aware chat.
- [ ] Implement privacy modes.

## Explicit non-goals

- [ ] Do not implement social following/sharing for V1.
- [ ] Do not build native mobile apps for V1.
- [ ] Build responsive web/PWA instead.
- [ ] Do not implement games/articles/courses as initial media types.

## Success metrics

- [ ] Time-to-first-library-item is <60 seconds through metadata search.
- [ ] >70% of natural-language queries satisfy the manual evaluation target.
- [ ] >90% of cross-media discovery answers are grounded with citations.
- [ ] Zero cross-tenant data leaks.

---

# 2. Accounts, Secrets, and External Services

Before cloud-dependent development, create/prepare the free accounts specified by `Implementation.md`.

- [ ] GitHub account/repository.
- [ ] Supabase account/project.
- [ ] Render account or Fly.io account.
- [ ] Vercel account.
- [ ] Upstash Redis account/database.
- [ ] TMDB account/API key.
- [ ] Spotify Developer account/app.
- [ ] Google AI Studio/Gemini API key.
- [ ] Groq account/API key.
- [ ] Google Cloud/Google Books API key if using the planned fallback.
- [ ] Sentry backend project.
- [ ] Sentry frontend project.
- [ ] Grafana Cloud free account.
- [ ] Better Stack free account if desired; built-in Render/Fly logs may be used initially.

## Backend `.env.example`

- [ ] `DATABASE_URL=`
- [ ] `SUPABASE_URL=`
- [ ] `SUPABASE_ANON_KEY=`
- [ ] `SUPABASE_SERVICE_ROLE_KEY=`
- [ ] `SUPABASE_JWT_JWKS_URL=`
- [ ] `UPSTASH_REDIS_URL=`
- [ ] `UPSTASH_REDIS_TOKEN=`
- [ ] `TMDB_API_KEY=`
- [ ] `SPOTIFY_CLIENT_ID=`
- [ ] `SPOTIFY_CLIENT_SECRET=`
- [ ] `GOOGLE_BOOKS_API_KEY=`
- [ ] `GEMINI_API_KEY=`
- [ ] `GROQ_API_KEY=`
- [ ] `SENTRY_DSN_BACKEND=`
- [ ] `JWT_SIGNING_AUDIENCE=`
- [ ] `ENV=local|staging|production`

## Frontend `.env.example`

- [ ] `NEXT_PUBLIC_SUPABASE_URL=`
- [ ] `NEXT_PUBLIC_SUPABASE_ANON_KEY=`
- [ ] `NEXT_PUBLIC_API_BASE_URL=`
- [ ] `NEXT_PUBLIC_SENTRY_DSN=`

## Secrets rules

- [ ] Never commit `.env`.
- [ ] Never put backend secrets in `NEXT_PUBLIC_*`.
- [ ] Never expose Supabase service-role credentials to browser code.
- [ ] Store production secrets only in encrypted provider environment stores.
- [ ] Use least-privilege provider credentials.
- [ ] Keep Spotify client-credentials read-only.
- [ ] Never log API keys.
- [ ] Never log JWTs.
- [ ] Never log private notes/reviews.
- [ ] Never put real production provider keys in CI.

---

# Phase 0 — Repository & Local Development Scaffolding

**Primary docs:** Infrastructure §3–4, Deployment/CI-CD §1, Frontend Architecture §1–2.

## Repository layout

- [ ] Create the monorepo root.
- [ ] Preserve `Docs/`.
- [ ] Preserve `Implementation.md`.
- [ ] Create `backend/`.
- [ ] Create `backend/app/main.py`.
- [ ] Create `backend/app/config.py`.
- [ ] Create `backend/app/db/session.py`.
- [ ] Create `backend/app/db/base.py`.
- [ ] Create `backend/app/models/`.
- [ ] Create `backend/app/schemas/`.
- [ ] Create `backend/app/repositories/`.
- [ ] Create `backend/app/services/media/`.
- [ ] Create `backend/app/services/search/`.
- [ ] Create `backend/app/services/ai/`.
- [ ] Create `backend/app/services/import_export/`.
- [ ] Create `backend/app/providers/`.
- [ ] Create `backend/app/routers/`.
- [ ] Create `backend/app/workers/`.
- [ ] Create `backend/app/core/`.
- [ ] Create `backend/app/tools/`.
- [ ] Create `backend/alembic/`.
- [ ] Create `backend/tests/unit/`.
- [ ] Create `backend/tests/integration/`.
- [ ] Create `backend/tests/fixtures/`.
- [ ] Create `backend/pyproject.toml`.
- [ ] Create `backend/Dockerfile`.
- [ ] Create `backend/render.yaml` or `backend/fly.toml`.
- [ ] Create `frontend/app/`.
- [ ] Create `frontend/components/`.
- [ ] Create `frontend/lib/api-client/`.
- [ ] Create `frontend/lib/hooks/`.
- [ ] Create `frontend/lib/stores/`.
- [ ] Create `frontend/lib/utils/`.
- [ ] Create `frontend/tests/`.
- [ ] Create `frontend/package.json`.
- [ ] Create `frontend/vercel.json`.
- [ ] Create `.github/workflows/`.
- [ ] Create `docker-compose.yml`.
- [ ] Create root `.env.example`.

## Git

- [ ] Initialize Git.
- [ ] Create `main`.
- [ ] Create `develop`.
- [ ] Push scaffold.
- [ ] Configure `main` branch protection.
- [ ] Require PRs for `main`.
- [ ] Require CI success before merge.

## Backend dependencies

- [ ] FastAPI.
- [ ] Python 3.11+.
- [ ] SQLAlchemy async.
- [ ] asyncpg.
- [ ] Alembic.
- [ ] Pydantic v2.
- [ ] pydantic-settings.
- [ ] Dramatiq.
- [ ] structlog.
- [ ] sentry-sdk.
- [ ] slowapi.
- [ ] pytest.
- [ ] pytest-asyncio.
- [ ] httpx AsyncClient.
- [ ] respx/vcrpy.
- [ ] factory_boy/polyfactory.
- [ ] pip-audit.
- [ ] Locust.

## Frontend dependencies

- [ ] Next.js 14+.
- [ ] TypeScript.
- [ ] Tailwind CSS.
- [ ] TanStack Query.
- [ ] Zustand.
- [ ] shadcn/ui.
- [ ] lucide-react.
- [ ] Recharts.
- [ ] Vitest.
- [ ] React Testing Library.
- [ ] MSW.
- [ ] Storybook.
- [ ] Playwright.
- [ ] @axe-core/react.
- [ ] @axe-core/playwright.
- [ ] eslint-plugin-jsx-a11y.
- [ ] openapi-typescript.
- [ ] openapi-fetch.
- [ ] @sentry/nextjs.

## Local Docker

- [ ] Configure `postgres` using `pgvector/pgvector:pg15`.
- [ ] Configure `redis` using `redis:7-alpine`.
- [ ] Configure API service.
- [ ] Configure Dramatiq worker service.
- [ ] Configure Next.js web service.
- [ ] Ensure API depends on Postgres and Redis.
- [ ] Ensure worker depends on Postgres and Redis.
- [ ] Ensure local development has zero cloud dependency.
- [ ] Ensure `/healthz` exists and returns `{"status":"ok"}`.
- [ ] Ensure frontend home page renders without console errors.

## Phase 0 acceptance

- [ ] Clean clone + `.env` + `docker compose up` works.
- [ ] Postgres boots.
- [ ] Redis boots.
- [ ] FastAPI boots.
- [ ] Worker boots.
- [ ] Next.js boots.
- [ ] `GET /healthz` returns HTTP 200.
- [ ] Home page renders.
- [ ] No secrets are present in Git history.

---

# Phase 1 — Database Schema & Row-Level Security

**Primary docs:** Database Design, ADR-001/002/005/007, Security §3–4.

## PostgreSQL extensions

- [ ] Enable `vector`.
- [ ] Enable `pg_trgm`.
- [ ] Enable `uuid-ossp`.

## Global/catalog tables

- [ ] Create `users`.
- [ ] Create `media_items`.
- [ ] Create `media_types`.
- [ ] Create `people`.
- [ ] Create `genres`.
- [ ] Create `themes`.
- [ ] Create `media_people`.
- [ ] Create `media_genres`.
- [ ] Create `media_relationships`.
- [ ] Create `external_sources`.
- [ ] Create `external_identifiers`.
- [ ] Create public/global embedding rows.

## Per-user tables

- [ ] Create `user_media`.
- [ ] Create `user_ratings`.
- [ ] Create `user_reviews`.
- [ ] Create `user_notes`.
- [ ] Create `user_tags`.
- [ ] Create `collections`.
- [ ] Create `collection_items`.
- [ ] Create `consumption_events`.
- [ ] Create `watch_history`.
- [ ] Create `reading_progress`.
- [ ] Create `listening_history`.
- [ ] Create `embeddings`.
- [ ] Create `ai_interactions`.
- [ ] Create `recommendations`.
- [ ] Create `taste_profiles`.
- [ ] Create `feature_flags`.

## MediaItem schema

- [ ] Use UUID primary key with `uuid_generate_v4()`.
- [ ] Add `media_type`.
- [ ] Add `canonical_title`.
- [ ] Add `alternative_titles`.
- [ ] Add `description`.
- [ ] Add `release_date`.
- [ ] Add `release_year_raw`.
- [ ] Add `runtime_minutes`.
- [ ] Add `metadata_version`.
- [ ] Add `created_at`.
- [ ] Add `updated_at`.
- [ ] Keep type-specific attributes in JSONB/typed application models rather than creating independent core tables per media type.

## UserMedia schema

- [ ] Add UUID primary key.
- [ ] Add `user_id`.
- [ ] Add `media_id`.
- [ ] Add status.
- [ ] Add favorite.
- [ ] Add started/completed timestamps.
- [ ] Add timestamps.
- [ ] Enforce unique `(user_id, media_id)`.

## Embeddings

- [ ] Use nullable `user_id`.
- [ ] Use `media_id`.
- [ ] Use `embedding_type`.
- [ ] Use `vector(768)`.
- [ ] Use JSONB metadata.
- [ ] Add timestamps.
- [ ] Model `metadata`.
- [ ] Model `semantic_summary`.
- [ ] Model `user_interaction`.
- [ ] Model `collection`.
- [ ] Keep public embedding types global.
- [ ] Keep private embedding types user-scoped.

## Relationships

- [ ] Add source media ID.
- [ ] Add target media ID.
- [ ] Add relationship type.
- [ ] Add confidence.
- [ ] Add timestamp.
- [ ] Support `directed_by`.
- [ ] Support `starring`.
- [ ] Support `based_on`.
- [ ] Support `belongs_to_franchise`.
- [ ] Support `similar_to`.
- [ ] Support `soundtrack_by`.
- [ ] Support `shares_theme`.
- [ ] Support `written_by`.
- [ ] Support `belongs_to_series`.
- [ ] Support `adapted_into`.
- [ ] Support `created_by`.
- [ ] Support `contains`.
- [ ] Support `genre`.

## External identifiers/provenance

- [ ] Store provider.
- [ ] Store external ID.
- [ ] Store raw payload/provenance.
- [ ] Store retrieval timestamp.
- [ ] Enforce unique `(provider, external_id)`.

## Indexes

- [ ] Create `idx_media_items_title_trgm`.
- [ ] Create `idx_media_items_fts`.
- [ ] Create `idx_user_media_user`.
- [ ] Create `idx_embeddings_ivfflat`.
- [ ] Set IVFFlat `lists = 100`.
- [ ] Create `idx_embeddings_user`.
- [ ] Create `idx_relationships_source`.

## RLS

- [ ] Enable RLS on every per-user table.
- [ ] Apply `user_id = auth.uid()` isolation policies.
- [ ] Apply `user_id is null OR user_id = auth.uid()` for embeddings.
- [ ] Keep shared catalog readable to authenticated users.
- [ ] Prevent direct client writes to shared catalog.
- [ ] Route shared catalog writes through service layer.
- [ ] Ensure public/global embeddings remain readable but not client-writable.

## Migrations

- [ ] Create initial schema migration.
- [ ] Create RLS migration.
- [ ] Create media-type seed migration.
- [ ] Use additive-first migrations.
- [ ] Make migrations backward-compatible for one release.

## Seed media types

- [ ] `movie`
- [ ] `tv_series`
- [ ] `tv_season`
- [ ] `tv_episode`
- [ ] `documentary`
- [ ] `anime`
- [ ] `book`
- [ ] `comic`
- [ ] `manga`
- [ ] `audiobook`
- [ ] `artist`
- [ ] `album`
- [ ] `track`
- [ ] `ep`
- [ ] `playlist`
- [ ] `podcast`
- [ ] `podcast_episode`

## ORM

- [ ] Create SQLAlchemy ORM model for every table.
- [ ] Ensure ORM matches schema 1:1.
- [ ] Add relationships/FKs correctly.
- [ ] Add timestamp defaults/updates.
- [ ] Add cascade behavior for per-user data.

## Tenant tests

- [ ] Create two seeded users.
- [ ] Verify user A cannot read user B's rows through application queries.
- [ ] Verify database RLS blocks cross-tenant access even if an application `WHERE` clause is omitted.
- [ ] Add CI check that every per-user table has RLS.
- [ ] Verify 768-dim vector insertion.
- [ ] Verify cosine pgvector query.
- [ ] Verify IVFFlat index exists.

## Backups

- [ ] Configure/verify Supabase daily backup expectation.
- [ ] Implement weekly encrypted `pg_dump` GitHub Action secondary backup.
- [ ] Keep backup destination private.
- [ ] Document restore procedure.

---

# Phase 2 — Backend Core: Config, Auth, Repositories

**Primary docs:** LLD §4, Security §2–3, API §1.

## Configuration

- [ ] Implement typed Pydantic settings.
- [ ] Load every backend `.env` variable.
- [ ] Fail fast on required missing configuration outside local development.
- [ ] Support local/staging/production environments.

## Authentication

- [ ] Implement Supabase JWT validation.
- [ ] Fetch Supabase JWKS.
- [ ] Cache JWKS.
- [ ] Validate signature.
- [ ] Validate expiry.
- [ ] Validate audience.
- [ ] Extract `user_id`.
- [ ] Extract role.
- [ ] Support `user`.
- [ ] Support `admin`.
- [ ] Support `moderator`.
- [ ] Support `service`.
- [ ] Keep service role worker-only.
- [ ] Reject invalid/missing JWT with 401.
- [ ] Do not implement a separate password/auth service.

## Authorization/data access

- [ ] Require authenticated `user_id` context for every repository method.
- [ ] Never trust client-supplied user scope.
- [ ] Never trust LLM-supplied user scope.
- [ ] Inject scope server-side.
- [ ] Ensure shared/private reads use correct global/private conditions.

## Repository interfaces

- [ ] Implement `MediaRepository`.
- [ ] Implement `EmbeddingRepository`.
- [ ] Implement `UserMediaRepository`.
- [ ] Implement `CollectionRepository`.
- [ ] Implement `RelationshipRepository`.
- [ ] Implement `ExternalIdentifierRepository`.
- [ ] Implement `AIInteractionRepository`.
- [ ] Implement `TasteProfileRepository`.
- [ ] Use `Protocol` interfaces.
- [ ] Keep domain services independent of concrete Postgres drivers.

## Concrete repositories

- [ ] Implement Postgres media repository.
- [ ] Implement Postgres pgvector repository.
- [ ] Implement user-media repository.
- [ ] Implement collection repository.
- [ ] Implement relationship repository.
- [ ] Implement external-identifier repository.
- [ ] Implement AI interaction repository.
- [ ] Implement taste-profile repository.
- [ ] Give every method explicit `user_id`.
- [ ] Scope private queries.
- [ ] Scope pgvector queries.
- [ ] Never expose raw DB connection to AI tools.

## Rate limiting

- [ ] Implement slowapi.
- [ ] Back rate limiting with Upstash Redis.
- [ ] Default standard limit: 100 requests/minute/user.
- [ ] AI limit: 20 requests/minute/user.
- [ ] Return 429 on limit breach.
- [ ] Return `Retry-After`.

## Errors

- [ ] Implement RFC7807 error shape.
- [ ] Ensure errors contain `type`.
- [ ] Ensure errors contain `title`.
- [ ] Ensure errors contain `status`.
- [ ] Ensure errors contain `detail`.
- [ ] Register FastAPI exception handlers.

## Tests

- [ ] JWT valid-token test.
- [ ] JWT expired-token test.
- [ ] JWT malformed-token test.
- [ ] JWT wrong-audience test.
- [ ] Missing-auth test.
- [ ] Rate-limit boundary test.
- [ ] 429 response test.
- [ ] `Retry-After` test.
- [ ] Repository tenant-isolation tests.
- [ ] AST/grep/static-analysis rule for explicit `user_id` repository scope.

---

# Phase 3 — Metadata Providers, Normalization, Entity Resolution

**Primary docs:** LLD §1–3, SRS FR-1, Testing Strategy §3.

## Provider abstraction

- [ ] Create `MetadataProvider` ABC.
- [ ] Implement `search(query)`.
- [ ] Implement `get_item(external_id)`.
- [ ] Implement `get_related(external_id)`.

## Providers

- [ ] Implement `TMDBProvider` for movies/TV.
- [ ] Implement `OpenLibraryProvider` for books.
- [ ] Implement `SpotifyProvider` for music.
- [ ] Implement `MusicBrainzProvider` for music fallback.
- [ ] Implement `GoogleBooksProvider` for books fallback.

## Provenance

- [ ] Store raw provider payload in `external_sources`.
- [ ] Store external identifiers.
- [ ] Preserve source/provider information.
- [ ] Preserve retrieval timestamp.
- [ ] Never discard raw source payload needed for provenance.

## Normalization

- [ ] Implement `FieldMapper[provider][media_type]`.
- [ ] Keep field mappings as data tables, not scattered conditional logic.
- [ ] Map title.
- [ ] Map release date/year.
- [ ] Map creators.
- [ ] Map genres.
- [ ] Map provider-specific metadata.
- [ ] Normalize provider-native fields into canonical `MediaItem`.
- [ ] Preserve imprecise release-year data in `release_year_raw`.
- [ ] Implement source-priority rules.
- [ ] TMDB wins movie runtime.
- [ ] Open Library wins book first-publish-year.
- [ ] Manual overrides always win.

## Entity resolution

- [ ] Implement exact external-ID match.
- [ ] Support TMDB IDs.
- [ ] Support ISBN.
- [ ] Support Spotify IDs.
- [ ] Merge exact external-ID duplicates.
- [ ] Implement exact normalized title + creator + year matching.
- [ ] Implement trigram fuzzy matching with `pg_trgm`.
- [ ] Require same year ±1 for fuzzy candidate flagging.
- [ ] Do not auto-merge fuzzy candidates.
- [ ] Detect multiple ambiguous candidates.
- [ ] Implement LLM-assisted disambiguation.
- [ ] Validate disambiguation response with Pydantic.
- [ ] Support `match_id`.
- [ ] Support `confidence`.
- [ ] Support `new_entity`.
- [ ] Queue confidence <0.85 for manual confirmation.
- [ ] Surface ambiguous matches to import reconciliation UI.

## Provider rate limits

- [ ] Implement reusable provider rate-limiter abstraction.
- [ ] Implement MusicBrainz token bucket.
- [ ] Enforce hard 1 request/second for MusicBrainz.
- [ ] Route all MusicBrainz calls through the limiter.

## Fixtures

- [ ] Record TMDB fixtures.
- [ ] Record Open Library fixtures.
- [ ] Record Spotify fixtures.
- [ ] Record MusicBrainz fixtures.
- [ ] Record Google Books fixtures.
- [ ] Ensure CI uses recorded fixtures only.
- [ ] Block live provider network calls in pytest/CI.

## Tests

- [ ] TMDB search fixture test.
- [ ] TMDB get-item fixture test.
- [ ] Canonical field mapping test.
- [ ] Duplicate import by external ID test.
- [ ] Exact normalized-title matching test.
- [ ] Fuzzy-match candidate test.
- [ ] Ambiguous LLM-resolution test.
- [ ] <0.85 manual-confirmation test.
- [ ] No-live-network CI test.

---

# Phase 4 — Media Catalog & Library API

**Primary docs:** API §2–4, SRS FR-1–3, UI/UX §2.2–2.3.

## Media Catalog API

- [ ] `POST /v1/media/search`.
- [ ] Search external providers + local catalog.
- [ ] `GET /v1/media/{id}`.
- [ ] Return canonical MediaItem detail.
- [ ] Return related graph edges.
- [ ] `POST /v1/media/import`.
- [ ] Return HTTP 202.
- [ ] Return job ID.
- [ ] `GET /v1/media/import/{job_id}`.
- [ ] Return import job state.

## Library API

- [ ] `POST /v1/library/items`.
- [ ] `GET /v1/library`.
- [ ] `PATCH /v1/library/{id}`.
- [ ] `DELETE /v1/library/{id}`.
- [ ] `POST /v1/library/{id}/rating`.
- [ ] `POST /v1/library/{id}/notes`.
- [ ] `POST /v1/library/{id}/tags`.
- [ ] Support status.
- [ ] Support favorite.
- [ ] Support progress.
- [ ] Support rating 1–10.
- [ ] Support reviews.
- [ ] Support private notes.
- [ ] Support custom tags.
- [ ] Support type-specific consumption progress.
- [ ] Support watched boolean.
- [ ] Support played boolean.
- [ ] Support page number.
- [ ] Support season/episode progress.
- [ ] Support statuses: `WANT_TO_CONSUME`, `IN_PROGRESS`, `COMPLETED`, `ABANDONED`, `PAUSED`, `REWATCHING/REREADING`.

## Collections API

- [ ] `GET /v1/collections`.
- [ ] `POST /v1/collections`.
- [ ] `POST /v1/collections/{id}/items`.
- [ ] `DELETE /v1/collections/{id}/items/{media_id}`.
- [ ] `POST /v1/collections/ai-generate`.
- [ ] Return preview only from AI generation.
- [ ] `POST /v1/collections/{id}/confirm`.
- [ ] Never persist AI-generated collection before explicit confirmation.

## Pagination

- [ ] Use cursor pagination.
- [ ] Default limit 20.
- [ ] Max limit 100.
- [ ] Support `?cursor=&limit=`.

## OpenAPI

- [ ] Ensure all endpoints are accurately represented.
- [ ] Ensure FastAPI `/docs` is complete.
- [ ] Treat generated OpenAPI as frontend contract.

## Tests

- [ ] Integration test every Media Catalog endpoint.
- [ ] Integration test every Library endpoint.
- [ ] Integration test every Collections endpoint.
- [ ] Test authentication.
- [ ] Test authorization.
- [ ] Test pagination.
- [ ] Test AI collection preview does not persist.
- [ ] Test confirmation persists only after explicit confirm.

---

# Phase 5 — Hybrid Search

**Primary docs:** HLD §5/7, LLD §5, API §5, SRS FR-4, ADR-004.

## Search models

- [ ] Implement `SearchPlan`.
- [ ] Add `semantic_query`.
- [ ] Add `media_types`.
- [ ] Add `filters`.
- [ ] Add `intent`.
- [ ] Support intents: factual, recommendation, library_search, analytical, conversational.
- [ ] Implement `SearchFilters`.
- [ ] Add `runtime_max`.
- [ ] Add `year_min`.
- [ ] Add `year_max`.
- [ ] Add `mood_exclude`.
- [ ] Add `user_status_exclude`.
- [ ] Validate all models with Pydantic.

## Lexical search

- [ ] Use Postgres FTS.
- [ ] Use `idx_media_items_fts`.
- [ ] Search canonical title.
- [ ] Search description.
- [ ] Ensure exact title matches can dominate ranking.

## Vector search

- [ ] Use pgvector cosine similarity.
- [ ] Use IVFFlat index.
- [ ] Use 768-dim vectors.
- [ ] Always inject authenticated `user_id` scope server-side.
- [ ] Include public/global embeddings.
- [ ] Include only current user's private embeddings.
- [ ] Never accept client/LLM scope as authoritative.

## Structured filters

- [ ] Runtime filter.
- [ ] Minimum year.
- [ ] Maximum year.
- [ ] Mood exclusions.
- [ ] User status exclusions.
- [ ] Genre filters.
- [ ] Media-type filters.
- [ ] Status filters.

## Graph traversal

- [ ] Implement recursive CTE traversal.
- [ ] Traverse `media_relationships`.
- [ ] Support cross-media queries.
- [ ] Support example: movies based on books rated highly.
- [ ] Preserve relationship type.
- [ ] Preserve confidence.

## Rank fusion

- [ ] Semantic weight = 40%.
- [ ] Lexical weight = 30%.
- [ ] Metadata weight = 20%.
- [ ] Personalization weight = 10%.
- [ ] Implement deterministic weighting function.
- [ ] Ensure exact title matches rank first for “Dune”.

## Natural-language search

- [ ] `POST /v1/search`.
- [ ] `POST /v1/search/natural`.
- [ ] Parse free text into SearchPlan via LLM structured output.
- [ ] Validate with Pydantic.
- [ ] Retry malformed SearchPlan at most 2 times.
- [ ] Fall back to lexical-only search after retry exhaustion.
- [ ] Never let malformed LLM JSON crash the request.
- [ ] Never let LLM directly query DB.

## Degradation

- [ ] If vector search unavailable, use lexical + structured search.
- [ ] If LLM unavailable, use deterministic/non-AI hybrid search.

## Tests

- [ ] Dune exact-match ranking test.
- [ ] SearchPlan valid-output test.
- [ ] SearchPlan malformed-output test.
- [ ] Retry-count test.
- [ ] Lexical-only fallback test.
- [ ] Vector tenant-isolation test.
- [ ] Structured filter test.
- [ ] Graph traversal test.
- [ ] Rank fusion weighting test.
- [ ] Provider outage/degradation test.

---

# Phase 6 — LLM Provider Abstraction & Embeddings

**Primary docs:** LLD §8–9, ADR-006, Infrastructure §2.

## LLMProvider

- [ ] Create `LLMProvider` ABC.
- [ ] Implement `generate`.
- [ ] Implement `embed`.
- [ ] Implement `structured_output`.

## Providers

- [ ] Implement `GeminiProvider` as primary.
- [ ] Implement `GroqProvider` as fallback.
- [ ] Implement optional `LocalOllamaProvider`.
- [ ] Ensure provider abstraction prevents vendor lock-in.
- [ ] Keep prompts portable where practical.

## Provider router

- [ ] Implement configurable provider priority.
- [ ] Detect HTTP 429/rate-limit failures.
- [ ] Fall back to next provider on 429.
- [ ] Log provider failover without logging secrets/private content.
- [ ] Preserve caller/provider abstraction.

## Embeddings

- [ ] Generate `metadata` embeddings.
- [ ] Generate `semantic_summary` embeddings.
- [ ] Generate `user_interaction` embeddings.
- [ ] Generate `collection` embeddings.
- [ ] Use `(media_id, user_id, embedding_type)` logical key.
- [ ] Keep public embeddings user_id-null.
- [ ] Keep private embeddings user-scoped.
- [ ] Enforce exactly 768 dimensions.

## Embedding fallback

- [ ] Implement Gemini embedding path.
- [ ] Implement self-hosted `sentence-transformers` fallback.
- [ ] Run fallback on worker CPU.
- [ ] Verify actual fallback model output dimension.
- [ ] If necessary, add a projection to exactly 768.
- [ ] Do not change database vector dimension as a shortcut.

## Integration

- [ ] Replace Phase 3 fake LLM with real abstraction.
- [ ] Use structured output for entity resolution.
- [ ] Keep structured outputs Pydantic-validated.

## Tests

- [ ] Gemini→Groq 429 failover test.
- [ ] 768-dim Gemini embedding test.
- [ ] 768-dim local embedding test.
- [ ] Runtime dimension assertion.
- [ ] Structured output SearchPlan round-trip.
- [ ] Structured output entity-resolution round-trip.

---

# Phase 7 — LLM Tool-Calling Layer

**Primary docs:** LLD §7, ADR-003/009, Security §3/7, SRS FR-5.2.

## Tools

- [ ] `search_media`.
- [ ] `get_media`.
- [ ] `search_library`.
- [ ] `create_collection`.
- [ ] `add_to_collection`.
- [ ] `rate_media`.
- [ ] `add_note`.
- [ ] `get_user_statistics`.
- [ ] `recommend_media`.

## Tool schemas

- [ ] Define Pydantic argument schema for every tool.
- [ ] Reject invalid arguments.
- [ ] Validate every tool call before execution.

## Execution boundary

- [ ] LLM proposes tool call.
- [ ] Pydantic validates arguments.
- [ ] Server re-verifies resource ownership.
- [ ] Repository executes.
- [ ] Structured result is returned to LLM.
- [ ] Never allow raw SQL.
- [ ] Never allow direct DB connection.
- [ ] Never allow model-generated SQL.
- [ ] Never bypass repository layer.

## Mutations

- [ ] Mark non-explicit mutation proposals as `pending_confirmation`.
- [ ] Never auto-execute.
- [ ] Do not optimistically mutate frontend state.
- [ ] Share pending-confirmation convention with AI confirmation endpoint.

## Security tests

- [ ] Tool valid-argument tests.
- [ ] Tool invalid-argument tests.
- [ ] Cross-tenant resource tests.
- [ ] Test LLM proposing another user's media.
- [ ] Test LLM proposing another user's collection.
- [ ] Verify authorization rejects both.
- [ ] Add CI grep/static check against raw SQL in tools.

---

# Phase 8 — RAG Pipeline & Librarian API

**Primary docs:** LLD §6/11, API §6, Security §7, SRS FR-5, UI/UX §2.5.

## RAG pipeline

- [ ] Classify query intent.
- [ ] Rewrite/expand query with structured LLM output.
- [ ] Extract SearchPlan.
- [ ] Retrieve hybrid top-K ≈30.
- [ ] Apply spoiler filtering.
- [ ] Rerank candidates.
- [ ] Deduplicate by `media_id`.
- [ ] Compress to top 8–12 chunks.
- [ ] Respect token budget.
- [ ] Build final prompt.
- [ ] Map citations to concrete chunk IDs/media IDs.
- [ ] Call LLM.
- [ ] Parse `answer`.
- [ ] Parse `sources[]`.
- [ ] Include `actions[]`.
- [ ] Include `conversation_id`.

## Reranking

- [ ] Use recency.
- [ ] Use rating.
- [ ] Use semantic score.
- [ ] Blend these deterministically.
- [ ] Do not require a paid cross-encoder.

## Spoiler safety

- [ ] Add `contains_ending` metadata to relevant chunks.
- [ ] Support `spoiler_free`.
- [ ] Support `light`.
- [ ] Support `full`.
- [ ] Exclude `contains_ending` chunks unless `spoiler_level == full`.
- [ ] Test spoiler-sensitive questions.

## Privacy modes

- [ ] Implement per-user `ai_access_flags`.
- [ ] Support library access toggle.
- [ ] Support ratings access toggle.
- [ ] Support collections access toggle.
- [ ] Support notes access toggle.
- [ ] Support private-notes access toggle.
- [ ] Support listening-history access toggle.
- [ ] Enforce flags inside context construction.
- [ ] Do not rely solely on prompt instructions.
- [ ] Test disabled private notes never reach model context.

## Prompt injection containment

- [ ] Treat provider content as data.
- [ ] Treat user notes as data.
- [ ] Explicitly instruct model to ignore instructions embedded in retrieved data.
- [ ] Keep tool authorization independent of model instructions.
- [ ] Never let retrieved content elevate privileges.
- [ ] Never execute arbitrary retrieved instructions.

## API

- [ ] `POST /v1/ai/chat`.
- [ ] Support streaming.
- [ ] Support `message`.
- [ ] Support optional `conversation_id`.
- [ ] Support optional `spoiler_level`.
- [ ] Return `answer`.
- [ ] Return `sources[]`.
- [ ] Return `actions[]`.
- [ ] Return `conversation_id`.
- [ ] `POST /v1/ai/actions/{action}/confirm`.
- [ ] `GET /v1/ai/conversations/{id}`.

## AI interactions

- [ ] Log query safely.
- [ ] Log retrieved document IDs.
- [ ] Log model.
- [ ] Log prompt version.
- [ ] Log latency.
- [ ] Log tokens in/out.
- [ ] Log cost estimate.
- [ ] Log user feedback.
- [ ] Scrub private notes.
- [ ] Scrub private reviews.
- [ ] Never log sensitive plaintext.

## Collections integration

- [ ] Remove Phase 4 AI stub.
- [ ] Route `/v1/collections/ai-generate` through real Librarian pipeline.
- [ ] Keep preview-before-confirmation semantics.

## Tests

- [ ] Spoiler filter test.
- [ ] Privacy-context exclusion test.
- [ ] Prompt-injection containment test.
- [ ] Source attribution test.
- [ ] AI response schema test.
- [ ] Streaming test.
- [ ] Golden query set with mocked LLM.
- [ ] Periodic real free-tier quality regression.
- [ ] AI interaction PII-scrubbing test.
- [ ] AI action confirmation test.

---

# Phase 9 — Background Jobs, Imports & Exports

**Primary docs:** LLD §10, SRS FR-7/8, Infrastructure §2.

## Dramatiq

- [ ] Configure Dramatiq.
- [ ] Configure Upstash Redis broker.
- [ ] Verify local Redis worker operation.
- [ ] Verify real Upstash operation.

## Actors

- [ ] Implement `import_media`.
- [ ] Queue `metadata_import`.
- [ ] Set `max_retries=5`.
- [ ] Implement `enrich_media`.
- [ ] Queue `enrichment`.
- [ ] Implement `generate_embeddings`.
- [ ] Queue `embedding`.
- [ ] Implement `recompute_taste_profile`.
- [ ] Queue `taste_profile`.
- [ ] Schedule taste-profile job daily.

## Import worker

- [ ] Use Phase 3 provider adapters.
- [ ] Use Phase 3 entity resolution.
- [ ] Never block API response while importing.
- [ ] Support retry.
- [ ] Support dead-letter behavior after repeated failure.
- [ ] Ensure `/v1/media/import` returns 202 immediately.

## Enrichment

- [ ] Generate tags.
- [ ] Generate themes.
- [ ] Generate mood.
- [ ] Generate semantic summary.
- [ ] Generate semantic-summary embedding.
- [ ] Tag plot-resolution chunks as `contains_ending`.

## Embedding jobs

- [ ] Generate all four embedding types.
- [ ] Ensure public/private scope is correct.
- [ ] Enforce 768 dimensions.

## Taste profile

- [ ] Compute per-user profile.
- [ ] Compute genre affinity.
- [ ] Compute theme affinity.
- [ ] Compute style affinity.
- [ ] Compute dislikes.
- [ ] Use ratings >=7 as positive evidence.
- [ ] Use ratings <=3 as negative evidence.
- [ ] Apply recency decay.
- [ ] Persist per user/time window.
- [ ] Document exact weighting in code comments.
- [ ] Unit-test expected output for fixed history.
- [ ] Support taste evolution windows.

## Import formats

- [ ] CSV.
- [ ] JSON.
- [ ] Letterboxd export.
- [ ] Goodreads export.
- [ ] Spotify playlist export.
- [ ] Parse source-specific fields.
- [ ] Reuse entity resolution.
- [ ] Classify matches.
- [ ] Classify new items.
- [ ] Classify ambiguous items.
- [ ] Generate reconciliation preview.
- [ ] Do not commit before review.
- [ ] Commit exactly reviewed decisions.
- [ ] Prevent duplicate catalog rows.

## Import API

- [ ] `POST /v1/import`.
- [ ] Return preview.
- [ ] `GET /v1/import/{id}`.
- [ ] Return job/reconciliation status.
- [ ] `POST /v1/import/{id}/commit`.
- [ ] Enforce ownership of import job.

## Export

- [ ] `GET /v1/export`.
- [ ] Export all user-owned data as JSON.
- [ ] Include library.
- [ ] Include ratings.
- [ ] Include reviews.
- [ ] Include notes.
- [ ] Include tags.
- [ ] Include collections.
- [ ] Include consumption data.
- [ ] Include relevant history.
- [ ] Ensure no other user's data is exported.
- [ ] Ensure account deletion cascades all per-user data.

## Tests

- [ ] 202 async import test.
- [ ] Import polling test.
- [ ] Taste-profile deterministic test.
- [ ] CSV reconciliation test.
- [ ] Import commit exactness test.
- [ ] Duplicate prevention test.
- [ ] Export completeness test.
- [ ] Account deletion cascade test.

---

# Phase 10 — Security Hardening

**Primary docs:** Security Design all, ADR-003, ADR-009.

## Tenant isolation

- [ ] Build comprehensive two-user fixture.
- [ ] Test every per-user endpoint.
- [ ] Test user media isolation.
- [ ] Test ratings isolation.
- [ ] Test reviews isolation.
- [ ] Test notes isolation.
- [ ] Test tags isolation.
- [ ] Test collections isolation.
- [ ] Test history isolation.
- [ ] Test embeddings isolation.
- [ ] Test AI interaction isolation.
- [ ] Test recommendations isolation.
- [ ] Test taste profile isolation.
- [ ] Test AI chat context isolation.
- [ ] Test cross-user tool calls.
- [ ] Test cross-user vector retrieval.

## Static-analysis security gate

- [ ] Verify every repository method has explicit `user_id`.
- [ ] Verify every endpoint ultimately uses scoped repository access.
- [ ] Create deliberately broken unscoped test route.
- [ ] Confirm CI catches it.
- [ ] Fix it.
- [ ] Confirm CI passes.

## Secrets/logging audit

- [ ] Search source for secrets.
- [ ] Search logs for tokens.
- [ ] Search Sentry breadcrumbs for secrets.
- [ ] Search `ai_interactions` for private plaintext.
- [ ] Search structured logs for notes/reviews.
- [ ] Verify provider keys are never emitted.

## Storage security

- [ ] Use Supabase Storage for cover images/import files.
- [ ] Use per-user signed URLs.
- [ ] Restrict bucket policies.
- [ ] Test cross-user object access.
- [ ] Ensure no public bucket accidentally exposes private import files.

## Transport

- [ ] Verify TLS end-to-end.
- [ ] Never store passwords locally.
- [ ] Delegate authentication to Supabase Auth/OAuth.

## Dependency security

- [ ] Run `pip-audit`.
- [ ] Run `npm audit`.
- [ ] Enable Dependabot.
- [ ] Review dependency update PRs.

## Acceptance

- [ ] Zero cross-tenant leaks.
- [ ] CI catches unscoped queries.
- [ ] AI cannot bypass authorization.
- [ ] Private data never appears in logs.

---

# Phase 11 — Observability & Operations

**Primary docs:** Observability & Operations all.

## Structured logging

- [ ] Use structlog.
- [ ] Emit JSON.
- [ ] Add `request_id`.
- [ ] Add `conversation_id` for AI requests.
- [ ] Propagate correlation IDs end-to-end.
- [ ] Support Render/Fly built-in logs.
- [ ] Optionally forward to Better Stack.

## Sentry

- [ ] Integrate backend Sentry.
- [ ] Configure free Developer tier.
- [ ] Configure error alerts.
- [ ] Avoid private content in Sentry.
- [ ] Plan frontend Sentry integration for Phase 21.

## Metrics

- [ ] Install `prometheus-fastapi-instrumentator`.
- [ ] Expose `/metrics`.
- [ ] Track p50 latency.
- [ ] Track p95 latency.
- [ ] Track p99 latency.
- [ ] Track error rate by route.
- [ ] Track DB query latency.
- [ ] Track Redis cache hit ratio.
- [ ] Track queue depth.
- [ ] Track job processing latency.
- [ ] Track provider call latency.
- [ ] Track provider errors.
- [ ] Track AI retrieval count.
- [ ] Track average relevance.
- [ ] Track LLM error rate.
- [ ] Track LLM rate-limit rate.
- [ ] Track user feedback ratio.

## Grafana

- [ ] Connect Grafana Cloud free tier.
- [ ] Build API dashboard.
- [ ] Build queue dashboard.
- [ ] Build provider dashboard.
- [ ] Build AI/RAG dashboard.
- [ ] Build free-tier quota dashboard.

## Privacy-aware logging

- [ ] Implement log-scrubbing middleware.
- [ ] Redact private notes.
- [ ] Redact private reviews.
- [ ] Redact sensitive fields.
- [ ] Unit-test scrubbing.

## Alerting

- [ ] Sentry email/Slack alerts.
- [ ] Grafana p95 latency alert.
- [ ] Grafana queue-depth alert.
- [ ] Grafana LLM 429 alert.
- [ ] GitHub Actions scheduled synthetic `/healthz`.
- [ ] GitHub Actions scheduled AI smoke query.
- [ ] Open GitHub Issue automatically on synthetic failure.

## Retention

- [ ] Retain `ai_interactions` for 90 days by default.
- [ ] Aggregate older records into anonymized metrics.
- [ ] Purge old raw records.
- [ ] Schedule purge/aggregation as Dramatiq periodic actor.
- [ ] Keep retention configurable.

---

# Phase 12 — Backend Testing Completion

**Primary docs:** Testing Strategy all.

## Unit tests

- [ ] Provider field mappers.
- [ ] Entity-resolution scoring.
- [ ] SearchPlan validation.
- [ ] SearchPlan malformed-output behavior.
- [ ] Rank fusion.
- [ ] Spoiler filtering.
- [ ] TasteProfile math.
- [ ] Provider rate limiting.
- [ ] Repository security behavior.
- [ ] Tool schemas.
- [ ] Privacy context filtering.

## Integration tests

- [ ] API → repository → ephemeral Postgres.
- [ ] pgvector-enabled Postgres.
- [ ] Provider adapters against fixtures.
- [ ] RLS suite.
- [ ] Tenant isolation suite.
- [ ] Background job harness.
- [ ] Redis/Dramatiq behavior.
- [ ] AI interaction persistence.
- [ ] Import/reconciliation pipeline.

## AI testing

- [ ] Create golden query set.
- [ ] Run deterministic tests with mocked LLM.
- [ ] Assert prompt/context contents.
- [ ] Assert sources.
- [ ] Assert spoiler filtering.
- [ ] Assert privacy filtering.
- [ ] Assert malformed JSON retry/fallback.
- [ ] Assert cross-tenant tool rejection.
- [ ] Periodically evaluate against real free-tier LLM.

## Contract testing

- [ ] Treat FastAPI OpenAPI as source of truth.
- [ ] Generate frontend types.
- [ ] Fail CI on breaking schema drift.
- [ ] Review schema diffs.

## Load testing

- [ ] Create Locust test.
- [ ] Validate NFR-1: non-AI P95 <800ms.
- [ ] Validate NFR-2: AI first token <3s.
- [ ] Run manually/periodically against staging.
- [ ] Do not run load tests on every PR.
- [ ] Respect free-tier provider quotas.

## Chaos/degradation

- [ ] Mock provider 5xx.
- [ ] Mock provider 429.
- [ ] Verify import queues/retries.
- [ ] Verify dead-letter behavior.
- [ ] Mock LLM outage.
- [ ] Verify degraded-mode AI response.
- [ ] Verify fallback to non-AI hybrid search.
- [ ] Mock vector-search outage.
- [ ] Verify lexical + structured fallback.

## E2E

- [ ] Journey 1: signup → search “Arrival” → add → rate 9/10.
- [ ] Journey 2: natural-language search → filtered non-watched results.
- [ ] Journey 3: Librarian question → answer includes sources.
- [ ] Journey 4: AI collection/action requires confirmation.
- [ ] Journey 5: CSV import → preview → commit.

## CI gate

- [ ] Lint passes.
- [ ] Type-check passes.
- [ ] Unit suite passes.
- [ ] Integration suite passes.
- [ ] Tenant-isolation suite passes.
- [ ] OpenAPI schema diff is reviewed.

---

# Phase 13 — Frontend Scaffolding & Design System

**Primary docs:** Frontend Architecture all, Design System all.

## App Router structure

- [ ] Create public `(marketing)` route group.
- [ ] Create authenticated `(app)` route group.
- [ ] Create `/dashboard`.
- [ ] Create `/library`.
- [ ] Create `/media/[id]`.
- [ ] Create `/search`.
- [ ] Create `/collections`.
- [ ] Create `/collections/[id]`.
- [ ] Create `/collections/ai-new`.
- [ ] Create `/librarian`.
- [ ] Create `/analytics`.
- [ ] Create `/import`.
- [ ] Create `/settings`.
- [ ] Create `/settings/privacy`.
- [ ] Create `/login`.
- [ ] Create `/signup`.
- [ ] Create BFF `/api` route handlers.

## Design tokens

- [ ] Implement dark-first background token.
- [ ] Implement surface token.
- [ ] Implement raised-surface token.
- [ ] Implement border token.
- [ ] Implement primary text token.
- [ ] Implement secondary text token.
- [ ] Implement AI accent token.
- [ ] Implement muted accent.
- [ ] Implement success.
- [ ] Implement warning.
- [ ] Implement danger.
- [ ] Implement movie accent.
- [ ] Implement book accent.
- [ ] Implement music accent.
- [ ] Implement podcast accent.
- [ ] Implement 4px-based spacing scale.
- [ ] Implement radius scale.
- [ ] Implement Inter/system sans.
- [ ] Implement Source Serif 4 for reading contexts.
- [ ] Implement typography scale exactly:
  - [ ] display 36/44 semibold.
  - [ ] heading-1 28/36.
  - [ ] heading-2 20/28.
  - [ ] body 16/24.
  - [ ] body-sm 14/20.
  - [ ] caption 12/16.

## Core primitives

- [ ] Button.
- [ ] Input.
- [ ] Select.
- [ ] Textarea.
- [ ] Checkbox.
- [ ] Toggle.
- [ ] Badge.
- [ ] Avatar.
- [ ] Card.
- [ ] Tabs.
- [ ] Tooltip.
- [ ] Dialog/Sheet.
- [ ] Toast.
- [ ] Skeleton.
- [ ] RatingControl.
- [ ] StarDisplay.
- [ ] Chip/TagPill.
- [ ] ProgressBar.
- [ ] Chart primitives wrapping Recharts.

## Theming

- [ ] Theme shadcn primitives using design tokens.
- [ ] Use lucide-react.
- [ ] Implement dark mode.
- [ ] Implement light mode token set.
- [ ] Persist only non-sensitive theme preference in localStorage.
- [ ] Do not use localStorage for security-sensitive state.

## BFF

- [ ] Implement Next.js Route Handler proxy.
- [ ] Attach Supabase session JWT server-side.
- [ ] Keep raw JWT handling out of client components.
- [ ] Support `/v1/ai/chat` streaming pass-through.

## Typed API client

- [ ] Generate TypeScript types from backend OpenAPI.
- [ ] Use `openapi-typescript`.
- [ ] Use `openapi-fetch`.
- [ ] Add CI regeneration/check.
- [ ] Fail on schema drift.
- [ ] Prevent `any` leakage.

## Storybook

- [ ] Configure Storybook.
- [ ] Add stories for all primitives.
- [ ] Add default state.
- [ ] Add interactive states.
- [ ] Establish visual baseline.

---

# Phase 14 — Core Screens: Dashboard, Library, Media Detail, Search

**Primary docs:** UI/UX §2.1–2.4, Component Architecture, State Management, Routing, Data/API Integration.

## Reusable components

- [ ] `MediaCard`.
- [ ] `MediaTypeIcon`.
- [ ] `RatingControl`.
- [ ] `TagInput`.
- [ ] `SourceCitationList`.
- [ ] `ProviderBadge`.
- [ ] `MediaGrid`.
- [ ] `LibraryGrid`.
- [ ] `LibraryFilterBar`.
- [ ] Use typed generated API models.
- [ ] Keep primitives domain-agnostic.
- [ ] Keep composite components presentational where possible.
- [ ] Use feature blocks for hooks/mutations.
- [ ] Use slot/variant pattern for `MediaCard`.
- [ ] Do not fork `MediaCard` by surface.

## Dashboard

- [ ] Continue rail across media types.
- [ ] Library counts by type.
- [ ] “Because you liked…” rail.
- [ ] AI insights card.
- [ ] Recent activity.
- [ ] Pinned collections.
- [ ] Empty states with actionable CTA.

## Library

- [ ] Unified grid/list toggle.
- [ ] Filter by media type.
- [ ] Filter by status.
- [ ] Filter by tag.
- [ ] Filter by rating.
- [ ] Bulk tagging.
- [ ] Bulk collection actions.
- [ ] AI-suggested bulk tags require confirmation.
- [ ] Use `useLibrary`.
- [ ] Use mutation hooks.
- [ ] Optimistically update only rating/favorite/status.

## Media detail

- [ ] Core metadata.
- [ ] Year.
- [ ] Runtime/pages where relevant.
- [ ] Genre.
- [ ] User status.
- [ ] Rating.
- [ ] Favorite.
- [ ] Personal notes.
- [ ] “Why you like it”.
- [ ] “Similar in your library”.
- [ ] “Related books”.
- [ ] “Related music”.
- [ ] “People connected to this”.
- [ ] “Collections containing this”.
- [ ] “Ask AI about this”.
- [ ] Deep-link to `/librarian?context=media_id`.
- [ ] Add provider/provenance advanced disclosure.

## Search

- [ ] Single search bar.
- [ ] Auto-classify lexical vs natural-language.
- [ ] No manual mode switch required.
- [ ] Match-type badges.
- [ ] Exact-title badge.
- [ ] Semantic-match badge.
- [ ] Filter-match badge.
- [ ] URL-encode query/filter/pagination state.

## Routing/security

- [ ] Protect `(app)` server-side.
- [ ] Redirect unauthenticated users to `/login`.
- [ ] Do redirect before protected data fetch.
- [ ] Add `loading.tsx`.
- [ ] Add `error.tsx`.
- [ ] Add cold-start “waking up the librarian…” state.
- [ ] Handle 401 silently.
- [ ] Handle 429 with friendly toast.
- [ ] Retry cold-start once.
- [ ] Add actionable empty states.
- [ ] Add `not-found.tsx`.
- [ ] Redirect merged/deleted media IDs to canonical ID.

## Acceptance

- [ ] E2E journey 1 passes.
- [ ] E2E journey 2 passes.
- [ ] AI bulk tagging requires confirmation.
- [ ] Search state survives reload.
- [ ] Library filters survive reload.
- [ ] Unauthenticated users never trigger protected data fetch.

---

# Phase 15 — Librarian Chat UI

**Primary docs:** UI/UX §2.5, Frontend Architecture §6, State Management §5, Data/API Integration §3/6, Design System §6.

## Feature boundary

- [ ] Create isolated `librarian/` feature module.
- [ ] Do not import library internals directly.
- [ ] Communicate through shared hooks/types.

## Streaming

- [ ] Implement Fetch `ReadableStream`.
- [ ] Incrementally decode streamed tokens.
- [ ] Accumulate stream in local `useReducer`.
- [ ] Render tokens incrementally.
- [ ] Parse final sources.
- [ ] Parse final actions.
- [ ] Commit completed message to TanStack Query only after stream completion.
- [ ] Never put partial messages in server-state cache.

## Conversation UI

- [ ] Render conversational thread.
- [ ] Render assistant bubble.
- [ ] Show expandable “Based on N items in your library”.
- [ ] Render source citations.
- [ ] Render `SourceCitationList`.
- [ ] Render `AIActionCard`.
- [ ] Render Accept/Reject.
- [ ] Never auto-apply action.
- [ ] Never optimistically apply action.
- [ ] Confirm through `/v1/ai/actions/{action}/confirm`.
- [ ] Invalidate cache only after successful confirmation.
- [ ] Add per-conversation `SpoilerToggle`.
- [ ] Send `spoiler_level`.
- [ ] Support `/librarian?context=media_id`.
- [ ] Pre-scope new conversation from media detail.
- [ ] Use AI accent visual language.

## Error behavior

- [ ] Handle 401 → redirect.
- [ ] Handle 429 → friendly “librarian is busy” message.
- [ ] Handle cold-start timeout → retry once.
- [ ] Show waking state.
- [ ] Surface final error only after retry.

## Accessibility wiring

- [ ] Add `aria-live="polite"` to streaming region.
- [ ] Avoid flooding screen readers.
- [ ] Give accept/reject controls distinct accessible names.

## Acceptance

- [ ] E2E Librarian journey passes.
- [ ] Sources panel expands.
- [ ] Proposed action requires explicit confirmation.
- [ ] Spoiler toggle changes behavior.
- [ ] Cache invalidation waits for confirmation.

---

# Phase 16 — Collections, Analytics, Import, Privacy

**Primary docs:** UI/UX §2.6–2.8, API §7–9, SRS FR-3/7/8/9.

## Collections

- [ ] Manual creation.
- [ ] Search → add flow.
- [ ] AI-generate flow.
- [ ] Prompt input.
- [ ] Proposed items.
- [ ] Rationale for each proposal.
- [ ] User editing.
- [ ] User approval.
- [ ] Confirmation before persistence.
- [ ] Reuse `AIActionCard` style.

## Analytics

- [ ] “Your Taste” screen.
- [ ] Genre affinity chart.
- [ ] Theme affinity chart.
- [ ] Style affinity chart.
- [ ] Taste-evolution timeline.
- [ ] Year-over-year narrative.
- [ ] Recharts implementation.
- [ ] Consume `/v1/analytics/taste`.
- [ ] Consume `/v1/analytics/taste/evolution`.
- [ ] Use 10-minute stale time.
- [ ] Validate against seeded multi-month history.

## Import wizard

- [ ] Source selection.
- [ ] Upload.
- [ ] Preview.
- [ ] Reconciliation.
- [ ] Commit.
- [ ] CSV.
- [ ] Letterboxd.
- [ ] Goodreads.
- [ ] Spotify.
- [ ] Reuse `ImportPreviewTable`.
- [ ] Stream upload through Next.js Route Handler.
- [ ] Never fully buffer large files in browser memory.

## Privacy settings

- [ ] Library toggle.
- [ ] Ratings toggle.
- [ ] Collections toggle.
- [ ] Notes toggle.
- [ ] Private notes toggle.
- [ ] Listening history toggle.
- [ ] Plain-language explanation for each.
- [ ] Invalidate `user/me` after change.
- [ ] Force fresh Librarian context next chat turn.
- [ ] Verify backend actually enforces flags.

## Acceptance

- [ ] CSV import E2E passes.
- [ ] Private-note toggle changes next Librarian context.
- [ ] Taste evolution chart renders correctly.

---

# Phase 17 — State Management, Performance & API Hardening

**Primary docs:** State Management, Performance, Data/API Integration.

## State categories

- [ ] Server state → TanStack Query.
- [ ] Local UI state → React state/reducer.
- [ ] Global client state → Zustand only where genuinely cross-cutting.
- [ ] URL state → Next.js `searchParams`.
- [ ] Streaming state → local reducer.
- [ ] Keep security-sensitive state out of localStorage.

## Zustand

- [ ] Auth session state.
- [ ] Privacy-settings cache.
- [ ] Active spoiler preference.
- [ ] Do not migrate ordinary server state into Zustand.
- [ ] Do not use Redux.

## TanStack Query

- [ ] Library list stale time 30s.
- [ ] Media detail stale time 5min.
- [ ] Search stale time 0.
- [ ] Taste/analytics stale time 10min.
- [ ] Conversation history on-demand.
- [ ] Invalidate conversations on new message.

## Cache invalidation

- [ ] Rate media → invalidate library.
- [ ] Rate media → invalidate media detail.
- [ ] Rate media → eventually invalidate taste analytics.
- [ ] Add to collection → invalidate collections.
- [ ] Add to collection → invalidate collection detail.
- [ ] Confirm AI collection → invalidate collections.
- [ ] Privacy update → invalidate user/me.
- [ ] Privacy update → force fresh Librarian context.

## Performance

- [ ] LCP <2.5s on 4G.
- [ ] INP <200ms.
- [ ] CLS <0.1.
- [ ] Initial route JS <200KB gzipped.
- [ ] AI first token <3s.
- [ ] Server Components by default.
- [ ] Client Components only for required interactivity.
- [ ] Keep client components leaf-level.
- [ ] Use `next/image` for all cover art.
- [ ] Proxy/cache images where provider terms permit.
- [ ] Prefetch library → media detail on hover/link intent.
- [ ] Debounce search-as-you-type by 250ms.
- [ ] Cancel obsolete search requests with AbortController.
- [ ] Dynamically import analytics.
- [ ] Dynamically import import wizard.
- [ ] Virtualize long Librarian conversation history.
- [ ] Wire Vercel Analytics.
- [ ] Set appropriate Cache-Control for public catalog data.

## AI rate-limit UX

- [ ] Debounce Librarian input.
- [ ] Disable input after recent 429.
- [ ] Show countdown.
- [ ] Automatically re-enable.

## Acceptance

- [ ] Lighthouse/performance audit meets all budgets.
- [ ] Bundle analysis confirms analytics/import are split.
- [ ] Simulated AI 429 produces countdown behavior.

---

# Phase 18 — Accessibility

**Primary docs:** Accessibility Specification all.

## Standard

- [ ] Target WCAG 2.1 AA.
- [ ] Apply to authenticated surfaces.
- [ ] Apply to marketing pages.

## Tooling

- [ ] Add eslint-plugin-jsx-a11y.
- [ ] Add @axe-core/react in development.
- [ ] Add @axe-core/playwright to critical E2E.
- [ ] Run automated a11y checks on every PR.
- [ ] Perform manual keyboard audit before each main release.
- [ ] Perform screen-reader audit before each main release.
- [ ] Use VoiceOver or NVDA.

## Contrast

- [ ] Text contrast >=4.5:1.
- [ ] Large text contrast >=3:1.
- [ ] Verify via Storybook a11y tooling.
- [ ] Never use media-type color as sole differentiator.
- [ ] Pair media-type color with icon + label.

## Keyboard

- [ ] Every interactive element is keyboard reachable.
- [ ] RatingControl keyboard operation.
- [ ] TagInput keyboard operation.
- [ ] MediaCard action slot keyboard operation.
- [ ] AIActionCard accept/reject keyboard operation.
- [ ] Visible focus rings.
- [ ] Use `--color-accent` for focus.
- [ ] Command palette opens with Cmd+K.
- [ ] Arrow-key navigation works.
- [ ] Escape closes command palette.

## Semantic HTML

- [ ] Use `<nav>`.
- [ ] Use `<main>`.
- [ ] Use `<article>` for MediaCard.
- [ ] Use real `<button>`.
- [ ] Do not use `<div onClick>` for controls.

## Screen readers

- [ ] Streaming chat uses `aria-live="polite"`.
- [ ] Avoid per-token flooding.
- [ ] Add aria-labels to icon-only controls.
- [ ] Favorite control accessible.
- [ ] Media-type icon accessible.

## Forms

- [ ] Import wizard labels.
- [ ] Rating labels.
- [ ] Note labels.
- [ ] Privacy setting labels.
- [ ] `aria-describedby` for errors.
- [ ] Success announcements.
- [ ] Failure announcements.

## AI controls

- [ ] Source citation panel accessible.
- [ ] AI action accept accessible.
- [ ] AI action reject accessible.
- [ ] Distinct accessible names.
- [ ] Spoiler toggle state announced.

## Motion

- [ ] Respect `prefers-reduced-motion`.
- [ ] Reduce streaming animation.
- [ ] Reduce transition animation.
- [ ] Degrade to near-instant updates.

## Acceptance

- [ ] Automated a11y passes.
- [ ] Manual keyboard pass completed.
- [ ] Screen-reader pass completed.
- [ ] Zero critical/serious axe violations in library flow.
- [ ] Zero critical/serious axe violations in media detail flow.
- [ ] Zero critical/serious axe violations in Librarian flow.
- [ ] Zero critical/serious axe violations in import flow.

---

# Phase 19 — Frontend Testing Completion

**Primary docs:** Frontend Testing Strategy all.

## Unit

- [ ] Test every primitive default render.
- [ ] Test every primitive keyboard interaction.
- [ ] Test every primitive disabled state.
- [ ] Test every primitive error state.
- [ ] Test composite components.
- [ ] Test hooks with `renderHook`.
- [ ] Mock typed API client.

## Component/visual

- [ ] Story for every design-system component.
- [ ] Cover default state.
- [ ] Cover interactive states.
- [ ] Cover disabled/error states.
- [ ] Use Chromatic free tier where viable.
- [ ] Fall back to manual PR screenshot review if quota is insufficient.

## Integration

- [ ] Configure MSW.
- [ ] Generate handlers from OpenAPI contract.
- [ ] Ensure mock schema cannot silently drift.
- [ ] Test `LibraryGrid`.
- [ ] Test filters.
- [ ] Test optimistic rating.
- [ ] Test server reconciliation.
- [ ] Test `AIActionCard`.
- [ ] Verify no cache invalidation before confirm.
- [ ] Test `ImportPreviewTable`.
- [ ] Verify reconciliation decisions before commit.

## Streaming tests

- [ ] Create deterministic stream fixture chunks.
- [ ] Test incremental reducer.
- [ ] Test final source/action payload.
- [ ] Test complete-message cache commit.

## E2E

- [ ] Auth: signup → session → protected route.
- [ ] Search: lexical + natural language → add → rate.
- [ ] Librarian: ask → streamed answer → sources → proposed action → confirm.
- [ ] Spoiler toggle changes re-asked response.
- [ ] Privacy toggle affects next Librarian context.
- [ ] Responsive/mobile smoke pass across critical journeys.

## Contract testing

- [ ] Run openapi-typescript diff.
- [ ] Fail CI if backend schema changes without frontend regeneration.

## Flake management

- [ ] Use Playwright auto-waiting assertions.
- [ ] Do not use arbitrary sleeps.
- [ ] Use CI retries = 2.
- [ ] Track staging flakes through Sentry.
- [ ] Do not use retries to conceal genuine failures.

## Acceptance

- [ ] Full frontend unit suite green.
- [ ] Full integration suite green.
- [ ] A11y suite green.
- [ ] Contract suite green.
- [ ] Playwright runs against actual Vercel preview URL.
- [ ] All six frontend journeys pass.
- [ ] Mobile smoke pass passes.
- [ ] Deliberate backend schema drift fails CI.

---

# Phase 20 — CI/CD Pipeline

**Primary docs:** Deployment/CI-CD Specification all.

## Source control

- [ ] `main` = production.
- [ ] `develop` = staging.
- [ ] Feature branches.
- [ ] Feature branch → PR → develop.
- [ ] Develop → main only through PR after staging validation.

## PR CI

### lint-and-typecheck

- [ ] Ruff.
- [ ] Mypy.
- [ ] ESLint.
- [ ] `tsc --noEmit`.

### backend-tests

- [ ] PostgreSQL service using pgvector/pg15.
- [ ] Redis service using redis:7-alpine.
- [ ] Pytest.
- [ ] Coverage.
- [ ] pip-audit.

### frontend-tests

- [ ] npm test.
- [ ] npm audit.

### build

- [ ] Docker build backend.
- [ ] Docker build frontend.
- [ ] Playwright E2E against staging/preview.

## CD

- [ ] Vercel deploys `develop` to preview.
- [ ] Vercel deploys `main` to production.
- [ ] Render/Fly deploys `develop` to staging.
- [ ] Render/Fly deploys `main` to production.
- [ ] Use `render.yaml` or `fly.toml`.

## Database release step

- [ ] Run Alembic migrations before new application code serves traffic.
- [ ] Use Render Deploy Hook or Fly `release_command`.
- [ ] Test migration ordering.

## Promotion

- [ ] Feature branch.
- [ ] PR.
- [ ] CI.
- [ ] Merge to develop.
- [ ] Staging auto-deploy.
- [ ] Manual smoke test.
- [ ] Playwright staging validation.
- [ ] Develop → main PR.
- [ ] CI.
- [ ] Merge main.
- [ ] Production auto-deploy.

## Rollback

- [ ] Verify previous deploy artifacts retained.
- [ ] Exercise one-click rollback on Render/Fly.
- [ ] Exercise Vercel rollback.
- [ ] Keep migrations backward-compatible for one release.
- [ ] Perform staging rollback dry run.

## CI secrets

- [ ] Use GitHub encrypted secrets only for CI test/fixture needs.
- [ ] Do not use real provider keys in CI.
- [ ] Keep production secrets in provider encrypted env stores.

## Release

- [ ] Configure conventional commits.
- [ ] Configure semantic version tags `vX.Y.Z`.
- [ ] Configure release-please or equivalent free OSS tool.
- [ ] Auto-generate changelog.

## Feature flags

- [ ] Use `feature_flags` Postgres table.
- [ ] Add short-TTL in-memory cache.
- [ ] Do not add paid flag service.

## Acceptance

- [ ] Failing PR cannot merge.
- [ ] Develop deploys to real staging.
- [ ] Main deploys to real production.
- [ ] Migration release step is verified.
- [ ] Rollback dry run succeeds.

---

# Phase 21 — Production Free-Tier Operations

**Primary docs:** Infrastructure §5–8, Observability §7–8, ADR-008.

## Cold-start mitigation

- [ ] Create scheduled GitHub Action.
- [ ] Ping `/healthz` every 10 minutes during expected usage hours.
- [ ] Verify it keeps service warm.
- [ ] Keep frontend waking-up state.
- [ ] Detect backend cold start.
- [ ] Test simulated cold start.

## Scaling monitoring

- [ ] Grafana panel for Supabase storage.
- [ ] Alert/trigger at >80% free quota.
- [ ] Document prune/upgrade action.
- [ ] Grafana panel for Upstash command count.
- [ ] Alert when consistently near daily cap.
- [ ] Document caching/upgrade action.
- [ ] Grafana panel for LLM rate-limit frequency.
- [ ] Document provider rotation/upgrade action.
- [ ] Grafana panel for Render free instance-hours.
- [ ] Document upgrade action.
- [ ] Ensure every signal has an actionable response.

## Runbooks

- [ ] LLM rate limited → provider router failover → inspect Grafana.
- [ ] Free-tier quota near exhaustion → prune data.
- [ ] Free-tier quota near exhaustion → throttle non-critical jobs.
- [ ] Pause taste-profile recompute when needed.
- [ ] Cold-start complaints → verify keep-warm Action.
- [ ] Provider outage → verify queued retries.
- [ ] Vector outage → verify lexical+structured fallback.

## AI interaction retention

- [ ] Verify 90-day retention actor is running.
- [ ] Verify aggregation.
- [ ] Verify purge.
- [ ] Verify anonymization.
- [ ] Confirm free-tier storage benefit.

## Frontend production monitoring

- [ ] Integrate `@sentry/nextjs`.
- [ ] Verify frontend errors appear in Sentry.
- [ ] Keep private content out of Sentry.

## $0 audit

- [ ] Audit backend hosting tier.
- [ ] Audit worker tier.
- [ ] Audit frontend tier.
- [ ] Audit database tier.
- [ ] Audit auth tier.
- [ ] Audit object storage tier.
- [ ] Audit Redis tier.
- [ ] Audit metadata APIs.
- [ ] Audit LLM tier.
- [ ] Audit embedding tier.
- [ ] Audit CI/CD tier.
- [ ] Audit Sentry tier.
- [ ] Audit Grafana tier.
- [ ] Audit logs tier.
- [ ] Audit all quotas.
- [ ] Confirm no time-limited trial is being relied upon.
- [ ] Confirm no credit-card-gated quota is required beyond permitted identity verification.
- [ ] Confirm total recurring infrastructure cost is $0/month, excluding optional custom domain.

## Production acceptance

- [ ] Keep-warm prevents user-facing cold starts during expected usage window.
- [ ] Every scaling signal has a live dashboard.
- [ ] Every scaling signal has a documented response.
- [ ] Production stack is operational at $0/month.

---

# 22. API Contract Master Checklist

Verify that every required endpoint exists and remains authenticated/scoped.

## Media

- [ ] `POST /v1/media/search`
- [ ] `GET /v1/media/{id}`
- [ ] `POST /v1/media/import`
- [ ] `GET /v1/media/import/{job_id}`

## Library

- [ ] `POST /v1/library/items`
- [ ] `GET /v1/library`
- [ ] `PATCH /v1/library/{id}`
- [ ] `DELETE /v1/library/{id}`
- [ ] `POST /v1/library/{id}/rating`
- [ ] `POST /v1/library/{id}/notes`
- [ ] `POST /v1/library/{id}/tags`

## Collections

- [ ] `GET /v1/collections`
- [ ] `POST /v1/collections`
- [ ] `POST /v1/collections/{id}/items`
- [ ] `DELETE /v1/collections/{id}/items/{media_id}`
- [ ] `POST /v1/collections/ai-generate`
- [ ] `POST /v1/collections/{id}/confirm`

## Search

- [ ] `POST /v1/search`
- [ ] `POST /v1/search/natural`

## AI

- [ ] `POST /v1/ai/chat`
- [ ] `POST /v1/ai/actions/{action}/confirm`
- [ ] `GET /v1/ai/conversations/{id}`

## Recommendations/analytics

- [ ] `GET /v1/recommendations`
- [ ] `GET /v1/analytics/taste`
- [ ] `GET /v1/analytics/taste/evolution`

## Import/export

- [ ] `POST /v1/import`
- [ ] `GET /v1/import/{id}`
- [ ] `POST /v1/import/{id}/commit`
- [ ] `GET /v1/export`

## Users/privacy

- [ ] `GET /v1/users/me`
- [ ] `PATCH /v1/users/me/privacy`

## Conventions

- [ ] Base path is `/v1`.
- [ ] Auth uses `Authorization: Bearer <JWT>`.
- [ ] JSON responses.
- [ ] RFC7807 errors.
- [ ] Cursor pagination.
- [ ] Default page size 20.
- [ ] Maximum page size 100.
- [ ] FastAPI `/docs`.
- [ ] 100 req/min/user standard rate limit.
- [ ] 20 req/min/user AI rate limit.

---

# 23. Media Model Master Checklist

## Supported types

- [ ] Movie.
- [ ] TV series.
- [ ] TV season.
- [ ] TV episode.
- [ ] Documentary.
- [ ] Anime.
- [ ] Book.
- [ ] Comic.
- [ ] Manga.
- [ ] Audiobook.
- [ ] Artist.
- [ ] Album.
- [ ] Track.
- [ ] EP.
- [ ] Playlist.
- [ ] Podcast.
- [ ] Podcast episode.

## User relationship

- [ ] WANT_TO_CONSUME.
- [ ] IN_PROGRESS.
- [ ] COMPLETED.
- [ ] ABANDONED.
- [ ] PAUSED.
- [ ] REWATCHING/REREADING.
- [ ] Favorite.
- [ ] Rating 1–10.
- [ ] Review.
- [ ] Private note.
- [ ] Custom tags.
- [ ] Consumption progress.

---

# 24. Media Graph Master Checklist

- [ ] Directed by.
- [ ] Starring.
- [ ] Based on.
- [ ] Belongs to franchise.
- [ ] Similar to.
- [ ] Soundtrack by.
- [ ] Shares theme.
- [ ] Written by.
- [ ] Belongs to series.
- [ ] Adapted into.
- [ ] Created by.
- [ ] Contains.
- [ ] Genre.
- [ ] Store relationship confidence.
- [ ] Support recursive graph traversal.
- [ ] Support cross-media queries.
- [ ] Expose related graph edges on MediaItem detail.

---

# 25. Recommendation & Taste Checklist

- [ ] Compute semantic similarity.
- [ ] Incorporate ratings history.
- [ ] Incorporate graph relationships.
- [ ] Incorporate collaborative signals when meaningful.
- [ ] Produce human-readable explanation.
- [ ] Cite evidence for recommendation.
- [ ] Persist TasteProfile.
- [ ] Track genre affinity.
- [ ] Track theme affinity.
- [ ] Track style affinity.
- [ ] Track dislikes.
- [ ] Update on scheduled background job.
- [ ] Apply recency decay.
- [ ] Persist time-windowed taste snapshots.
- [ ] Expose current taste endpoint.
- [ ] Expose taste evolution endpoint.
- [ ] Visualize taste evolution.
- [ ] Avoid bare unexplained recommendations.

---

# 26. Privacy & Data Rights Checklist

- [ ] User can control AI access to library.
- [ ] User can control AI access to ratings.
- [ ] User can control AI access to collections.
- [ ] User can control AI access to notes.
- [ ] User can control AI access to private notes.
- [ ] User can control AI access to listening history.
- [ ] Backend RAG context builder enforces those flags.
- [ ] UI explanations describe each flag.
- [ ] Export all user data.
- [ ] Delete account/data.
- [ ] Cascade delete per-user data.
- [ ] Verify deletion through integration tests.
- [ ] Keep private data tenant-isolated.
- [ ] Keep private data out of logs/Sentry/AI telemetry.

---

# 27. Degradation & Reliability Checklist

## Metadata provider outage

- [ ] Queue new imports.
- [ ] Retry failed imports.
- [ ] Dead-letter after configured attempts.
- [ ] Keep existing catalog usable.
- [ ] Keep local search usable.
- [ ] Keep RAG over existing data usable.

## LLM outage/rate limit

- [ ] Detect provider failure.
- [ ] Fail over to next provider on 429.
- [ ] Fall back to non-AI hybrid search when AI unavailable.
- [ ] Show clear degraded-mode message.
- [ ] Queue/reprocess requests where appropriate.

## Vector search outage

- [ ] Detect vector failure.
- [ ] Fall back to lexical + structured search.
- [ ] Preserve user isolation.

## Render/Fly cold start

- [ ] Keep warm during expected hours.
- [ ] Show waking-up state.
- [ ] Retry once.
- [ ] Surface actionable error if still unavailable.

---

# 28. Frontend Route Master Checklist

- [ ] `/`
- [ ] `/login`
- [ ] `/signup`
- [ ] `/dashboard`
- [ ] `/library`
- [ ] `/media/[id]`
- [ ] `/search`
- [ ] `/collections`
- [ ] `/collections/[id]`
- [ ] `/collections/ai-new`
- [ ] `/librarian`
- [ ] `/librarian?context=media_id`
- [ ] `/analytics`
- [ ] `/import`
- [ ] `/settings`
- [ ] `/settings/privacy`
- [ ] Protected app routes check server-side session.
- [ ] Authenticated `/` redirects to `/dashboard`.
- [ ] Unauthenticated protected routes redirect to `/login?redirect=<path>`.
- [ ] Merged/deleted media redirects to canonical ID.
- [ ] Unknown media IDs show not-found CTA.
- [ ] Loading boundaries exist per route segment.
- [ ] Error boundaries exist per route segment.
- [ ] Search state lives in URL.
- [ ] Library filter state lives in URL.
- [ ] Analytics time-window state lives in URL.
- [ ] Global command palette works with Cmd+K.
- [ ] Desktop uses sidebar.
- [ ] Mobile uses bottom tab bar.

---

# 29. Frontend Architecture Rules

- [ ] Pages/routes compose feature components.
- [ ] Feature components compose UI primitives.
- [ ] Hooks own data fetching.
- [ ] Generated API client owns HTTP contract.
- [ ] Feature components never call raw `fetch`.
- [ ] UI primitives never import domain types.
- [ ] Composite components use typed domain models.
- [ ] Feature blocks may use hooks.
- [ ] Primitives remain presentational/stateless where possible.
- [ ] One component per file.
- [ ] Colocate `.test.tsx`.
- [ ] Add `.stories.tsx` where appropriate.
- [ ] `librarian/` never imports `library/` internals.
- [ ] BFF owns server-side JWT attachment.
- [ ] Client components never handle raw JWTs.

---

# 30. Frontend Interaction Checklist

- [ ] Library is the visual/product hero.
- [ ] Dense, browsable library experience.
- [ ] AI is transparent.
- [ ] Every AI answer has sources.
- [ ] Every AI mutation has confirmation.
- [ ] Cross-media navigation is first-class.
- [ ] Spoilers are opt-in.
- [ ] AI confirmation uses inline cards, not blocking modals.
- [ ] Provider provenance is available via advanced disclosure.
- [ ] Empty states always contain an action.
- [ ] Recommendation explanations cite concrete evidence.
- [ ] Responsive mobile-first web.
- [ ] PWA-installable behavior remains compatible with V1 scope.

---

# 31. Free-Tier Technology Lock

Do not replace these with paid services without explicit human approval.

- [ ] FastAPI.
- [ ] Next.js.
- [ ] Render/Fly free hosting.
- [ ] Vercel Hobby.
- [ ] Supabase/Neon free Postgres.
- [ ] pgvector.
- [ ] pg_trgm.
- [ ] Supabase Auth.
- [ ] Supabase Storage.
- [ ] Upstash Redis.
- [ ] Dramatiq.
- [ ] TMDB.
- [ ] Open Library.
- [ ] Spotify.
- [ ] MusicBrainz.
- [ ] Google Books fallback.
- [ ] Gemini free tier.
- [ ] Groq free tier.
- [ ] Ollama optional fallback.
- [ ] sentence-transformers fallback.
- [ ] Alembic.
- [ ] GitHub Actions.
- [ ] Sentry free.
- [ ] Grafana Cloud free.
- [ ] Better Stack free/host logs.
- [ ] slowapi.
- [ ] TanStack Query.
- [ ] Zustand.
- [ ] Tailwind.
- [ ] shadcn/ui.
- [ ] lucide-react.
- [ ] Recharts.
- [ ] pytest.
- [ ] Playwright.
- [ ] Locust.
- [ ] Vitest.
- [ ] React Testing Library.
- [ ] MSW.
- [ ] Storybook.
- [ ] axe tooling.
- [ ] openapi-typescript.
- [ ] openapi-fetch.

---

# 32. Architecture Decision Enforcement

- [ ] ADR-001: use one polymorphic `MediaItem`, not independent per-type core tables.
- [ ] ADR-002: use pgvector inside free Postgres.
- [ ] ADR-003: LLM never directly queries DB.
- [ ] ADR-004: validate all programmatic LLM JSON with Pydantic.
- [ ] ADR-004: bounded retries then deterministic fallback.
- [ ] ADR-005: maintain four embedding types.
- [ ] ADR-006: use provider-agnostic LLM abstraction.
- [ ] ADR-006: support Gemini/Groq fallback order.
- [ ] ADR-007: shared global catalog + isolated per-user layer.
- [ ] ADR-008: free-tier-first infrastructure.
- [ ] ADR-008: monitor explicit upgrade triggers.
- [ ] ADR-009: AI mutations require explicit user confirmation.

---

# 33. Final Cross-Cutting Security/Architecture Gate

Before declaring MediaDB complete:

- [ ] LLM has zero direct database access.
- [ ] LLM has access only to fixed tools.
- [ ] Tools use Pydantic schemas.
- [ ] Tools use repositories.
- [ ] Tools re-check ownership.
- [ ] No model-generated SQL exists.
- [ ] Every repository method has `user_id`.
- [ ] Every vector query has server-injected user scope.
- [ ] RLS exists on every per-user table.
- [ ] New per-user tables cannot merge without RLS.
- [ ] AI actions remain `pending_confirmation` until explicit confirmation.
- [ ] Frontend never optimistically applies AI actions.
- [ ] Every structured LLM output is validated.
- [ ] Invalid output cannot crash a request.
- [ ] Invalid output cannot be executed.
- [ ] Private notes/reviews/history are never logged in plaintext.
- [ ] No secrets are committed.
- [ ] No paid infrastructure is silently introduced.
- [ ] Existing catalog/search/RAG remain usable when metadata providers are unavailable.
- [ ] Vector outage has lexical+structured fallback.
- [ ] LLM outage has non-AI search fallback.
- [ ] Import jobs are asynchronous.
- [ ] AI answers grounded in retrieved data contain sources.
- [ ] Spoiler filtering is enforced before model context.
- [ ] Privacy filtering is enforced before model context.
- [ ] Account export works.
- [ ] Account deletion works.
- [ ] Cross-tenant tests pass.
- [ ] Backend and frontend contract checks pass.
- [ ] Performance budgets pass.
- [ ] Accessibility budgets pass.
- [ ] CI gates pass.
- [ ] Production rollback has been exercised.
- [ ] Free-tier quota monitoring is live.
- [ ] Operational runbooks exist.
- [ ] $0 production-cost audit passes.

---

# 34. Final Release Acceptance

## Functional

- [ ] User can sign up/log in.
- [ ] User can search metadata.
- [ ] User can add media to library.
- [ ] User can rate media.
- [ ] User can review/note/tag media.
- [ ] User can track consumption.
- [ ] User can create collections.
- [ ] User can search lexically.
- [ ] User can search semantically.
- [ ] User can search naturally.
- [ ] User can traverse cross-media relationships.
- [ ] User can receive personalized recommendations.
- [ ] User can inspect taste profile.
- [ ] User can inspect taste evolution.
- [ ] User can ask Librarian questions.
- [ ] Librarian answers include sources.
- [ ] Librarian respects privacy flags.
- [ ] Librarian respects spoiler level.
- [ ] Librarian can propose actions.
- [ ] Actions require confirmation.
- [ ] User can import supported sources.
- [ ] User can review import reconciliation.
- [ ] User can commit reviewed import.
- [ ] User can export personal data.
- [ ] User can delete account/data.

## Reliability

- [ ] Metadata provider outage does not break existing library/search/RAG.
- [ ] LLM provider 429 triggers failover.
- [ ] LLM outage produces degraded-mode response.
- [ ] Vector outage produces lexical+structured fallback.
- [ ] Background jobs do not block API requests.
- [ ] Import jobs are retryable.
- [ ] Cold-start mitigation works.

## Security

- [ ] RLS verified.
- [ ] Tenant isolation verified.
- [ ] AI tool authorization verified.
- [ ] Prompt-injection defenses verified.
- [ ] Secrets audit passes.
- [ ] Dependency audit passes.
- [ ] Storage access controls verified.
- [ ] Privacy controls verified.
- [ ] Export/deletion verified.

## Performance

- [ ] API P95 non-AI <800ms.
- [ ] AI first token <3s.
- [ ] LCP <2.5s.
- [ ] INP <200ms.
- [ ] CLS <0.1.
- [ ] Initial route JS <200KB gzipped.

## Accessibility

- [ ] WCAG 2.1 AA target achieved.
- [ ] No critical/serious axe violations.
- [ ] Keyboard audit passes.
- [ ] Screen-reader audit passes.
- [ ] Reduced-motion behavior works.

## Testing

- [ ] Backend unit tests pass.
- [ ] Backend integration tests pass.
- [ ] RLS tests pass.
- [ ] AI/RAG golden tests pass.
- [ ] Backend E2E journeys pass.
- [ ] Frontend unit tests pass.
- [ ] Frontend integration tests pass.
- [ ] Frontend a11y tests pass.
- [ ] Frontend contract tests pass.
- [ ] Frontend E2E tests pass against Vercel preview.
- [ ] Mobile smoke tests pass.
- [ ] Load targets pass.
- [ ] Chaos/degradation tests pass.

## Operations

- [ ] CI blocks failing PRs.
- [ ] Staging deployment works.
- [ ] Production deployment works.
- [ ] Migrations run before app rollout.
- [ ] Rollback works.
- [ ] Sentry works.
- [ ] Grafana dashboards work.
- [ ] Synthetic health checks work.
- [ ] Alerts work.
- [ ] Retention/purge works.
- [ ] Keep-warm workflow works.
- [ ] Free-tier scaling dashboards work.
- [ ] Operational runbooks exist.
- [ ] Final $0 audit passes.

---

# 35. Agent Operating Rules

- [ ] Read the relevant source-of-truth docs before beginning each phase.
- [ ] Do not skip a phase acceptance criterion because the feature “looks done.”
- [ ] Do not invent requirements absent from the docs unless required to make a documented requirement executable.
- [ ] When a requirement is ambiguous, inspect the referenced source document before making a decision.
- [ ] When docs conflict with `Implementation.md`, docs win unless the conflict is one of the two explicitly resolved in `Implementation.md §0.4`.
- [ ] Do not silently alter the architecture to make implementation easier.
- [ ] Do not replace Postgres with another database.
- [ ] Do not replace pgvector with a managed vector DB at MVP.
- [ ] Do not let the LLM access SQL.
- [ ] Do not bypass repositories.
- [ ] Do not bypass RLS.
- [ ] Do not trust user-supplied scope.
- [ ] Do not trust LLM-supplied scope.
- [ ] Do not auto-apply AI mutations.
- [ ] Do not log private content.
- [ ] Do not introduce paid services.
- [ ] Do not use live external provider calls in CI.
- [ ] Keep API contracts synchronized with OpenAPI.
- [ ] Keep frontend state categorized according to the State Management document.
- [ ] Keep URL state as the source of truth for shareable views.
- [ ] Keep server components as the default.
- [ ] Keep client components leaf-level.
- [ ] Keep `librarian/` isolated from `library/` internals.
- [ ] Prefer additive/backward-compatible migrations.
- [ ] Add tests with the implementation, not afterward.
- [ ] Mark checklist items only when the implementation and its verification are actually complete.

---

# Phase Completion Log

| Phase | Status | Date | Notes |
|---|---|---|---|
| 0 — Repository & local dev | [ ] | | |
| 1 — Database & RLS | [ ] | | |
| 2 — Backend core | [ ] | | |
| 3 — Providers & entity resolution | [ ] | | |
| 4 — Catalog & library API | [ ] | | |
| 5 — Hybrid search | [ ] | | |
| 6 — LLM & embeddings | [ ] | | |
| 7 — Tool calling | [ ] | | |
| 8 — RAG/Librarian backend | [ ] | | |
| 9 — Background jobs/import/export | [ ] | | |
| 10 — Security hardening | [ ] | | |
| 11 — Observability | [ ] | | |
| 12 — Backend testing | [ ] | | |
| 13 — Frontend scaffolding/design system | [ ] | | |
| 14 — Core frontend screens | [ ] | | |
| 15 — Librarian UI | [ ] | | |
| 16 — Collections/analytics/import/privacy | [ ] | | |
| 17 — State/performance/API hardening | [ ] | | |
| 18 — Accessibility | [ ] | | |
| 19 — Frontend testing | [ ] | | |
| 20 — CI/CD | [ ] | | |
| 21 — Production operations | [ ] | | |

---

## Final rule

**Do not consider MediaDB implemented because the application starts, the UI renders, or the happy path works. Consider it implemented only when the phase checklists, source-document requirements, automated tests, security gates, performance budgets, accessibility requirements, deployment requirements, operational requirements, and final $0 audit all pass.**
