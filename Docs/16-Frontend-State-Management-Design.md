# Frontend State Management Design

## 1. State Categories
| Category | Examples | Tool |
|---|---|---|
| Server state | Library items, media details, search results, AI conversations | TanStack Query |
| Client/UI state | Modal open/closed, filter panel expanded, active tab | React `useState`/`useReducer`, local to component |
| Global client state | Auth session, privacy settings cache, active spoiler_level preference | Lightweight global store (Zustand — free, minimal) |
| URL state | Search query, filters, pagination cursor, selected media id | Next.js `searchParams` (URL is the source of truth for shareable/bookmarkable state) |
| Streaming state | In-progress AI chat token stream | Local component state fed by a streaming hook, reconciled into TanStack Query cache on completion |

## 2. Why Not Redux
Given the read-heavy, server-state-dominant nature of this app (catalog,
library, search, AI responses), TanStack Query already solves caching,
deduplication, background refetch and optimistic updates. A global
client-state library is only needed for a small slice of cross-cutting UI state
(auth, privacy flags) — Zustand is used there instead of introducing
Redux/Redux-Toolkit boilerplate.

## 3. Server State Conventions
```ts
// lib/hooks/useLibrary.ts
export function useLibrary(filters: LibraryFilters) {
  return useQuery({
    queryKey: ['library', filters],
    queryFn: () => apiClient.GET('/v1/library', { params: { query: filters } }),
    staleTime: 30_000,
  });
}

export function useRateMedia() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (input: RateMediaInput) => apiClient.POST('/v1/library/{id}/rating', input),
    onMutate: async (input) => {
      // optimistic update against ['library', ...] and ['media', input.mediaId] caches
    },
    onSettled: () => qc.invalidateQueries({ queryKey: ['library'] }),
  });
}
```

## 4. Optimistic Updates Policy
Optimistic updates are used for low-risk, easily-reversible mutations (rating,
favoriting, status change). **AI-proposed mutations are never optimistic** — the
UI waits for explicit user confirmation and a real server response before
reflecting the change (consistent with ADR-009).

## 5. AI Conversation State
- Each conversation is server state (`useQuery(['conversation', id])`) hydrated
  on load.
- The in-flight streaming message is held in local component state
  (`useReducer` accumulating tokens) and only committed into the TanStack Query
  cache once the stream completes (including its `sources`/`actions`), keeping
  the cache always representing a consistent, complete message list.

## 6. Cache Invalidation Map
| Mutation | Invalidates |
|---|---|
| Rate media | `library`, `media/{id}`, `analytics/taste` (eventually, after background recompute) |
| Add to collection | `collections`, `collection/{id}` |
| Confirm AI collection | `collections` |
| Update privacy settings | `user/me`, and forces a fresh `librarian` context on next chat turn |

## 7. Persistence
No `localStorage`/`sessionStorage` reliance for anything security-sensitive;
TanStack Query's in-memory cache is sufficient given SSR-first data loading.
Non-sensitive UI preferences (e.g., grid vs. list view) may use `localStorage`
purely as a UX convenience, never as a source of truth.
