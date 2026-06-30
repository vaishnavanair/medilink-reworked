# @medilink/web — Frontend Application

## Purpose

The web application is the primary user interface for MediLink OS. It serves seven role-specific dashboards within a shared Next.js App Router shell: Patient, Doctor, Admin, Nurse, Pharmacist, Cashier, and Lab Tech.

## Future Contents

- `src/app/` — Next.js App Router pages and API routes, organized by role-based route groups.
- `src/components/` — Shared UI components, layout shell, feature components, form components, and chart components.
- `src/hooks/` — Shared React hooks for auth, queues, metrics, permissions, and real-time subscriptions.
- `src/stores/` — Zustand state stores for client-side UI state.
- `src/lib/` — API client, validation schemas, Pusher client, and offline sync utilities.
- `src/types/` — Application-specific TypeScript type definitions.

## Ownership

Frontend team.

## Tech Stack

Next.js, TypeScript, Tailwind CSS, shadcn/ui, Zustand, TanStack Query, Pusher JS, Framer Motion, Recharts, React Hook Form, Zod.
