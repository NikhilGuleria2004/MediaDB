# UI/UX Design Specification

## 1. Design Principles
1. **The library is the hero.** Dense, browsable, fast — not a marketing page.
2. **AI is transparent, not magical.** Every AI answer shows its sources; every
   AI action requires confirmation before it changes data (Product Vision §21/27).
3. **Cross-media by default.** Navigation never silos "movies" from "books" from
   "music" — the Media Graph is always one click away.
4. **Spoiler-safe by default.** Spoiler content is opt-in, never opt-out.

## 2. Key Screens
### 2.1 Dashboard
- "Continue" rail (in-progress items across all media types)
- Library counts by type
- "Because you liked…" discovery rail
- AI insights card ("Your taste this month")
- Recent activity feed
- Pinned collections

### 2.2 Library
- Unified grid/list toggle, filterable by type/status/tag/rating
- Bulk actions (tag, add to collection) — bulk AI-suggested tags require
  confirmation (per ADR-009)

### 2.3 Media Item Detail
Sections (per Product Vision §26):
1. Core metadata (title, year, runtime/pages, genre)
2. User activity (status, rating, favorite toggle)
3. Personal notes
4. **AI Context panel**: "Why you like it" / "Similar in your library" /
   "Related books" / "Related music" / "People connected to this" /
   "Collections containing this" / "Ask AI about this" (deep link into Librarian
   pre-scoped to this item)

### 2.4 Search
- Single search bar supports both exact lexical search and natural-language
  queries (no mode switch required — system auto-classifies, FR-4.5)
- Result cards show match type badge (exact title / semantic match / filter match)

### 2.5 Librarian (AI Chat)
- Conversational thread UI
- Every assistant message shows an expandable "Based on N items in your library"
  source panel (FR-5.1)
- Proposed actions render as distinct confirmation cards (accept/reject), never
  auto-applied
- Spoiler toggle visible per-conversation

### 2.6 Collections
- Manual creation flow (search → add)
- AI-generate flow: prompt → proposed item list with rationale → user
  edits/approves → persists (FR-3.2)

### 2.7 Analytics ("Your Taste")
- Genre/theme/style affinity charts
- Taste evolution timeline (year-over-year shift narrative + chart)

### 2.8 Privacy Settings
- Checklist UI mirroring Product Vision §53 exactly: library / ratings /
  collections / notes / private notes / listening history toggles, with plain-
  language explanation of what each enables.

## 3. Interaction Patterns
- **Confirmation cards** (not modals) for any AI-proposed mutation — inline,
  dismissible, non-blocking.
- **Progressive disclosure**: raw provider metadata / provenance hidden behind
  an "advanced" expander on item detail (Product Vision §32).
- **Empty states** always offer an action (e.g., empty library → "Import from
  Letterboxd/Goodreads/Spotify" CTA).

## 4. Content Tone
Recommendation explanations follow the Product Vision §50 pattern: always cite
specific evidence ("You rated Arrival 9/10…") — never a bare, unexplained
suggestion.

## 5. Responsive Behavior
Mobile-first responsive web (PWA-installable) rather than native apps for V1,
per Product Spec §5 non-goals — full breakpoint behavior detailed in the
Frontend Performance Strategy and Design System docs.
