# Frontend Accessibility Specification

## 1. Standard
Target **WCAG 2.1 Level AA** across all authenticated app surfaces and marketing
pages, verified via free tooling only (no paid accessibility audit service
required for baseline compliance).

## 2. Tooling (Free)
- `eslint-plugin-jsx-a11y` — lint-time checks in CI (Testing Strategy §1)
- `@axe-core/react` — runtime accessibility warnings in development
- Playwright + `@axe-core/playwright` — automated accessibility assertions in
  E2E tests (Testing Strategy §6) for critical flows (library, media detail,
  librarian chat, import wizard)
- Manual keyboard-only and screen reader (VoiceOver/NVDA, both free) pass before
  each major release

## 3. Requirements by Area
### 3.1 Color & Contrast
- All text meets 4.5:1 contrast minimum (3:1 for large text) against the
  dark-first token palette (Design System §2) — verified via automated contrast
  checks in Storybook a11y addon (free).
- Media-type accent colors (§5 Design System) are never the *sole* differentiator
  — always paired with icon + text label.

### 3.2 Keyboard Navigation
- Every interactive element (RatingControl, TagInput, MediaCard action slot,
  AIActionCard accept/reject) is reachable and operable via keyboard alone, with
  visible focus rings using `--color-accent`.
- Command palette / global search (Routing Spec §4) fully keyboard-operable
  (`Cmd+K` open, arrow-key navigation, `Esc` close).

### 3.3 Screen Reader Support
- Semantic HTML first (`<nav>`, `<main>`, `<article>` for MediaCard, `<button>`
  not `<div onClick>`).
- `aria-live="polite"` region for streaming AI chat responses, so screen reader
  users get incremental updates without being flooded per-token.
- `aria-label`s for icon-only controls (favorite toggle, media-type icons).

### 3.4 Forms
- Import wizard, rating/note inputs, privacy settings all have programmatically
  associated labels, inline error messaging tied via `aria-describedby`, and
  clear success/failure announcements.

### 3.5 AI-Specific Accessibility
- Source citation panels and AI-proposed action cards are structured so their
  accept/reject actions are unambiguous to assistive tech (distinct accessible
  names, not just icon buttons).
- Spoiler toggle state is announced on change.

### 3.6 Motion
- Respect `prefers-reduced-motion`: streaming text and transition animations
  degrade to instant/near-instant updates for users who request reduced motion.

## 4. Testing Cadence
- Automated a11y checks run on every PR (CI gate, Testing Strategy §9).
- Manual audit checklist run before each `main` release; issues logged and
  triaged like any other bug — no severity downgrade for accessibility defects.
