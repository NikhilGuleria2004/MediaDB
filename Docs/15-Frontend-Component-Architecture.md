# Frontend Component Architecture

## 1. Component Layering
```
Primitives (ui/)        → Button, Input, Card, Badge, Avatar, Rating, Skeleton
Composite (media/, etc) → MediaCard, MediaGrid, RatingControl, TagInput
Feature Blocks          → LibraryFilterBar, LibrarianMessage, AIActionCard
Page Compositions       → app/(app)/media/[id]/page.tsx composes many of the above
```

## 2. Composition Rules
- Primitives accept no domain-specific props (no `MediaItem` types in `ui/`).
- Composite components accept typed domain models (from the generated API
  client types) and compose primitives only.
- Feature Blocks may use hooks (data fetching, mutations) — Primitives/Composite
  components stay presentational/stateless where possible (props in, JSX out).

## 3. Key Reusable Components
| Component | Responsibility |
|---|---|
| `MediaCard` | Poster/cover, title, type badge, quick-rate control; used in grids, search results, collections |
| `MediaTypeIcon` | Consistent iconography across movie/book/album/podcast/etc. |
| `RatingControl` | 1–10 rating input, optimistic update via mutation hook |
| `TagInput` | Autocomplete against existing user tags |
| `SourceCitationList` | Renders the AI `sources[]` array as expandable evidence chips |
| `AIActionCard` | Renders a pending AI-proposed mutation with Accept/Reject |
| `SpoilerToggle` | Per-conversation spoiler_level control |
| `TasteAffinityChart` | Reusable chart for genre/theme/style scores (analytics + dashboard) |
| `ProviderBadge` | Shows metadata provenance (TMDB/Open Library/Spotify icon) |
| `ImportPreviewTable` | Reconciliation UI shared across CSV/Letterboxd/Goodreads/Spotify import flows |

## 4. Composition Pattern Example
```tsx
// Feature block composing primitives + composite components
function LibraryGrid({ filters }: { filters: LibraryFilters }) {
  const { data, isLoading } = useLibrary(filters);
  if (isLoading) return <MediaGridSkeleton />;
  return (
    <MediaGrid>
      {data.items.map((item) => (
        <MediaCard key={item.id} media={item} action={<RatingControl mediaId={item.id} />} />
      ))}
    </MediaGrid>
  );
}
```

## 5. Variant/Slot Pattern
Components like `MediaCard` accept an `action` slot (React node) rather than
branching internally on context (search result vs. library vs. collection),
keeping one component reusable across all three surfaces instead of forking.

## 6. Naming & File Conventions
- One component per file, colocated `Component.tsx` + `Component.test.tsx` +
  optional `Component.stories.tsx` (Storybook — free/open-source, used for the
  design system doc's living component catalog).

## 7. Accessibility Baseline in Components
Every interactive primitive (Button, RatingControl, TagInput) implements
keyboard operability and ARIA roles at the primitive level, so feature-level
composition inherits accessibility for free (detailed in Accessibility Spec).
