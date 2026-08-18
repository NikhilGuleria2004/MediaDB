# Security Design

## 1. Data Classification
| Category | Examples | Sensitivity |
|---|---|---|
| Public catalog | movie/book/album metadata, cast, genres | Public |
| Private user data | ratings, reviews, notes, history, taste profile, AI conversations | Confidential, tenant-isolated |

## 2. Authentication
- **Supabase Auth** (free tier) provides OAuth2/OIDC (Google/GitHub/email-magic-link)
  and issues short-lived JWTs + refresh tokens — no need to build/host a separate
  auth service.
- FastAPI validates JWTs via Supabase's JWKS endpoint (cached, no external cost).
- Roles: `user`, `admin`, `moderator`, `service` (service role used only by
  background workers, never exposed to clients).

## 3. Authorization
- Every repository method requires an authenticated `user_id` context.
- **Row-Level Security (RLS)** enabled at the Postgres level for all per-user
  tables (see Database Design §4) — defense in depth beyond app-layer checks.
- Mutating LLM tool calls re-verify resource ownership before execution
  (see LLD §7), independent of what the LLM claims.

## 4. Tenant Isolation in Vector Search
Every `pgvector` query includes an explicit `WHERE user_id = :current_user OR
user_id IS NULL` clause (global vs. private embeddings) — never trusts the LLM or
client to supply the correct scope; scope is injected server-side from the
authenticated session.

## 5. Secrets Management
- No secrets in source control (`.env` git-ignored; `.env.example` checked in).
- Free-tier hosting providers (Render/Fly.io/Vercel) provide encrypted environment
  variable storage at no cost — used for TMDB/Spotify/LLM API keys, DB URL, JWT
  signing keys.
- Provider API keys scoped to least privilege (e.g., Spotify app in "read-only"
  client-credentials mode).

## 6. Preventing Cross-Tenant Leakage (Test Strategy)
- Automated integration test suite includes a dedicated **tenant isolation test
  class**: creates two users, asserts user B can never retrieve user A's
  `user_media`, `user_notes`, `embeddings`, `ai_interactions` via any endpoint,
  including AI chat context (mocked retrieval assertions).
- CI fails the build if any new endpoint lacks an explicit `user_id` scope in its
  repository query (enforced via a lightweight static-analysis lint rule /
  code-review checklist item).

## 7. LLM-Specific Security
- **Prompt injection containment**: content retrieved from external metadata
  providers or user notes is treated as *data*, never as instructions; system
  prompt explicitly instructs the model to ignore instructions embedded in
  retrieved content, and tool-calls are still subject to the authorization layer
  regardless of what the model "decides."
- **No arbitrary DB access**: LLM can only call the fixed tool set (LLD §7);
  tools perform parameterized queries only, no raw SQL generation by the model.
- **Structured-output validation**: every LLM JSON output validated by Pydantic;
  invalid output is rejected and retried, never executed.
- **PII minimization in logs**: private notes/reviews are not logged in plaintext
  by the observability pipeline (see Observability doc §6).

## 8. Transport & Storage Security
- TLS enforced end-to-end (Vercel, Render/Fly.io, Supabase/Neon, Upstash all
  provide TLS by default on free tiers).
- Passwords never stored (delegated entirely to Supabase Auth / OAuth providers).
- Object storage (cover images, import files) via Supabase Storage free tier with
  per-user signed URLs, bucket policies restricting cross-user access.

## 9. Privacy Controls (Product-Level Security)
- Users can toggle exactly which data categories the AI may access (library,
  ratings, collections, notes, private notes, listening history) — enforced in
  the RAG context builder (LLD §11), not just the UI.
- Data export and account deletion endpoints (GDPR-style right-to-portability /
  right-to-erasure) implemented from day one, cascading deletes via FK
  `on delete cascade`.

## 10. Dependency & Supply-Chain Security
- `pip-audit` / `npm audit` run in CI (GitHub Actions, free) on every PR.
- Dependabot enabled (free on GitHub) for automated dependency update PRs.
