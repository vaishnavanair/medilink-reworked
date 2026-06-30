# MediLink OS

A production-grade healthcare operations platform powering a single-hospital deployment with role-specific dashboards, real-time clinical workflows, AI-assisted documentation, and financial operations.

## Vision

MediLink OS reimagines hospital operations as a cohesive, intelligent platform — replacing fragmented paper and legacy workflows with a unified digital experience that serves every role in the hospital ecosystem. From patient self-check-in at a kiosk to AI-generated clinical notes, real-time queue management, pharmacy dispensing, lab workflows, billing intelligence, and beyond — MediLink OS is the operating system for modern healthcare delivery.

## Goals

- Deliver a reliable, secure, HIPAA-compliant platform for a single hospital deployment.
- Provide seven role-optimized interfaces within a shared shell: Patient, Doctor, Admin, Nurse, Pharmacist, Cashier, and Lab Tech.
- Integrate AI capabilities — medical scribe, lab translation, clinical assessment, billing audit — directly into clinical workflows.
- Operate reliably with offline support, real-time updates, and graceful degradation.
- Maintain an immutable audit trail for every clinical action.

## Tech Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Frontend    | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Backend     | FastAPI, Python, uv               |
| Database    | PostgreSQL                        |
| AI          | Groq, OpenAI, Anthropic, pgvector |
| Real-time   | Pusher                            |
| Messaging   | Twilio (WhatsApp, SMS)            |
| Monitoring  | Sentry, Datadog / Grafana         |
| Infra       | Docker, GitHub Actions            |

## Repository Philosophy

This monorepo follows strict domain boundaries. Each application and package owns its area of responsibility. Shared code lives in `packages/` and is consumed by `apps/`. Documentation is co-located and maintained as source of truth alongside the codebase.

Architecture decisions are recorded as ADRs in `docs/architecture/`. All standards, conventions, and workflows are defined in `docs/standards/` and enforced through code review and automation.

## High-Level Architecture

```
medilink-os/
├── apps/
│   ├── web/          Next.js frontend with App Router
│   └── api/          FastAPI backend service
├── packages/
│   ├── ui/           Shared UI component library (shadcn/ui)
│   ├── shared/       Shared utilities and helpers
│   ├── types/        Shared TypeScript type definitions
│   └── config/       Shared ESLint, TypeScript, and other configs
├── docs/             Architecture, standards, requirements, sprints
├── scripts/          Build and maintenance scripts
└── infrastructure/   Docker, deployment, and infrastructure configs
```

The architecture follows a layered design: HTTP layer (routes, middleware, validation) → Service layer (business logic per domain) → Data access layer (database, cache, external services). Domains are organized around bounded contexts: Auth, Patient, Clinical, Pharmacy, Lab, Billing, Communication, Ward, Staff, Audit, and AI.

## Documentation Map

| Directory                  | Purpose                                    |
|----------------------------|--------------------------------------------|
| `docs/requirements/`       | Immutable source requirements              |
| `docs/architecture/`       | ADRs, overview, system design, diagrams    |
| `docs/standards/`          | Coding conventions per technology          |
| `docs/project/`            | Definition of done, glossary, issue labels |
| `docs/git/`                | Git branching and workflow                 |
| `docs/releases/`           | Release process and versioning             |
| `docs/engineering/`        | Engineering principles                     |
| `docs/sprints/`            | Sprint plans and retrospectives            |
| `docs/api/`                | API reference and usage                    |
| `docs/deployment/`         | Deployment guides and runbooks             |
| `docs/security/`           | Security policies and procedures           |

## Development Lifecycle

1. Requirements defined in `docs/requirements/` (immutable)
2. Architecture recorded in ADRs
3. Implementation follows standards in `docs/standards/` and principles in `docs/engineering/`
4. Work adheres to project governance (`docs/project/`)
5. Code reviewed against CONTRIBUTING.md and definition-of-done
6. Changes documented in CHANGELOG.md
7. Sprint progress tracked in PROJECT_STATUS.md

## Repository Structure

```
apps/                   Application entry points
  web/                  Next.js frontend
  api/                  FastAPI backend
packages/               Shared libraries
  ui/                   Component library
  shared/               Utilities and helpers
  types/                Type definitions
  config/               Shared configurations
docs/                   Project documentation
  requirements/         Source requirements (immutable)
  architecture/         ADRs and system design
  standards/            Coding conventions
  sprints/              Sprint plans
  api/                  API documentation
  deployment/           Deployment guides
  security/             Security documentation
.github/                GitHub workflows and templates
scripts/                Automation and tooling
infrastructure/         Docker and deployment configs
```

## Current Project Status

| Aspect           | Status                                       |
|------------------|----------------------------------------------|
| Foundation       | In progress (Iteration 1)                    |
| Framework Setup  | Not started                                  |
| Database         | Not started                                  |
| Authentication   | Not started                                  |
| Business Logic   | Not started                                  |
| UI               | Not started                                  |
| AI               | Not started                                  |

See [PROJECT_STATUS.md](./PROJECT_STATUS.md) for detailed tracking.

## Future Milestones

- M1: Foundation — Repository structure, documentation, standards
- M2: Tooling — Package managers, linting, CI pipelines
- M3: Infrastructure — Docker, deployment configuration
- M4: Database — Schema, migrations, seed data
- M5: Authentication — Login, registration, RBAC, SSO
- M6: Backend Core — Service layer, API routes, validation
- M7: Frontend Foundation — Shell layout, navigation, design system
- M8-M14: Domain modules — Patient, Doctor, Lab, Pharmacy, Billing, Admin, AI
- M15: Production Release — Hardening, monitoring, deployment

See [ROADMAP.md](./ROADMAP.md) for the complete milestone plan.
