# Frontend Architecture Document

## 1. Stack
- **Framework**: Next.js 14+ (App Router), TypeScript
- **Hosting**: Vercel Free (Hobby) tier — native GitHub integration, free SSL,
  edge network included
- **Styling**: Tailwind CSS (free, open-source)
- **Data fetching/cache**: TanStack Query (React Query)
- **Auth**: Supabase Auth JS client (matches backend, free)

## 2. High-Level Structure
```
app/
├── (marketing)/                # public landing pages
├── (app)/
│   ├── dashboard/
│   ├── library/
│   ├── media/[id]/
│   ├── search/
│   ├── collections/
│   ├── librarian/              # AI chat
│   ├── analytics/
│   └── settings/
│       └── privacy/
├── api/                        # Next.js route handlers (BFF layer, thin proxy)
components/
├── ui/                         # design-system primitives
├── media/
├── library/
├── collections/
├── search/
├── librarian/
└── analytics/
lib/
├── api-client/                 # generated from OpenAPI (see API Integration doc)
├── hooks/
├── stores/
└── utils/
```

## 3. Layered Architecture
```
Pages/Routes (App Router)
   → Feature Components (media/, library/, librarian/...)
       → UI Primitives (design system)
   → Hooks (data fetching via TanStack Query + generated API client)
       → API Client (typed, generated from backend OpenAPI schema)
```
Feature components never call `fetch` directly — always through typed hooks, so
error handling, auth headers, and caching behavior stay consistent.

## 4. Backend-for-Frontend (BFF) Layer
A thin Next.js Route Handler layer proxies the FastAPI backend, primarily to:
- Attach the Supabase session JWT server-side (avoids exposing token handling
  logic to every client component)
- Enable streaming pass-through for `/v1/ai/chat` (Server-Sent Events / streaming
  response) to the browser

## 5. Rendering Strategy
| Route type | Strategy |
|---|---|
| Marketing/landing | Static (SSG) |
| Dashboard, Library, Media detail | Server Components for initial data + Client Components for interactivity |
| Librarian (AI chat) | Client Component with streaming (SSE) |
| Analytics | Server Component + client charts (hydrated) |

## 6. Streaming AI Responses
The Librarian chat UI consumes a streamed response (chunked tokens +
final `sources`/`actions` payload) via the Fetch `ReadableStream` API, rendering
tokens incrementally for perceived low latency (important given free-tier LLM
first-token latency, HLD/NFR-2).

## 7. Error & Loading Boundaries
- Each route segment defines `loading.tsx` and `error.tsx` (Next.js App Router
  convention) — including a distinct "waking up the librarian…" state for
  backend cold-starts (Infrastructure Design §5).

## 8. Module Boundaries
- `librarian/` never imports directly from `library/` internals — communicates
  only through shared hooks/types, keeping the AI chat feature independently
  testable and replaceable.

## 9. Environment Configuration
- Public config (`NEXT_PUBLIC_*`) for Supabase URL/anon key only; all secret keys
  stay server-side (Vercel encrypted env vars, free).
