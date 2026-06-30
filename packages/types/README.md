# @medilink/types — Shared Type Definitions

## Purpose

The types package contains TypeScript type definitions shared between the frontend and backend. It provides a single source of truth for domain model types, API request/response types, event payload types, and AI input/output schemas.

## Future Contents

- `src/api.ts` — Request and response types for all API endpoints.
- `src/models.ts` — Domain model types aligned with the database schema.
- `src/events.ts` — Pusher event payload types.
- `src/ai.ts` — AI service input/output schemas.
- `src/common.ts` — Shared utility types (pagination, error response, etc.).

## Ownership

Platform team.

## Dependencies

TypeScript only. Consumed by both `@medilink/web` and `@medilink/api`.
