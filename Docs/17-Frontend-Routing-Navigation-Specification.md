# Frontend Routing & Navigation Specification

## 1. Route Map (Next.js App Router)
```
/                          marketing landing (public)
/login, /signup            auth (public, redirects to /dashboard if authenticated)
/dashboard                 authenticated home
/library                   library grid/list, ?type=&status=&tag=&sort=
/media/[id]                media item detail
/search                    ?q=&type=&mode=(lexical|natural)
/collections                collections list
/collections/[id]           collection detail
/collections/ai-new         AI-generate collection flow
/librarian                  AI chat (optionally /librarian?context=media_id)
/analytics                  taste profile & evolution
/import                     import wizard (source selection → upload → preview → commit)
/settings                   account settings
/settings/privacy           AI privacy toggles
```

## 2. Route Protection
- Route Group `(app)/` wrapped in a server-side auth check (Supabase session
  cookie validated in a shared layout) — unauthenticated users are redirected to
  `/login` before any protected data fetch occurs.
- Route Group `(marketing)/` is fully public, statically generated.

## 3. Deep Linking & Shareable State
- Search, library filters, and analytics time windows are encoded in the URL
  (`searchParams`), not just component state, so views are bookmarkable/shareable
  and back/forward navigation behaves correctly.
- `/librarian?context=media_id` pre-scopes a new conversation to a specific
  MediaItem (entry point from the item detail "Ask AI about this" action,
  UI/UX Spec §2.3).

## 4. Navigation Structure
- Persistent left sidebar (desktop) / bottom tab bar (mobile): Dashboard,
  Library, Search, Librarian, Collections, Analytics.
- Global search accessible via keyboard shortcut (`/` or `Cmd+K`) from any
  authenticated route, opening a command-palette-style overlay rather than
  forcing navigation to `/search`.

## 5. Loading/Transition States
Each route segment provides `loading.tsx` for streaming/suspense boundaries so
navigation between library ↔ media detail ↔ librarian feels instant even while
data loads (paired with Frontend Performance Strategy's prefetching rules).

## 6. Error Routes
- Route-level `error.tsx` boundaries per segment (isolated failure — e.g., a
  broken analytics chart doesn't take down the library).
- Global `not-found.tsx` for unknown media IDs, with a "search instead?" CTA.

## 7. Redirect Rules
| From | To | Condition |
|---|---|---|
| `/` | `/dashboard` | authenticated |
| `/dashboard` (etc.) | `/login?redirect=<path>` | unauthenticated |
| `/media/[id]` (deleted/merged via entity resolution) | `/media/[canonical_id]` | 301-style redirect when an item was consolidated (LLD §3) |
