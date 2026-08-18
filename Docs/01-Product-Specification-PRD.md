# Product Specification / PRD — Personal Media Graph Platform

## 1. Summary
A personal media database and intelligent librarian that unifies movies, TV, books,
music, podcasts, documentaries, games (later) and more into a single **Media Graph**,
layered with a **RAG-powered AI assistant ("Librarian")** that reasons over the user's
own library, ratings, notes and taste profile to answer natural-language questions,
generate recommendations, and perform controlled actions (rate, tag, collect).

**Vision statement:** "Your personal media database + intelligent librarian +
discovery engine."

## 2. Problem Statement
Users currently split their media life across Letterboxd, Goodreads, Discogs/Last.fm,
Trakt, podcast apps, spreadsheets and notes apps. None of these:
- Share a single data model across media types
- Understand relationships *across* media types (a book adapted into a film scored by
  an artist the user also follows)
- Let the user ask free-form questions grounded in their own data
- Explain *why* something is recommended

## 3. Target Users
- Cinephiles / bibliophiles / audiophiles who track consumption obsessively
- "Culture omnivores" who want cross-media discovery
- Anyone migrating away from siloed apps (Letterboxd, Goodreads, Trakt) via import

## 4. Goals (V1 → V2)
| Phase | Goal |
|---|---|
| MVP | Track movies/TV/books/music, manual + API-assisted metadata entry, ratings/notes/collections, basic search |
| V1.5 | Hybrid search (lexical + vector), automatic tagging, "similar items" |
| V2 | RAG-based Librarian chat, grounded recommendations, taste profile |
| V3 | Cross-media knowledge graph, AI collections, taste evolution analytics |
| V4 | Multi-media import (Letterboxd/Goodreads/Spotify exports), spoiler-aware chat, privacy modes |

## 5. Non-Goals (V1)
- Social features (following, sharing) — deferred
- Native mobile apps — web-responsive first (PWA), free-tier hosting only
- Video games / articles / courses — media types added in later phase

## 6. Core Concepts
- **MediaItem** — universal, type-polymorphic entity (movie, book, album, etc.)
- **UserMedia** — the user's private relationship to a MediaItem (status, rating, favorite)
- **Media Graph** — typed relationships between MediaItems, People, Themes, Collections
- **Librarian** — the RAG/agent layer that answers questions and proposes actions

## 7. Key User Stories
1. As a user, I can search "Blade Runner 2049" and the system auto-fetches metadata
   from TMDB rather than making me type it in.
2. As a user, I can rate, review, tag and organize anything in my library.
3. As a user, I can ask "What should I watch tonight if I want something like
   Arrival but more optimistic?" and get grounded, explained recommendations.
4. As a user, I can ask cross-media questions like "Books related to movies I love."
5. As a user, I can see how my taste has evolved over time.
6. As a user, I control exactly what data the AI is allowed to use.
7. As a user, I can import my existing Letterboxd/Goodreads/Spotify data.

## 8. Success Metrics
- Time-to-first-library-item < 60s (via metadata search, not manual entry)
- >70% of natural-language queries return a satisfying result (manual eval set, see
  Evaluation Framework doc)
- Cross-media discovery queries answered with grounded citations >90% of the time
- Zero cross-tenant data leaks (see Security Design doc)

## 9. Constraints
- **Budget: $0.** Every infrastructure component must have a viable free tier
  (see Infrastructure Design doc) sufficient for a single-developer / small-user-base
  deployment, with a clear, non-blocking upgrade path when free tiers are outgrown.
- Must not let the LLM query the database directly (architecture principle carried
  through every technical doc).

## 10. Out of Scope Risks Explicitly Accepted
- Free-tier services may sleep/cold-start (e.g. Render free web services spin down
  after inactivity) — acceptable for a personal/small-scale product, documented in
  Infrastructure Design.
- Free LLM/embedding tiers have rate limits — mitigated via caching + queuing
  (see Observability & Security docs).
