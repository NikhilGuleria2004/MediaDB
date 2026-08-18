# Frontend Testing Strategy

## 1. Test Levels & Tools (All Free/Open-Source)
| Level | Tool | Scope |
|---|---|---|
| Unit | Vitest + React Testing Library | Primitives, composite components, hooks (pure logic) |
| Component/Visual | Storybook + `@storybook/test` + Chromatic-free-tier or manual visual review | Design System components, interaction states |
| Integration | React Testing Library + MSW (Mock Service Worker) | Feature blocks against a mocked API layer matching the OpenAPI contract |
| E2E | Playwright | Full user journeys against a real staging deploy |
| Accessibility | `@axe-core/react`, `@axe-core/playwright` | Automated a11y regressions (see Accessibility Spec §2) |
| Contract | `openapi-typescript` diff check in CI | Prevents frontend/backend type drift |

## 2. Unit Testing Conventions
- Every primitive (`RatingControl`, `TagInput`, etc.) has a co-located test file
  covering: default render, keyboard interaction, disabled/error states.
- Hooks tested with `@testing-library/react-hooks` pattern (via RTQ's
  `renderHook`), mocking the typed API client.

## 3. Mocking Strategy
- **MSW** intercepts network calls at the service-worker/node level using
  handlers generated to match the OpenAPI schema — the same contract source of
  truth used for the typed client (Data/API Integration §1), so mocks can't
  silently drift from the real API shape.
- AI streaming responses mocked via a fixture chunk sequence to test the
  incremental-render reducer deterministically (Frontend Architecture §6).

## 4. Integration Test Scenarios (Feature Blocks)
- `LibraryGrid` renders, filters, and optimistically updates on rating change,
  then reconciles with server response (State Management §4).
- `AIActionCard` blocks cache invalidation until explicit confirm (ADR-009
  regression guard).
- `ImportPreviewTable` correctly reflects reconciliation decisions before commit.

## 5. E2E Journeys (Playwright, mirrors Testing Strategy §6, frontend-owned specifics)
1. Auth flow: signup → session persisted → protected route access
2. Search (lexical + natural language) → add to library → rate
3. Librarian chat: ask a question → verify streamed answer renders → verify
   sources panel expands → verify a proposed action requires explicit confirm
4. Spoiler toggle changes chat behavior on a re-asked question
5. Privacy settings: disabling "private notes" access is reflected in the next
   Librarian answer's available context (verified via mocked backend assertion
   in staging, not by leaking real content)
6. Responsive/mobile viewport smoke pass for all critical journeys above

## 6. Visual Regression
Storybook stories for every Design System component serve as the visual
regression baseline; free-tier Chromatic (or manual PR screenshot review if
Chromatic's free quota is insufficient) catches unintended styling drift.

## 7. CI Integration
Frontend test suite (unit + integration + a11y + contract check) runs on every
PR (GitHub Actions, free — see Deployment/CI-CD Spec §2); Playwright E2E runs
against the Vercel preview deployment URL generated for that PR, so E2E always
tests real deployed code, not just localhost.

## 8. Flake Management
Playwright tests use auto-waiting assertions (no arbitrary `sleep`s); network
calls are mocked (MSW) in integration tests and hit real (free-tier) staging
services only in E2E, with retries (`retries: 2` in CI) to absorb free-tier
cold-start variance without masking genuine failures (tracked via Observability
Sentry integration on the staging environment).
