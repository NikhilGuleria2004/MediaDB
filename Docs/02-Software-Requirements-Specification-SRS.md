# Software Requirements Specification (SRS)

## 1. Purpose
Defines functional and non-functional requirements for the Personal Media Graph
Platform, derived from the Product Specification.

## 2. Functional Requirements

### FR-1 Media Catalog
- FR-1.1 System SHALL support MediaItem types: movie, TV series, TV season, TV
  episode, documentary, anime, book, comic, manga, audiobook, artist, album, track,
  EP, playlist, podcast, podcast episode (extensible list per Product Spec §4).
- FR-1.2 System SHALL fetch metadata from TMDB, Open Library, Spotify, MusicBrainz,
  Google Books via a common `MetadataProvider` interface.
- FR-1.3 System SHALL normalize provider-specific fields into a canonical
  `MediaItem` schema while retaining raw provider payloads (provenance).
- FR-1.4 System SHALL perform entity resolution to prevent duplicate MediaItems
  across providers/imports.

### FR-2 User Library
- FR-2.1 Users SHALL be able to add any MediaItem to their personal library
  (`UserMedia`) with a status (WANT_TO_CONSUME, IN_PROGRESS, COMPLETED, ABANDONED,
  PAUSED, REWATCHING/REREADING).
- FR-2.2 Users SHALL be able to attach ratings (1–10), free-text reviews, private
  notes, and custom tags to any UserMedia record.
- FR-2.3 System SHALL support type-specific consumption progress (page number,
  season/episode, watched boolean, played boolean).

### FR-3 Collections
- FR-3.1 Users SHALL be able to create, edit and delete manual collections.
- FR-3.2 Users SHALL be able to request AI-generated collections from a natural
  language prompt; the AI SHALL propose items and the user SHALL approve before
  the collection is persisted (no silent writes).

### FR-4 Search
- FR-4.1 System SHALL support lexical (full-text) search over the catalog.
- FR-4.2 System SHALL support vector/semantic search over metadata and
  user-context embeddings.
- FR-4.3 System SHALL support structured filters (runtime, year, genre, status).
- FR-4.4 System SHALL fuse lexical, vector, structured and graph signals into a
  single ranked result set (Hybrid Search, see HLD §7).
- FR-4.5 System SHALL parse free-text natural-language queries into a structured
  search plan (JSON) via LLM before executing retrieval; the LLM SHALL NOT execute
  queries directly against the database.

### FR-5 AI Librarian / RAG
- FR-5.1 System SHALL expose a conversational endpoint that answers questions
  grounded in retrieved user + catalog + graph data, and SHALL include a `sources`
  array with every response.
- FR-5.2 System SHALL support LLM-proposed, application-validated actions (rate,
  tag, add-to-collection) via an explicit tool-calling layer; no direct DB access
  by the LLM.
- FR-5.3 System SHALL respect a per-request `spoiler_level` (spoiler_free / light /
  full) and MUST NOT leak plot resolution above the requested level.
- FR-5.4 System SHALL respect user-configured Privacy Modes limiting which data
  categories (library, ratings, private notes, history) the AI may access.

### FR-6 Media Graph
- FR-6.1 System SHALL model relationships: directed_by, starring, based_on,
  belongs_to_franchise, similar_to, soundtrack_by, shares_theme, written_by,
  belongs_to_series, adapted_into, created_by, contains, genre.
- FR-6.2 System SHALL support cross-media graph traversal queries (e.g., "movies
  based on books I've rated highly").

### FR-7 Recommendations & Taste Profile
- FR-7.1 System SHALL compute and persist a per-user TasteProfile (genre/theme/style
  affinities, dislikes) updated on a scheduled background job.
- FR-7.2 System SHALL generate recommendations combining semantic similarity,
  ratings history, collaborative signals, and graph relationships, each with a
  human-readable explanation citing specific evidence.
- FR-7.3 System SHALL support taste-evolution analytics across time windows.

### FR-8 Import/Export
- FR-8.1 System SHALL support importing CSV/JSON, Letterboxd export, Goodreads
  export, Spotify playlist export.
- FR-8.2 System SHALL present a reconciliation preview before committing an import.
- FR-8.3 System SHALL allow users to export their own data at any time.

### FR-9 Auth & Multi-tenancy
- FR-9.1 System SHALL authenticate users via OAuth2/OIDC + JWT.
- FR-9.2 All queries SHALL be scoped to `user_id` at the data-access layer, including
  vector search metadata filters.

## 3. Non-Functional Requirements
| ID | Requirement |
|---|---|
| NFR-1 | P95 API latency < 800ms for non-AI endpoints under free-tier hosting constraints |
| NFR-2 | AI chat first-token latency < 3s (streamed) |
| NFR-3 | Zero cost infrastructure at current scale (see Infrastructure Design) |
| NFR-4 | System remains usable (existing library, search, RAG over existing data) when any external metadata provider is down (FR degradation, see HLD §8) |
| NFR-5 | All private user data isolated per tenant; verified by automated tests (Security Design §6) |
| NFR-6 | New media types addable without core schema migration (polymorphic MediaItem) |
| NFR-7 | Every LLM-generated structured output validated against a Pydantic schema before use |
| NFR-8 | Background ingestion jobs must not block API request/response cycle |

## 4. Assumptions & Dependencies
- Free tiers of TMDB, Open Library, Spotify, MusicBrainz remain available and within
  documented rate limits (Infrastructure Design §5).
- A free-tier LLM (e.g., Google Gemini free tier, Groq free tier) provides sufficient
  quality/quota for MVP; provider-agnostic LLM abstraction allows swapping later.

## 5. Acceptance Criteria (representative)
- Given a user searches "Dune", when results return, the exact title match ranks
  first (lexical weight dominates exact matches).
- Given a user asks a spoiler-sensitive question without opting into spoilers, when
  the Librarian responds, then no plot-resolution content appears in the answer.
- Given a metadata provider is unreachable, when a user searches their existing
  library, then results still return within NFR-1 latency.
