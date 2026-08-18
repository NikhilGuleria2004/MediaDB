# Frontend Performance Strategy

## 1. Performance Budgets
| Metric | Target |
|---|---|
| LCP (Largest Contentful Paint) | < 2.5s on 4G |
| INP (Interaction to Next Paint) | < 200ms |
| CLS (Cumulative Layout Shift) | < 0.1 |
| JS bundle (initial route) | < 200KB gzipped |
| AI chat first token | < 3s (accounting for free-tier backend cold start, see Infra §5) |

## 2. Rendering Strategy
- Server Components by default for data-heavy, mostly-static views (media
  detail, dashboard shell) — ships less JS to the client.
- Client Components only where interactivity is required (rating controls,
  chat, filters) — kept as small, leaf-level components (Component Architecture
  §2) to minimize hydration cost.

## 3. Image Optimization
- `next/image` (free, built into Next.js/Vercel) for all cover art/posters —
  automatic responsive sizing, lazy loading, and modern format (AVIF/WebP)
  negotiation, served via Vercel's free-tier image optimization allowance.
- Poster images proxied/cached rather than hot-linked directly from providers
  where their terms allow, reducing redundant external requests.

## 4. Data Fetching Performance
- Server Components fetch initial page data directly (no client-side waterfall
  for first paint).
- TanStack Query `prefetchQuery` on hover/link-intent for library → media
  detail navigation, making the next click feel instant.
- Search-as-you-type is debounced (250ms) and cancels in-flight requests
  (`AbortController`) to avoid wasted calls against rate-limited free-tier
  backend/LLM quotas.

## 5. Code Splitting
- Route-based splitting is automatic (Next.js App Router).
- Heavy, rarely-used views (`analytics` charts, `import` wizard) are
  dynamically imported (`next/dynamic`) so their bundle cost isn't paid by users
  who never visit them.

## 6. AI Chat-Specific Performance
- Streaming responses (Data/API Integration §3) render tokens as they arrive
  rather than waiting for the full response — perceived latency matters more
  than raw latency given free-tier LLM variability.
- Conversation history virtualized (render only visible messages) for long
  Librarian threads.

## 7. Caching & CDN
- Vercel's free-tier edge network caches static assets and statically generated
  marketing pages globally at no extra cost.
- `Cache-Control` headers set appropriately on public catalog data proxied
  through the BFF (media metadata is largely immutable per version, API Spec).

## 8. Monitoring Performance in Production
- Vercel Analytics (free tier, basic Web Vitals) tracks real-user LCP/INP/CLS
  trends without additional cost; regressions cross-referenced against recent
  deploys in the CI/CD pipeline.
