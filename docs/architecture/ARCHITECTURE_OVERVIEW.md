# Architecture Overview

## Monorepo Philosophy

MediLink OS uses a monorepo to centralize all code, configuration, and documentation in a single version-controlled repository. This approach provides:

- **Single source of truth** — one repository for all code, reducing coordination overhead.
- **Atomic changes** — cross-cutting changes (schema + API + frontend) land in a single commit.
- **Shared tooling** — ESLint, TypeScript, and formatting configurations are defined once and consumed by all packages.
- **Simplified dependency management** — shared packages are versioned together, eliminating cross-repository versioning issues.
- **Unified CI** — one pipeline builds, lints, and tests all components together.

## Layered Architecture

The system follows a layered architecture that separates concerns across three primary tiers:

```
┌─────────────────────────────────────────────┐
│              Presentation Layer               │
│  (Next.js App Router, React Components, UI)   │
├─────────────────────────────────────────────┤
│               Service Layer                   │
│  (Domain Services, Business Logic, AI/LLM)    │
├─────────────────────────────────────────────┤
│              Data Access Layer                 │
│  (Database, Cache, External APIs, Storage)    │
└─────────────────────────────────────────────┘
```

### Presentation Layer

The frontend is built with Next.js App Router and serves role-specific interfaces. Each user role receives a dedicated dashboard within a shared shell layout. The presentation layer handles routing, state management, user interaction, and real-time updates via Pusher WebSocket channels.

### Service Layer

Domain services encapsulate business logic and are organized around bounded contexts. Each service is responsible for a specific domain (Patient, Visit, Clinical, Pharmacy, Lab, Billing, etc.) and exposes a clean API to the HTTP layer. The AI platform is a cross-cutting service that provides LLM inference, prompt management, and model routing to all domains.

### Data Access Layer

PostgreSQL serves as the primary data store with Prisma ORM providing type-safe query access. Redis provides caching, rate limiting, and session storage. Object storage (S3-compatible) handles file uploads. External service clients (Pusher, Twilio, Groq, Sentry) are isolated behind adapter interfaces.

## Domain-Driven Modular Structure

The codebase is organized around domain boundaries rather than technical layers. Each domain module in the service layer contains:

- Service class with business logic
- Validation schemas
- Type definitions
- Domain-specific utilities

Domains communicate through an internal event bus, not through direct service-to-service calls. This decouples modules and enables independent evolution.

### Domain Boundaries

| Domain        | Responsibility                                      |
|---------------|-----------------------------------------------------|
| Auth          | Identity, authentication, sessions, RBAC            |
| Patient       | Patient records, demographics, search               |
| Clinical      | Visits, SOAP notes, AI scribe, consultations        |
| Pharmacy      | Prescriptions, dispensing, inventory, DDI           |
| Lab           | Lab orders, specimen tracking, results, AI reports  |
| Billing       | Claims, payments, charge aggregation, AI audit      |
| Communication | Messaging, WhatsApp/SMS/email, webhooks             |
| Ward          | Beds, discharge, housekeeping, transporters         |
| Staff         | Roster, shifts, scheduling, attendance              |
| Audit         | Immutable audit log, compliance, retention          |
| Metrics       | Operational KPIs, daily snapshots, trending         |
| AI            | LLM orchestration, prompts, model routing, caching  |

## Dependency Direction

Dependencies flow inward: Presentation → Service → Data Access. No layer depends on the layer above it.

- **Apps** depend on **packages** but not on other apps.
- **Packages** depend only on other packages (ui → shared, types).
- **Documentation** is co-located and does not create runtime dependencies.

```
apps/web ──► packages/ui ──► packages/types
apps/api ──► packages/shared ──► packages/config
```

## Folder Ownership

| Path              | Ownership                                  |
|-------------------|--------------------------------------------|
| `apps/web/`       | Frontend team — all UI and client logic    |
| `apps/api/`       | Backend team — all API and service logic   |
| `packages/ui/`    | Design system team — shared components     |
| `packages/shared/`| Platform team — cross-cutting utilities    |
| `packages/types/` | Platform team — shared type definitions    |
| `packages/config/`| Platform team — shared config presets      |
| `docs/`           | All teams — documented alongside code      |
| `scripts/`        | Platform team — automation and tooling     |
| `infrastructure/` | DevOps team — deployment and infrastructure|

## Future Scalability

The architecture is designed to scale along several dimensions:

- **Horizontal scaling:** The API layer is stateless and can be replicated behind a load balancer. Rate limiting moves from in-memory to Redis for distributed state.
- **Domain extraction:** If a domain grows too large, it can be extracted into its own service without changing the overall architecture pattern.
- **Multi-tenancy:** Row-level security in PostgreSQL supports future multi-hospital deployments via `hospitalId` column injection.
- **Offline resilience:** Service Worker caching and IndexedDB mutation queues enable offline operation with auto-sync on reconnect.
- **AI scaling:** Model routing enables cost optimization — simple tasks use small/cheap models, complex tasks use larger models. Caching reduces redundant AI calls.

## Future Deployment Strategy

The deployment strategy will use Docker containers orchestrated through a container management platform. The frontend serves static assets and server-rendered pages. The API runs as a separate service with horizontal auto-scaling. PostgreSQL runs as a managed service with automated backups, point-in-time recovery, and connection pooling. Redis provides caching and session storage. All services include health check endpoints and structured logging for observability.
