# React Coding Standards

## Component Architecture

- Components are organized by domain and reusability:
  - `components/ui/` — Design system primitives (Button, Card, Badge, Modal, etc.)
  - `components/layout/` — Shell components (Sidebar, Topbar, OfflineBanner)
  - `components/features/` — Domain-specific feature components
  - `components/forms/` — Form components (VitalsForm, ConsentForm, PatientSearch)
  - `components/charts/` — Data visualization components
- Each component directory contains: `ComponentName.tsx`, optionally `ComponentName.test.tsx`.

## Naming Conventions

| Construct          | Convention        | Example                    |
|--------------------|-------------------|----------------------------|
| Component files    | PascalCase        | `PatientCard.tsx`          |
| Component functions| PascalCase        | `function PatientCard()`   |
| Props interfaces   | ComponentName + Props | `PatientCardProps`    |
| Custom hooks       | use + camelCase   | `usePatientQueue()`        |
| Utility files      | kebab-case        | `format-date.ts`           |

## Component Structure

- Use function components with hooks.
- Use `'use client'` directive for interactive components.
- Server components by default (Next.js App Router).
- Colocate state management hooks with component usage.
- Extract reusable logic into custom hooks.

## State Management

- **Server state:** TanStack React Query for fetching, caching, and optimistic updates.
- **Client state:** Zustand for UI state (active tab, modal state, sidebar).
- **Form state:** React Hook Form with Zod validation.
- **Real-time state:** Pusher events invalidate React Query caches.
- Avoid prop drilling — use composition and context where appropriate.

## Styling

- Tailwind CSS utility classes for all styling.
- shadcn/ui components as the design system foundation.
- CSS custom properties for design tokens (colors, spacing, typography).
- No CSS modules or styled-components unless unavoidable.
- Responsive design using Tailwind breakpoint prefixes.

## Performance

- Use `React.memo` for expensive list items.
- Use `useMemo` and `useCallback` only when profiling shows a need.
- Dynamic imports with `next/dynamic` for heavy components (charts, AI panels).
- Virtual scrolling for long lists via `@tanstack/virtual` or `react-window`.
- Image optimization with `next/image`.
- Font subsetting for variable fonts.

## Accessibility

- All interactive elements must be keyboard accessible.
- Forms must have associated `<label>` elements.
- Icons must have `aria-hidden="true"` or accessible labels.
- Color is never the sole indicator of status.
- Error messages linked to inputs via `aria-describedby`.
- Skip-to-content link at the top of every page.
- Focus traps in modals and drawers.
- Respect `prefers-reduced-motion` for animations.

## Testing Expectations

- React Testing Library for component tests.
- Test user behavior, not implementation.
- Test all states: loading, empty, error, success.
- Accessibility checks with jest-axe.
- Storybook (if used) for visual component documentation.

## Review Expectations

- No unnecessary re-renders from inline callbacks or objects.
- Hooks follow the rules of hooks.
- Error boundaries are in place for async operations.
- Loading, empty, and error states are handled for every data-dependent view.
- Forms disable submit while invalid or submitting.
