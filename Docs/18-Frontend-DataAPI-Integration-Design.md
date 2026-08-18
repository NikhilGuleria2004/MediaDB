# Frontend Data/API Integration Design

## 1. Typed API Client Generation
- Backend FastAPI auto-generates an OpenAPI schema (free, built-in).
- `openapi-typescript` (free) generates TypeScript types from that schema at
  build time via a CI step, committed or generated on-demand — frontend and
  backend can never silently drift on request/response shapes.
- A thin typed fetch wrapper (`openapi-fetch`, free) wraps the generated types
  into a usable client: `apiClient.GET('/v1/library', {...})`.

## 2. Request Flow
```
Component → Hook (TanStack Query) → apiClient (typed) → Next.js Route Handler (BFF)
   → attaches Supabase session JWT → FastAPI backend
```
The BFF proxy layer (Frontend Architecture §4) means client components never
handle raw JWTs directly.

## 3. Streaming Integration (AI Chat)
```ts
async function streamChat(message: string, conversationId?: string) {
  const res = await fetch('/api/ai/chat', {
    method: 'POST',
    body: JSON.stringify({ message, conversation_id: conversationId }),
  });
  const reader = res.body!.getReader();
  // incrementally decode SSE/text chunks, dispatch to local reducer,
  // and parse the final structured payload (sources/actions) once the
  // stream signals completion.
}
```

## 4. Caching Strategy
| Data | staleTime | Notes |
|---|---|---|
| Media catalog item | 5 min | Public, rarely changes after enrichment |
| User library list | 30s | Frequently mutated by the user |
| Search results | 0 (always fresh) | Query-dependent, cache key includes full filter set |
| Taste profile / analytics | 10 min | Backed by a daily background job anyway |
| AI conversation history | on-demand, invalidated on new message | |

## 5. Error Handling Convention
All API errors follow the backend's RFC7807 shape (API Spec §1); a shared
`useApiError` hook maps `type`/`status` to user-facing toast messages, with
specific handling for:
- `429` (rate limited, including AI endpoints hitting free-tier LLM quotas) →
  friendly "the librarian is a bit busy, try again in a moment" message rather
  than a generic error
- `401` → silent redirect to `/login`
- Cold-start timeouts (Infrastructure Design §5) → retry once automatically
  with a "waking up…" state before surfacing an error

## 6. Optimistic/Pending Action Reconciliation
For AI-proposed actions (`actions[]` in the chat response), the frontend keeps
them in a `pending_confirmation` local state keyed by an action id; confirming
calls `POST /v1/ai/actions/{action}/confirm`, and only on success does the
relevant TanStack Query cache (`library`, `collections`, etc.) get invalidated —
never before.

## 7. File Upload (Import Flow)
Import file uploads (CSV/Letterboxd/Goodreads/Spotify export) go directly to a
Next.js Route Handler that streams the file to the FastAPI `/v1/import`
endpoint, avoiding loading large files fully into browser memory.

## 8. Rate-Limit Awareness in UI
Given free-tier LLM quotas, the Librarian input is client-side debounced and
disabled with a countdown if a `429` was recently received, rather than allowing
rapid repeated submissions that would quickly exhaust the shared free quota.
