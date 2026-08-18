# Personal Media Graph Platform — Full Documentation Set

A personal media database + intelligent librarian + discovery engine unifying
movies, TV, books, music, podcasts and more into one Media Graph, with a
RAG-powered AI assistant grounded in the user's own library.

**Design constraint applied throughout every document: $0 infrastructure cost.**
Every technology choice (hosting, database, vector search, cache/queue, auth,
object storage, LLM/embeddings, CI/CD, monitoring) uses a genuinely free tier —
see `08-Infrastructure-Design.md` for the full component-by-component mapping
and upgrade triggers.

## Document Index

| # | File | Covers |
|---|---|---|
| 1 | 01-Product-Specification-PRD.md | What exactly is being built, vision, goals, users |
| 2 | 02-Software-Requirements-Specification-SRS.md | Functional & non-functional requirements |
| 3 | 03-System-Architecture-HLD.md | Major components & how they interact |
| 4 | 04-Low-Level-Design-TDS.md | Detailed backend/component mechanics |
| 5 | 05-Database-Design.md | Schema, tables, pgvector, RLS |
| 6 | 06-API-Specification.md | Full REST API surface |
| 7 | 07-Security-Design.md | AuthN/AuthZ, tenant isolation, LLM security |
| 8 | 08-Infrastructure-Design.md | Free-tier stack mapping & scaling triggers |
| 9 | 09-Testing-Strategy.md | Backend test pyramid, AI/RAG testing |
| 10 | 10-Deployment-CICD-Specification.md | GitHub Actions → Render/Vercel free deploys |
| 11 | 11-Observability-Operations.md | Logging, metrics, AI pipeline observability |
| 12 | 12-Architecture-Decision-Records-ADRs.md | Why key technical decisions were made |
| 13 | 13-Frontend-Architecture.md | Next.js app structure & layering |
| 14 | 14-UIUX-Design-Specification.md | Screens, flows, interaction patterns |
| 15 | 15-Frontend-Component-Architecture.md | Component layers & composition rules |
| 16 | 16-Frontend-State-Management-Design.md | Server vs. client vs. URL state |
| 17 | 17-Frontend-Routing-Navigation-Specification.md | Routes, auth guards, deep linking |
| 18 | 18-Frontend-DataAPI-Integration-Design.md | Typed API client, caching, streaming |
| 19 | 19-Frontend-Design-System.md | Tokens, typography, component catalog |
| 20 | 20-Frontend-Performance-Strategy.md | Budgets, rendering & caching strategy |
| 21 | 21-Frontend-Accessibility-Specification.md | WCAG 2.1 AA approach & tooling |
| 22 | 22-Frontend-Testing-Strategy.md | Unit/integration/E2E/a11y test approach |

## How These Documents Relate
- The **Product Spec (1)** drives the **SRS (2)**, which drives the **HLD (3)**
  and **LLD (4)**.
- **Database Design (5)**, **API Spec (6)** and **Security Design (7)** are the
  concrete backend contracts referenced by every other backend doc.
- **Infrastructure Design (8)** is the single source of truth for "which free
  service does X" — every other doc references it rather than repeating it.
- **ADRs (12)** capture the *why* behind decisions made across docs 3–8.
- Docs **13–22** mirror the same structure on the frontend, starting from
  architecture and narrowing to components, state, routing, data integration,
  design system, performance, accessibility and testing.

## Suggested Reading Order
For a new contributor: 1 → 2 → 3 → 12 → 8 → (5, 6, 7, 4 as needed) → 13 → 14 →
(15–22 as needed).
