# Observability & Operations

## 1. Goals
Full visibility into both conventional API health and the AI/RAG pipeline
specifically, using only free-tier tooling.

## 2. Structured Logging
- All services emit structured JSON logs (`structlog`, free) with correlation IDs
  (`request_id`, `conversation_id` for AI chat) propagated end-to-end.
- Logs shipped to Render/Fly.io's built-in log viewer (free, limited retention)
  and optionally forwarded to **Better Stack free tier** for longer retention and
  search.

## 3. Error Tracking
- **Sentry Free (Developer) Tier** integrated in both FastAPI (via `sentry-sdk`)
  and Next.js (via `@sentry/nextjs`) — 5,000 events/month free, sufficient at
  MVP scale, with alerting on new error types.

## 4. Metrics
Instrumented via `prometheus-fastapi-instrumentator` (free) exposing `/metrics`,
scraped by **Grafana Cloud Free Tier** (10k series / 14-day retention):
- Request latency (p50/p95/p99) per route
- Error rate per route
- DB query latency
- Cache hit ratio (Upstash Redis)
- Background job queue depth & processing latency
- External provider call latency & error rate (per provider)

## 5. AI Pipeline-Specific Observability
Every `/v1/ai/*` interaction logs (to a dedicated `ai_interactions` table, plus
metrics):
| Field | Purpose |
|---|---|
| query | what was asked (PII-scrubbed if needed) |
| retrieved_document_ids | which chunks fed the answer |
| model + prompt_version | reproducibility |
| latency_ms | performance |
| tokens_in / tokens_out | cost/quota tracking, even on free tiers |
| cost_estimate | $0 on free tier, but tracked for when paid tiers are introduced |
| user_feedback | thumbs up/down captured from UI, feeds Evaluation Framework |

Dashboards (Grafana free tier) visualize: retrieval count trend, average
relevance score, LLM error/rate-limit rate, feedback ratio over time.

## 6. Privacy-Aware Logging
- Full-text private notes/reviews are **never** written to logs or Sentry events;
  only IDs and metadata are logged. Log scrubbing middleware redacts known
  sensitive fields before emission (enforced by unit test).

## 7. Alerting (Free Tier)
- Sentry free tier email/Slack alerts on new error types or error-rate spikes.
- Grafana Cloud free tier supports basic alert rules (e.g., p95 latency > NFR
  threshold, queue depth growing unbounded, LLM 429 rate > threshold) routed to
  email/Slack webhook (free).
- A free GitHub Actions scheduled workflow performs synthetic health checks
  (`/healthz`, `/v1/ai/chat` smoke query) every N minutes and opens a GitHub
  Issue automatically on failure (zero-cost incident trail).

## 8. Operational Runbooks (summary — see Ops wiki for full detail)
- **LLM provider rate-limited**: router automatically fails over to secondary
  free-tier provider (Infrastructure Design §2); on-call checks Grafana dashboard
  for sustained degradation.
- **Free-tier quota near exhaustion** (Supabase/Upstash/LLM): triggers documented
  in Infrastructure Design §6; operator prunes data or temporarily throttles
  non-critical background jobs (e.g., pause `taste_profile` recompute).
- **Cold-start latency complaints**: verify the keep-warm GitHub Action is still
  running (Infrastructure Design §5).

## 9. Data Retention
- `ai_interactions` retained 90 days by default (configurable), then aggregated
  into anonymized metrics and purged — keeps free-tier DB storage in check while
  preserving evaluation signal.
