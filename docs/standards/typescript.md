# TypeScript Coding Standards

## Naming Conventions

| Construct         | Convention        | Example                 |
|-------------------|-------------------|-------------------------|
| Files             | kebab-case        | `auth-service.ts`       |
| Component files   | PascalCase        | `PatientCard.tsx`       |
| Interfaces        | PascalCase, I prefix optional | `UserProfile` |
| Types             | PascalCase        | `ApiResponse<T>`        |
| Enums             | PascalCase        | `VisitStatus`           |
| Functions         | camelCase         | `getPatientById()`      |
| Variables         | camelCase         | `visitQueue`            |
| Constants         | UPPER_SNAKE_CASE  | `MAX_RETRY_COUNT`       |
| Private fields    | # prefix          | `#cache = new Map()`    |

## Folder Conventions

```
src/
├── app/              Next.js App Router pages and API routes
├── components/       Shared UI components
├── features/         Domain-specific feature components
├── hooks/            Shared React hooks
├── lib/              Core utilities, clients, and helpers
├── services/         Business logic services
├── stores/           Zustand state stores
├── types/            Shared type definitions
├── validation/       Zod schemas
└── utils/            Pure utility functions
```

## Formatting

- 2-space indentation.
- Semicolons required.
- Single quotes for strings (except JSX attributes).
- Trailing commas in multiline objects and arrays.
- 100-character line width.
- Import ordering: external → internal, absolute → relative.

## TypeScript Configuration

- `strict: true` in all tsconfig files.
- No `any` — use `unknown` with type guards.
- Prefer interfaces for object shapes; use types for unions, intersections, and utility types.
- Use `z.infer<typeof schema>` for Zod-inferred types.
- Explicit return types on public functions.
- Declare function signatures before implementation.

## Comments

- Comments explain why, not what. Code should be self-documenting for mechanics.
- Use JSDoc for public API surfaces.
- Inline comments for non-obvious business rules, performance considerations, or edge cases.
- TODO comments are not permitted in committed code.
- Deprecation markers use `@deprecated` JSDoc tag.

## Testing Expectations

- Vitest or Jest for unit and integration tests.
- Test files co-located with source: `service.ts` → `service.test.ts`.
- Test business logic, not implementation details.
- Mock external services (database, AI, Pusher).
- Minimum 80% coverage for service layer.
- AI response validation tests for prompt outputs.

## Review Expectations

- Type correctness verified — no implicit `any`.
- Error handling is explicit — no unhandled promise rejections.
- Validation schemas exist for all API inputs.
- No console.log in production code.
- Shared types are extracted to `packages/types` when used across packages.
