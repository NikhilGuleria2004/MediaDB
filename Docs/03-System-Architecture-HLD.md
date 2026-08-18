# System Architecture / High-Level Design (HLD)

## 1. Architectural Principles
1. **PostgreSQL is the source of truth.** Vector search, graph traversal and the LLM
   are reasoning/retrieval aids layered on top — never authoritative on their own.
2. **The LLM never touches the database directly.** All access goes through a
   validated tool layer with explicit authorization checks.
3. **Domain services, not a fat API.** Media, Library, Search, AI are separated
   internally even though they share one deployable FastAPI app at low scale.
4. **Everything free-tier by default**, with clean seams to swap in paid
   infrastructure later without rearchitecting (see Infrastructure Design).

## 2. Component Diagram
```
                     ┌───────────────────────┐
                     │  Web Client (Next.js)  │  ← Vercel (free)
                     └───────────┬───────────┘
                                 │ HTTPS/JWT
                                 ▼
                     ┌───────────────────────┐
                     │   FastAPI API Gateway  │  ← Render/Fly.io free web service
                     └───────────┬───────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        ▼                        ▼                        ▼
┌────────────────┐      ┌────────────────┐       ┌────────────────┐
│ Media Service   │      │ Search Service  │      │  AI Service     │
│ (catalog, lib,  │      │ (lexical+vector │      │  (RAG, tools,   │
│  collections)   │      │  +graph fusion) │      │   agent loop)   │
└───────┬────────┘      └───────┬────────┘       └───────┬────────┘
        │                        │                         │
        ▼                        ▼                         ▼
┌─────────────────────────────────────────┐        ┌────────────────┐
│   PostgreSQL (Supabase/Neon free tier)    │        │  LLM Provider   │
│   + pgvector extension (embeddings live   │        │  (Gemini/Groq   │
│   alongside relational + graph tables)    │        │  free tier,     │
└───────────────────┬───────────────────────┘        │  swappable)     │
                     │                                └────────────────┘
                     ▼
          ┌────────────────────┐
          │ Metadata Ingestion  │
          │ & Enrichment Workers│  ← Dramatiq + Upstash Redis (free)
          └──────────┬──────────┘
                      │
        ┌──────────────┼───────────────┐
        ▼              ▼               ▼
      TMDB        Open Library      Spotify / MusicBrainz
     (free)          (free)              (free)
```

## 3. Why pgvector Instead of a Separate Vector DB
The Product Vision doc lists Qdrant/Pinecone/Weaviate as options. For a $0-budget
deployment, a **single free Postgres instance (Supabase or Neon) running the
pgvector extension** is used instead of standing up a second stateful service:
- One database to back up, secure and reason about
- Structured filters + vector similarity in the same SQL query (critical for
  per-user isolation, see Security Design)
- Supabase/Neon free tiers include enough storage (0.5GB–3GB) for tens of
  thousands of embeddings at MVP scale
- Clean migration path: if scale demands it, swap the vector repository
  implementation for Qdrant Cloud's free tier or self-hosted Qdrant, without
  touching domain services (Repository pattern, see LLD §4)

## 4. Media Service
Owns: MediaItem catalog, MetadataProvider adapters, entity resolution, UserMedia,
Collections. Exposes internal functions consumed by API routers — never talked to
directly by the LLM.

## 5. Search Service
Owns: query classification, query rewriting (LLM-assisted, structured-output only),
hybrid retrieval (lexical `tsvector` + `pgvector` cosine + structured `WHERE` filters
+ graph traversal via recursive CTEs), rank fusion, reranking.

## 6. AI Service
Owns: RAG pipeline orchestration, tool-calling loop, context construction, spoiler
filtering, privacy-mode enforcement, structured-output validation (Pydantic).
Calls Search Service and Media Service — never the database directly.

## 7. Hybrid Search Flow
```
Query → Lexical Search (Postgres FTS)
      → Vector Search (pgvector, cosine, user_id-filtered)
      → Structured Filters (SQL WHERE)
      → Graph/Relationship Search (recursive CTE over media_relationships)
      → Rank Fusion (weighted: 40% semantic / 30% lexical / 20% metadata / 10% personalization)
      → Final Results
```

## 8. Degradation Strategy (External Provider Outage)
| Failing component | Behavior |
|---|---|
| TMDB/Spotify/OpenLibrary down | New metadata imports queue and retry (dead-letter after N attempts); existing catalog, search, RAG unaffected |
| LLM provider down/rate-limited | Fall back to non-AI hybrid search; AI chat shows a clear degraded-mode message; requests queued for later reprocessing where sensible |
| Vector search unavailable | Fall back to lexical + structured search only |

## 9. Deployment Topology (Free Tier, MVP)
- 1x FastAPI web service (Render or Fly.io free tier)
- 1x background worker process (Render free Background Worker, or Fly.io free VM)
- 1x Postgres (Supabase or Neon free tier) with pgvector
- 1x Redis (Upstash free tier) as broker/cache
- 1x Next.js frontend (Vercel free tier)
- Object storage for cover images/uploads (Supabase Storage free tier)

Full mapping of every component to a specific free-tier provider, quotas and
upgrade triggers is in **Infrastructure Design**.

## 10. Cross-Cutting Concerns
- **Security/tenancy**: enforced at repository layer, not just API layer.
- **Observability**: structured logs + free-tier tracing (see Observability doc).
- **Evaluation**: RAG quality regression-tested (see Evaluation Framework doc).
