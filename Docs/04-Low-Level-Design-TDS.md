# Low-Level Design / Technical Design Specification (LLD/TDS)

## 1. MetadataProvider Abstraction
```python
class MetadataProvider(ABC):
    async def search(self, query: str) -> list[ProviderSearchResult]: ...
    async def get_item(self, external_id: str) -> ProviderItem: ...
    async def get_related(self, external_id: str) -> list[ProviderItem]: ...

class TMDBProvider(MetadataProvider): ...        # movies/TV, free API key
class OpenLibraryProvider(MetadataProvider): ...  # books, no key required
class SpotifyProvider(MetadataProvider): ...      # music, free developer app
class MusicBrainzProvider(MetadataProvider): ...  # music fallback, no key
class GoogleBooksProvider(MetadataProvider): ...  # books fallback, free quota
```
Each implementation maps provider-native fields → canonical `MediaItem` fields
(Normalization Service, §2) and stores the raw payload under
`external_sources.raw_payload` for provenance.

## 2. Normalization Service
```
ProviderItem (raw) → FieldMapper[provider][media_type] → CanonicalMediaItem
```
Field mapping tables (excerpt):
| Canonical field | TMDB | Open Library | Spotify |
|---|---|---|---|
| release_date | release_date | first_publish_year (year-only, padded) | release_date |
| title | title | title | name |
| creators | credits.crew (Director) | authors | artists |
| genres | genre_ids → genre lookup | subjects (filtered) | genres (artist-level) |

Conflicting fields across providers are resolved by a **source-priority table**
per media type (e.g., TMDB wins for movie runtime; Open Library wins for book
first-publish-year), with manual override always winning over any provider.

## 3. Entity Resolution Pipeline
```
Incoming candidate (from provider or import)
  1. Exact external ID match (tmdb_id / isbn / spotify_id) → merge if found
  2. Exact normalized title + creator + year match → merge
  3. Fuzzy title similarity (trigram, pg_trgm) above threshold + same year ±1 → flag candidate
  4. If ambiguous (multiple candidates above threshold) → LLM-assisted disambiguation
     with structured output: {"match_id": "...", "confidence": 0.0-1.0} or {"new_entity": true}
  5. Confidence < 0.85 → queued for manual user confirmation (import preview UI)
```

## 4. Repository Pattern (Data Access)
Every domain service depends on an interface, not a concrete driver, so the
vector store or cache can be swapped without touching business logic:
```python
class MediaRepository(Protocol):
    async def get(self, media_id: UUID) -> MediaItem: ...
    async def search_lexical(self, query: str, user_id: UUID) -> list[MediaItem]: ...

class EmbeddingRepository(Protocol):
    async def upsert(self, record: EmbeddingRecord) -> None: ...
    async def search(self, vector: list[float], user_id: UUID, k: int) -> list[ScoredMatch]: ...

class PgVectorEmbeddingRepository(EmbeddingRepository):
    # implementation using Supabase/Neon Postgres + pgvector, always filters
    # `WHERE user_id = :user_id OR is_public = true` at the SQL level
    ...
```

## 5. Structured Query Understanding (NL → Search Plan)
```python
class SearchPlan(BaseModel):
    semantic_query: str
    media_types: list[MediaType] = []
    filters: SearchFilters = SearchFilters()
    intent: Literal["factual","recommendation","library_search","analytical","conversational"]

class SearchFilters(BaseModel):
    runtime_max: int | None = None
    year_min: int | None = None
    year_max: int | None = None
    mood_exclude: list[str] = []
    user_status_exclude: list[UserMediaStatus] = []
```
The LLM is called with `response_format`/structured-output prompting to emit only
JSON matching `SearchPlan`; the app validates with Pydantic and **rejects/retries**
on validation failure (max 2 retries, then fallback to lexical-only search).

## 6. RAG Context Construction
```
1. Classify query intent
2. Rewrite/expand query (LLM, structured output)
3. Extract SearchPlan
4. Hybrid retrieval (Search Service) → top-K candidates (K≈30)
5. Apply spoiler_level filter to candidate chunk selection
6. Rerank (cross-encoder-free heuristic: recency + rating + semantic score blend;
   see Recommendation Engine LLD below)
7. Deduplicate by media_id
8. Compress context (truncate to top 8-12 chunks, token-budgeted)
9. Build final prompt with citations mapped to chunk IDs
10. Call LLM → parse `answer` + `sources[]`
```

## 7. Tool-Calling Layer (LLM Actions)
```python
TOOLS = {
    "search_media": search_media_tool,
    "get_media": get_media_tool,
    "search_library": search_library_tool,
    "create_collection": create_collection_tool,   # requires user confirmation step
    "add_to_collection": add_to_collection_tool,
    "rate_media": rate_media_tool,
    "add_note": add_note_tool,
    "get_user_statistics": get_user_statistics_tool,
    "recommend_media": recommend_media_tool,
}
```
Execution flow: `LLM proposes tool_call → Pydantic-validate args → authorization
check (user owns target resource) → execute against Repository → return structured
result to LLM for final answer composition`. Mutating tools (create_collection,
rate_media) that were not explicitly and unambiguously requested by the user are
surfaced to the frontend as a **pending confirmation card**, not auto-executed.

## 8. Embedding Generation
Multiple logical embeddings per MediaItem (per Product Vision §11), each a row in
`embeddings` keyed by `(media_id, user_id nullable, embedding_type)`:
- `metadata` — title/description/genres/themes/creators/cast (public, no user_id)
- `semantic_summary` — LLM-generated 1-2 sentence distillation (public)
- `user_interaction` — rating/review/tags/notes text (private, user_id required)
- `collection` — collection title + member summary (private, user_id required)

Embedding model: a **free-tier embedding endpoint** (e.g. Gemini `text-embedding-004`
free quota) behind the `LLMProvider.embed()` interface (§9), so it can be swapped
for a self-hosted `sentence-transformers` model (also free, runs on the worker CPU)
if quota is exceeded.

## 9. LLM Provider Abstraction
```python
class LLMProvider(ABC):
    async def generate(self, messages, tools=None) -> LLMResponse: ...
    async def embed(self, texts: list[str]) -> list[list[float]]: ...
    async def structured_output(self, messages, schema: type[BaseModel]) -> BaseModel: ...

class GeminiProvider(LLMProvider): ...   # primary, free tier
class GroqProvider(LLMProvider): ...     # fallback, free tier, fast Llama inference
class LocalOllamaProvider(LLMProvider): ...  # optional self-hosted fallback, $0
```
A `ProviderRouter` selects provider by config + falls back on rate-limit errors
(429) to the next provider in priority order.

## 10. Background Job Definitions (Dramatiq)
```python
@dramatiq.actor(queue_name="metadata_import", max_retries=5)
def import_media(external_id: str, provider: str, user_id: str): ...

@dramatiq.actor(queue_name="enrichment")
def enrich_media(media_id: str): ...   # AI tags/themes/mood generation

@dramatiq.actor(queue_name="embedding")
def generate_embeddings(media_id: str, embedding_types: list[str]): ...

@dramatiq.actor(queue_name="taste_profile", periodic="daily")
def recompute_taste_profile(user_id: str): ...
```
Broker: Upstash Redis (free tier, TLS, REST+native protocol supported by Dramatiq's
Redis broker).

## 11. Spoiler & Privacy Enforcement (LLD detail)
- `spoiler_level` passed per-request; RAG context builder excludes any chunk tagged
  `contains_ending` unless `spoiler_level == "full"`.
- Privacy mode stored as a per-user bitmask (`ai_access_flags`); context builder
  checks the flag before including `private_notes` or `history` chunk types —
  enforced in the Search Service, not just prompt instructions (defense in depth).
