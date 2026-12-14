# Stack reference · web

What the `ui` layer is built with and the rules it follows. `/j-flow-build` reads this file when that layer has tasks in `tasks.json`, and only then.

Read with it: `.specs/.conventions/web.md` (what this repo already does — observed state, never instructions), the `technical-spec.md` sections Frontend (component tree, state strategy), the layer's tasks in `tasks.json`, and `references/code-style.md`.

`DESIGN.md` is required for any UI work, and `packages/ui/src/` holds the components and tokens that already exist. Never hardcode colors, fonts or spacing: use the tokens defined in `DESIGN.md` and exposed via `packages/ui`.

## Stack

- **Language**: TypeScript (strict)
- **Framework**: React + Vite (TypeScript template)
- **Routing**: React Router
- **Server state**: React Query (`@tanstack/react-query`)
- **Client state**: Zustand (`zustand`) for global UI state
- **Forms**: react-hook-form + zod validation
- **Styling**: read `PRODUCT.md` `**Styling:**` field — `tailwind` (utility classes, `@tailwindcss/vite`, arbitrary-value classes like `bg-[var(--color-bg)]` for DESIGN.md tokens) or `plain-css` (hand-written CSS with `var(--color-*)` custom properties). Check `packages/ui` for existing design tokens either way.
- **Testing**: Vitest + React Testing Library
- **Storybook**: the version pinned in `packages/ui/package.json`, with controls and the a11y addon

## ui Layer Responsibilities

For each feature slice:
1. API client functions (typed, using project's ApiClient or fetch)
2. React Query hooks wrapping API calls
3. Zustand store slices for client-side state (if needed)
4. Form schemas (zod)
5. UI components with Storybook stories
6. Page/route component
7. Vitest unit tests for hooks and non-trivial components

## Storybook Story Pattern

```typescript
// {Component}.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { {Component} } from './{Component}';

const meta: Meta<typeof {Component}> = {
  component: {Component},
};
export default meta;

type Story = StoryObj<typeof {Component}>;

export const Default: Story = {
  args: { /* required props */ },
};

export const Loading: Story = {
  args: { isLoading: true },
};
```

## Rules

- Co-locate stories with components: `{Component}.stories.tsx` next to `{Component}.tsx`
- Every component exported from a feature has a story with Default + at least one variant
- Use design tokens from `packages/ui` — never hardcode colors
- No `any` type
- Components receive data via props, not direct API calls (hooks do fetching)
- Zustand: one store per domain slice, keep stores small and focused
