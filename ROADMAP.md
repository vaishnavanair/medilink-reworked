# MediLink OS — Roadmap

## Milestone Overview

| #  | Milestone           | Dependencies     | Target   |
|----|---------------------|------------------|----------|
| M1 | Foundation          | None             | Current  |
| M2 | Tooling             | M1               | Sprint 2 |
| M3 | Infrastructure      | M2               | Sprint 3 |
| M4 | Database            | M3               | Sprint 4 |
| M5 | Authentication      | M4               | Sprint 5 |
| M6 | Backend Core        | M4, M5           | Sprint 6 |
| M7 | Frontend Foundation | M2               | Sprint 6 |
| M8 | Patient Module      | M6, M7           | Sprint 7 |
| M9 | Doctor Module       | M6, M7           | Sprint 8 |
| M10| Laboratory          | M6, M7           | Sprint 9 |
| M11| Pharmacy            | M6, M7           | Sprint 9 |
| M12| Billing             | M6, M7           | Sprint 10|
| M13| Administration      | M6, M7           | Sprint 11|
| M14| AI Platform         | M6               | Sprint 12|
| M15| Production Release  | All above        | Sprint 14|

---

## M1 — Foundation

**Objective:** Establish the repository structure, documentation, and engineering standards that govern all future development.

**Deliverables:**
- Monorepo directory structure with apps, packages, docs, and infrastructure folders
- Project README, roadmap, status tracker, changelog, and contribution guide
- Architecture documentation including ADRs
- Coding standards for TypeScript, Python, React, database, API, Git, and documentation
- Sprint 01 plan
- GitHub templates for issues and pull requests
- Root configuration files (.editorconfig, .gitignore, .gitattributes)
- Placeholder CI and quality workflows

**Success Criteria:**
- All documentation files are present and professionally written
- Architecture decisions are recorded and justified
- Standards documents are ready for team consumption
- GitHub templates are configured
- Repository is ready for parallel development

**Dependencies:** None

---

## M2 — Tooling

**Objective:** Configure package management, build tools, linters, formatters, and type checking across the monorepo.

**Deliverables:**
- pnpm workspace configuration with turbo.json
- TypeScript configuration for all packages
- ESLint and Prettier configuration with shared presets
- Python project configuration with pyproject.toml, ruff, mypy
- Pre-commit hooks (husky, lint-staged)
- CI pipeline: lint, format-check, type-check
- Editor setup guide for VSCode and JetBrains

**Success Criteria:**
- `pnpm install` resolves all workspace dependencies
- `turbo run lint` passes across all packages
- `turbo run typecheck` passes across all TypeScript packages
- Python linting (ruff) passes
- Pre-commit hooks run successfully

**Dependencies:** M1

---

## M3 — Infrastructure

**Objective:** Create containerization, deployment configuration, and local development environment.

**Deliverables:**
- Dockerfile for web app (Next.js)
- Dockerfile for API (FastAPI)
- docker-compose.yml with PostgreSQL, Redis, and application services
- Development environment setup script
- Production deployment guide
- Health check endpoint specification

**Success Criteria:**
- `docker compose up` starts all services locally
- Hot-reload works for both web and API
- Health checks pass for all services
- Documentation covers local, staging, and production deployment

**Dependencies:** M2

---

## M4 — Database

**Objective:** Design and implement the data layer with Prisma schema, migrations, and seed data.

**Deliverables:**
- Prisma schema with all entities and relations
- Migration files for schema deployment
- Seed script with demo data
- Indexes and constraints as specified in database requirements
- Row-level security policies
- Data retention configuration

**Success Criteria:**
- All migrations apply cleanly (up and down)
- Seed script populates demo data
- Key queries execute within performance targets
- RLS policies are verified
- All 20+ entities are defined

**Dependencies:** M3

---

## M5 — Authentication

**Objective:** Implement user authentication, role-based access control, and session management.

**Deliverables:**
- Credentials login with bcrypt password hashing
- JWT-based sessions with access and refresh tokens
- Role-based access control middleware
- Permission matrix and enforcement
- Password reset flow
- Rate limiting on auth endpoints
- Account lockout after failed attempts
- OAuth SSO for staff (Google Workspace, Microsoft Entra)

**Success Criteria:**
- Login, signup, logout, and password reset work end-to-end
- RBAC correctly restricts access by role and permission
- Rate limiting blocks excessive login attempts
- Account lockout triggers after threshold
- All auth actions are audit-logged

**Dependencies:** M4

---

## M6 — Backend Core

**Objective:** Implement the FastAPI service layer, API route handlers, validation, and error handling.

**Deliverables:**
- FastAPI application with middleware pipeline
- Health check endpoint
- Service layer structure with domain modules
- Zod-equivalent (Pydantic) validation for all inputs
- Global error handling with standardized error responses
- Structured logging with correlation IDs
- CORS configuration
- API documentation auto-generation

**Success Criteria:**
- All domain service modules are scaffolded
- Validation returns 422 with field-level errors
- Error handler covers all error types
- Structured JSON logging is operational
- Health endpoint returns system status

**Dependencies:** M4, M5

---

## M7 — Frontend Foundation

**Objective:** Build the shell layout, navigation system, design system components, and shared hooks.

**Deliverables:**
- Root layout with Sidebar, Topbar, and ContentArea
- Role-based route groups for all seven modes
- Authentication pages (login, signup, password reset)
- Kiosk check-in page
- shadcn/ui component integration
- Design system with Tailwind CSS tokens
- Shared React hooks (auth, online status, pusher)
- Zustand stores for UI state
- TanStack Query configuration
- Loading, error, and empty states
- Offline banner and sync indicator

**Success Criteria:**
- All route groups are navigable with deep linking
- Design system renders consistently across modes
- Auth flows redirect correctly
- Kiosk check-in flow works
- Offline banner displays when disconnected

**Dependencies:** M2

---

## M8 — Patient Module

**Objective:** Implement all patient-facing features in the Patient portal.

**Deliverables:**
- My Journey timeline with visit history
- Vital Tracker with time-series charts
- Hospital Messages (in-app chat)
- Lab Reports with AI translation display
- Blockchain Health Locker
- Consent Management

**Success Criteria:**
- Patient can view complete visit history
- Vital trends render as charts
- Lab reports show both raw data and plain-English translation
- Consent grant/revoke works end-to-end

**Dependencies:** M6, M7

---

## M9 — Doctor Module

**Objective:** Implement all doctor-facing clinical features.

**Deliverables:**
- Live Queue with real-time updates and triage status
- AI Scribe (voice transcript to SOAP note)
- Consultation Wizard (5-step guided workflow)
- Patient History viewer
- Lab Results viewer
- DDI evaluation display
- Clinical compliance evaluation

**Success Criteria:**
- Queue updates in real-time via Pusher
- AI Scribe generates SOAP notes from transcript
- Consultation Wizard completes full workflow
- Doctor can review and sign clinical notes
- DDI warnings display with severity

**Dependencies:** M6, M7

---

## M10 — Laboratory

**Objective:** Implement lab tech workflows and lab operations.

**Deliverables:**
- Lab Orders Queue with status filters
- Specimen Collection workflow
- Result Entry interface
- AI-powered lab report translation
- Report Review workflow
- Real-time order notifications

**Success Criteria:**
- Lab tech can process orders through complete workflow
- AI translates results to plain English
- Priority system (ROUTINE, URGENT, STAT) works
- Review workflow enforces completion before patient view

**Dependencies:** M6, M7

---

## M11 — Pharmacy

**Objective:** Implement pharmacy operations including dispensing, inventory, and DDI.

**Deliverables:**
- Prescription Queue with DDI warnings
- Dispensing workflow with counseling notes
- Drug Inventory Management
- Stock tracking with batch and expiry
- Low-stock alerts
- Medication catalog CRUD
- Pharmacist DDI override mechanism

**Success Criteria:**
- Pharmacist can dispense medications from prescriptions
- DDI warnings display with severity levels
- Inventory tracks batches and expiry dates
- Low-stock alerts trigger correctly
- Override with documented reason works

**Dependencies:** M6, M7

---

## M12 — Billing

**Objective:** Implement billing operations, claims management, and payment processing.

**Deliverables:**
- Billing Dashboard with summary statistics
- Claims Manager with CRUD and status workflow
- AI Claim Audit with rejection risk scoring
- Claim Submission to TPA
- Payment Recording (CASH, CARD, INSURANCE)
- Receipt generation
- Visit Charge Aggregation
- Claim Adjustments

**Success Criteria:**
- Claims progress through full lifecycle
- AI audit scores claims and flags missing docs
- Payments can be recorded with multiple methods
- Receipts can be downloaded
- Charges auto-aggregate per visit

**Dependencies:** M6, M7

---

## M13 — Administration

**Objective:** Implement admin command center, staff management, ward management, and audit.

**Deliverables:**
- Command Center with real-time KPIs
- Live Queue Overview with acuity scoring
- Revenue Leakage dashboard
- Staff Management (CRUD, roster)
- Shift Scheduling
- Ward Management (beds, occupancy, discharge)
- Housekeeping metrics
- Audit Log Viewer
- System Risk Assessment

**Success Criteria:**
- KPIs render in real-time
- Staff and shift CRUD works
- Ward occupancy grid is accurate
- Audit logs are searchable and filterable
- Revenue leakage highlights high-risk claims

**Dependencies:** M6, M7

---

## M14 — AI Platform

**Objective:** Build the AI integration layer, prompt management system, and model routing.

**Deliverables:**
- Multi-provider model router (Groq, OpenAI, Anthropic)
- Prompt management system with versioning
- AI Scribe pipeline with streaming
- Lab Report Translation with caching
- Clinical Assessment engine
- Patient Summary generation
- Billing Auditor endpoint
- AI observability and cost tracking
- Response caching (Redis)
- Streaming SSE infrastructure

**Success Criteria:**
- All AI endpoints respond within latency targets
- Fallback models activate when primary is unavailable
- Prompt versions are tracked and auditable
- Streaming responses render incrementally in UI
- AI costs are tracked per endpoint

**Dependencies:** M6

---

## M15 — Production Release

**Objective:** Harden the platform for production deployment.

**Deliverables:**
- Performance optimization and load testing
- Security audit and penetration testing
- Accessibility audit (WCAG 2.1 AA)
- Documentation completion
- Monitoring and alerting configuration
- Backup and disaster recovery verification
- Deployment runbook
- Incident response plan
- Production environment provisioning

**Success Criteria:**
- Lighthouse scores: 90+ Performance, 90+ Accessibility
- Load test passes: 100 concurrent staff, 500 concurrent patients
- OWASP Top 10 compliance verified
- Backup and restore procedure tested
- Deployment runbook is complete
- All monitoring dashboards operational

**Dependencies:** M1-M14
