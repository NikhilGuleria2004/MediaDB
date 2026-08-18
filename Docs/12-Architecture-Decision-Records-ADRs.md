# Architecture Decision Records (ADRs)

## ADR-001: Universal `MediaItem` Model vs. Per-Type Tables
**Status**: Accepted
**Context**: Movies, books, albums, podcasts each have different attributes.
**Decision**: Use a single polymorphic `MediaItem` table with a `media_type`
discriminator plus type-specific side tables/JSONB for unique attributes, rather
than fully independent tables per type.
**Consequences**: (+) One search/embedding/graph pipeline serves all types; new
media types added without core schema changes. (−) Some queries need
type-specific joins/JSONB extraction; mitigated by the Normalization Service
and typed Pydantic models at the application layer.

## ADR-002: pgvector on Free Postgres Instead of a Dedicated Vector DB
**Status**: Accepted
**Context**: Need semantic search; options include Qdrant, Pinecone, Weaviate,
Milvus, or pgvector.
**Decision**: Use `pgvector` inside the same free Supabase/Neon Postgres instance.
**Consequences**: (+) $0 cost, one database to secure/back up, filters and vector
search combine in one SQL query (critical for tenant isolation). (−) Less
specialized ANN performance than a dedicated vector DB at very large scale.
**Revisit when**: embedding count exceeds ~1M rows or query latency SLOs are
missed — swap the `EmbeddingRepository` implementation for Qdrant Cloud free/paid
tier without touching domain services.

## ADR-003: LLM Never Directly Queries the Database
**Status**: Accepted
**Context**: Naive RAG/agent implementations let the LLM generate and execute
SQL or freely call arbitrary functions.
**Decision**: LLM only interacts through a fixed, validated tool layer
(LLD §7); all reads/writes go through Repositories with authorization checks.
**Consequences**: (+) Strong security boundary, predictable behavior, testable
authorization. (−) Slightly more upfront engineering to define/maintain the tool
schema vs. "just let it write SQL."

## ADR-004: Structured Output (Pydantic) for All LLM JSON
**Status**: Accepted
**Decision**: Every LLM output consumed programmatically (search plans, tool
calls, entity-resolution decisions) must validate against a Pydantic schema;
invalid output triggers a bounded retry then a deterministic fallback.
**Consequences**: (+) No silent corruption from malformed LLM output. (−) Extra
LLM round-trips on validation failure (rare in practice with modern
structured-output modes).

## ADR-005: Multiple Embedding Types per MediaItem Instead of One Vector
**Status**: Accepted
**Context**: A single embedding blending everything (description + user review +
tags) dilutes retrieval precision.
**Decision**: Maintain separate `metadata`, `semantic_summary`, `user_interaction`,
and `collection` embeddings per item (Product Vision §11).
**Consequences**: (+) More precise, composable retrieval; rank fusion can weight
each type. (−) More embedding storage/compute than a single vector — acceptable
at MVP scale on free-tier Postgres storage.

## ADR-006: Provider-Agnostic LLM Abstraction (No Hard Anthropic/OpenAI Lock-in)
**Status**: Accepted
**Context**: Budget constraint of $0 rules out most paid LLM APIs at meaningful
volume.
**Decision**: Build against an `LLMProvider` interface; default to free-tier
providers (Gemini/Groq) with a router and fallback order; keep the option open to
add a paid provider later with no application code changes.
**Consequences**: (+) No vendor lock-in, resilient to any single free tier's rate
limits. (−) Slight prompt-portability tax (different providers may need minor
prompt tuning); mitigated by the Evaluation Framework catching regressions.

## ADR-007: Global Catalog / Per-User Layer Split
**Status**: Accepted
**Decision**: MediaItems and public graph/embeddings are shared across all users;
only `UserMedia` and related personal data are duplicated per user.
**Consequences**: (+) Storage scales with users × personal-data, not
users × full-catalog — essential to staying within free-tier storage limits.
(−) Requires careful RLS/authorization design so "global" tables remain safely
readable by everyone while personal tables stay isolated (see Security Design).

## ADR-008: Free-Tier-First Infrastructure with Explicit Upgrade Triggers
**Status**: Accepted
**Context**: Hard requirement to keep the entire stack free.
**Decision**: Every infrastructure choice documented in Infrastructure Design
must have a free-forever tier (not a trial), plus a documented, low-effort
upgrade path and monitored trigger for when to migrate off it.
**Consequences**: (+) True $0 operating cost at MVP scale, no surprise bills.
(−) Some free-tier limitations (cold starts, quotas) are accepted trade-offs and
explicitly mitigated (keep-warm pings, provider fallback, caching) rather than
ignored.

## ADR-009: AI-Proposed Mutations Require Explicit User Confirmation
**Status**: Accepted
**Context**: Letting an LLM directly reorganize a user's library or create
collections silently is a trust and correctness risk.
**Decision**: AI-proposed mutating actions (bulk tagging, AI-generated
collections) are returned as a *proposal* the user must explicitly confirm before
persistence (Product Vision §21, FR-3.2, FR-5.2).
**Consequences**: (+) User trust, undo-free safety, matches product vision.
(−) Slightly more UI/API surface (pending-confirmation state) than "just do it."
