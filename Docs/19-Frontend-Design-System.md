# Frontend Design System

## 1. Foundations
- **Base tooling**: Tailwind CSS (free) with a custom design-token config;
  `shadcn/ui` (free, copy-in component source, no license cost) as the
  accessible primitive baseline, themed to the product's tokens.

## 2. Design Tokens
```css
:root {
  /* Color — dark-first, media-poster-friendly neutral palette */
  --color-bg: #0b0b0d;
  --color-surface: #17171a;
  --color-surface-raised: #212124;
  --color-border: #2a2a2e;
  --color-text-primary: #f4f4f5;
  --color-text-secondary: #a1a1aa;
  --color-accent: #6366f1;        /* Librarian / AI accent */
  --color-accent-muted: #4338ca;
  --color-success: #22c55e;
  --color-warning: #eab308;
  --color-danger: #ef4444;

  /* Media-type accent colors (badges, icons) */
  --color-movie: #f97316;
  --color-book: #06b6d4;
  --color-music: #ec4899;
  --color-podcast: #84cc16;

  /* Spacing scale (4px base) */
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
  --space-6: 24px; --space-8: 32px; --space-12: 48px;

  /* Radius */
  --radius-sm: 6px; --radius-md: 10px; --radius-lg: 16px;

  /* Typography */
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-serif: 'Source Serif 4', serif;   /* used for review/note reading contexts */
}
```

## 3. Typography Scale
| Token | Size / Line-height | Usage |
|---|---|---|
| `display` | 36px/44px, semibold | Dashboard hero, item title on detail page |
| `heading-1` | 28px/36px | Section headers |
| `heading-2` | 20px/28px | Card group headers |
| `body` | 16px/24px | Default UI text |
| `body-sm` | 14px/20px | Secondary/meta text |
| `caption` | 12px/16px | Badges, timestamps, provenance labels |

## 4. Core Primitives Catalog (Storybook, free)
Button (primary/secondary/ghost/destructive), Input, Select, Textarea, Checkbox,
Toggle, Badge, Avatar, Card, Tabs, Tooltip, Dialog/Sheet, Toast, Skeleton,
RatingControl, StarDisplay, Chip/TagPill, ProgressBar, Chart primitives
(wrapping Recharts, free).

## 5. Media-Type Visual Language
Each media type gets a consistent color + icon pairing (token table §2) applied
uniformly across `MediaTypeIcon`, `MediaCard` type badge, and analytics charts —
so a user learns to recognize "this is a book" at a glance regardless of screen.

## 6. AI Surface Visual Language
The Librarian/AI surfaces (chat bubbles, source citations, AI-proposed action
cards) consistently use `--color-accent` and a distinct rounded "assistant"
bubble shape, visually distinguishing AI-generated content/actions from
user-authored content everywhere in the app (dashboard insights, item detail AI
panel, chat) — reinforcing the transparency principle from UI/UX Spec §1.

## 7. Iconography
`lucide-react` (free, open-source) icon set used throughout for consistency and
zero licensing cost.

## 8. Dark/Light Mode
Dark-first (media-poster artwork reads best on dark surfaces), with a light
theme token set maintained in parallel and toggle persisted as a UI preference
(non-sensitive `localStorage` use, per State Management Design §7).
