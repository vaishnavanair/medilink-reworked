# Project Blueprint — MediLink OS (Production Rewrite)

---

## 1. Complete Feature List

### Authentication & Identity
- [ ] Email + password login (bcrypt)
- [ ] Patient self-registration (signup page + kiosk)
- [ ] OAuth SSO for staff (Google Workspace, Microsoft Entra)
- [ ] Passwordless email magic link for patients
- [ ] MFA (TOTP) for admin/doctor roles
- [ ] JWT session with refresh tokens
- [ ] Session management (active sessions, remote logout)
- [ ] Password reset flow
- [ ] Account lockout after failed attempts

### Patient Portal (Patient Mode)
- [ ] My Journey: Visit timeline, pending/current/completed visits
- [ ] Prescription history from AI-generated clinical notes
- [ ] Vital Tracker: Time-series charts for BP, HR, glucose, SpO2, weight, temperature
- [ ] Self-log vitals (patient-entered)
- [ ] Hospital Messages: In-app chat with message history
- [ ] WhatsApp integration for outbound messages
- [ ] Lab Reports: View AI-translated plain-English lab results
- [ ] Blockchain Health Locker: View health records, see sharing audit log
- [ ] Consent Management: View active consents, grant/revoke access
- [ ] Bed/Discharge status tracker
- [ ] Elite Preventative Care: Biometric dashboard, wellness plan, vital logging

### Doctor Portal (Doctor Mode)
- [ ] Live Queue: Real-time patient queue with triage status, critical flags
- [ ] AI Scribe: Voice transcript → SOAP note (subjective, objective, assessment, plan, medications)
- [ ] Consultation Wizard: 5-step guided consultation (Patient Info → Symptoms → AI Assessment → DDI → Finalize)
- [ ] AI Clinical Assessment: Differential diagnoses, ICD-10 codes, recommended investigations
- [ ] AI Patient Summary: Patient-friendly consultation summary
- [ ] Drug-Drug Interaction (DDI) evaluation with resolution suggestions
- [ ] Clinical Compliance evaluation (missing diagnostics, mismatched diagnosis-medication)
- [ ] Lab Ordering: Order lab tests during consultation
- [ ] Lab Results Viewer: Completed and reviewed lab reports
- [ ] Patient History: Past visits, clinical notes, lab results
- [ ] Consent Verification: Check patient consent, request access, emergency bypass

### Admin Portal (Admin Mode)
- [ ] Command Center: Real-time operational KPIs (active patients, wait times, revenue)
- [ ] Live Queue Overview with acuity scoring
- [ ] Revenue Leakage: Flagged claims with AI risk scores, missing documents
- [ ] Claim simulation for revenue recovery estimation
- [ ] Staff Management: Staff roster, CRUD operations
- [ ] Shift Scheduling: Create, update, assign shifts per ward
- [ ] Ward Management: Bed occupancy grid by ward type
- [ ] Bed assignment, discharge tracking, maintenance management
- [ ] Housekeeping metrics (turnaround time, cleaning status)
- [ ] Discharge tracker with transporter assignment
- [ ] Audit Log Viewer: HIPAA-compliant audit trail search/filter
- [ ] System Risk Assessment: Live operational health score

### Nurse Portal (Nurse Mode)
- [ ] Triage Queue: Patients needing vitals capture
- [ ] Vitals Entry: BP, HR, temperature, SpO2 form per patient
- [ ] Quick patient search
- [ ] Bed Status overview

### Pharmacy Portal (Pharmacy Mode)
- [ ] Prescription Queue: Pending prescriptions from AI scribe
- [ ] DDI Warning display with severity (CRITICAL, HIGH, MEDIUM)
- [ ] Pharmacist override mechanism with documented reason
- [ ] Medication Dispensing: Dispense form, quantity, counseling notes
- [ ] Drug Inventory Management: View stock, batch tracking, expiry dates
- [ ] Add stock to inventory (medication, batch, quantity, location)
- [ ] Reorder alerts (low stock threshold)
- [ ] Medication Catalog management

### Cashier Portal (Cashier Mode)
- [ ] Billing Dashboard: Paid, pending review, outstanding totals
- [ ] Claims Manager: CRUD claims with status tabs
- [ ] AI Claim Audit: Rejection risk scoring, missing document detection
- [ ] Claim Submission to TPA (third-party administrator)
- [ ] Claim Adjustments (discounts, amount changes)
- [ ] Payment Recording: CASH, CARD, INSURANCE methods
- [ ] Receipt Download/Print
- [ ] Visit Charge Aggregation: Auto-calculate consultation + medication + lab + ward charges

### Lab Tech Portal (Lab Tech Mode)
- [ ] Lab Orders Queue: Filter by status, priority, search by patient
- [ ] Specimen Collection workflow
- [ ] In-Progress processing
- [ ] Result Entry: Structured JSON result data entry
- [ ] AI Lab Report Translation: Auto-generate plain-English patient explanation
- [ ] Report Review workflow (COMPLETED → REVIEWED)
- [ ] Real-time Pusher updates on new orders

### Kiosk (Public)
- [ ] Self check-in by phone number
- [ ] Virtual numpad for phone entry
- [ ] New patient registration (name, DOB, blood group)
- [ ] Estimated wait time display
- [ ] Auto-reset after check-in success

### Pharmacy Operations
- [ ] Drug-Drug Interaction Engine (rule-based with configurable rules)
- [ ] Drug pricing lookup by keyword matching
- [ ] RxNorm code mapping
- [ ] Inventory batch tracking with expiry management
- [ ] Low-stock threshold alerts
- [ ] Medication catalog CRUD

### Laboratory Operations
- [ ] Lab order creation from doctor consultation
- [ ] Status workflow: PENDING → SPECIMEN_COLLECTED → IN_PROGRESS → COMPLETED → REVIEWED
- [ ] Priority system: ROUTINE, URGENT, STAT
- [ ] AI-powered result translation to plain English
- [ ] Severity classification: NORMAL, LOW, HIGH, CRITICAL

### Billing & Claims
- [ ] Claim lifecycle: DRAFT → PENDING_REVIEW → SUBMITTED → APPROVED/PARTIALLY_APPROVED/REJECTED
- [ ] Payment status: UNPAID, PARTIALLY_PAID, PAID
- [ ] AI rejection risk scoring (0-100)
- [ ] Missing document detection (AI-flagged)
- [ ] Multi-method payment recording
- [ ] Automatic charge aggregation per visit
- [ ] Ward charge calculation (daily rate × days)

### Communications
- [ ] Multi-channel messaging: WhatsApp, SMS, in-app, email
- [ ] Twilio WhatsApp webhook integration
- [ ] Webhook signature verification
- [ ] Incoming message intent classification (TAKEN, SNOOZE, MEDIBUDDY, UNKNOWN)
- [ ] Message template system with variable interpolation
- [ ] Delivery status tracking

### Patient Compliance
- [ ] Medication adherence reminders via WhatsApp
- [ ] Snooze mechanism (snooze → re-alarm after duration)
- [ ] Background scheduler (polls every 15s for expired snoozes)
- [ ] Adherence alarm template system
- [ ] Audit logging of all compliance events
- [ ] Real-time Pusher notifications on compliance events

### Patient Consent & Data Privacy
- [ ] HMAC-SHA256 signed consent tokens
- [ ] Consent levels: CLINICAL, MEDICATION, BILLING
- [ ] Time-limited consent with expiry
- [ ] Revocable consents
- [ ] Wildcard accessor ("*") for clinic-wide consent
- [ ] Emergency Break Glass override with audit
- [ ] Patient self-service consent management

### Ward / Bed Management
- [ ] Bed types: ICU, ER, GENERAL, ISOLATION
- [ ] Bed statuses: AVAILABLE, OCCUPIED, MAINTENANCE, RESERVED
- [ ] Patient-to-bed assignment
- [ ] Discharge workflow with turnaround tracking
- [ ] Ventilator tracking per bed
- [ ] Housekeeping assignment
- [ ] Transporter assignment

### Staff Management
- [ ] Staff roles: NURSE, DOCTOR, PHARMACIST, WARD_AIDE, RECEPTIONIST, SECURITY, HOUSEKEEPING
- [ ] Staff roster CRUD
- [ ] Shift scheduling: start/end times, ward assignment
- [ ] Shift status tracking: SCHEDULED, ON_DUTY, ON_BREAK, OFF_DUTY, ABSENT
- [ ] Employee code system

### Audit & Compliance
- [ ] HIPAA-compliant immutable audit log
- [ ] Every clinical action logged with user, role, action code, patient, details
- [ ] Emergency bypass explicitly logged
- [ ] Unauthorized access attempts logged
- [ ] Audit log query interface (admin)

### Real-Time Features (Pusher)
- [ ] Queue updates (patient checked in, consultation started/completed)
- [ ] Pharmacy status updates
- [ ] Lab order creation/completion
- [ ] Message received notifications
- [ ] Compliance reminder notifications
- [ ] Per-patient private channels for sensitive updates

### Offline / Resilience
- [ ] Service Worker for static asset caching
- [ ] IndexedDB offline mutation queue
- [ ] Fetch interceptor for offline queuing
- [ ] Auto-sync on reconnect
- [ ] Offline banner with pending sync count
- [ ] Graceful degradation when Pusher is unavailable (fallback to polling)

### Blockchain Health Locker
- [ ] Patient-owned health record vault
- [ ] Record types: PRESCRIPTION, LAB_REPORT, SCAN
- [ ] Simulated on-chain record hashing
- [ ] IPFS content ID for decentralized storage
- [ ] Share records with specific doctors
- [ ] Access log (who accessed what and when)

### Preventative Care
- [ ] Biometric dashboard (HR, BP, glucose trends)
- [ ] Circadian rhythm analysis
- [ ] Health score calculation
- [ ] Wellness recommendations
- [ ] Diet plan suggestions by condition
- [ ] Local dietitian directory
- [ ] Vital logging from patient devices
- [ ] Activity and sleep tracking

---

## 2. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-001 | System must support 7 user roles with distinct permissions | P0 |
| FR-002 | System must allow patient self check-in via kiosk by phone number | P0 |
| FR-003 | System must manage a real-time visit queue with status transitions | P0 |
| FR-004 | System must generate SOAP clinical notes from doctor voice transcript via AI | P0 |
| FR-005 | System must translate lab results into plain English via AI | P0 |
| FR-006 | System must detect drug-drug interactions using configurable rules | P0 |
| FR-007 | System must manage pharmacy inventory with batch tracking | P0 |
| FR-008 | System must support lab order workflow (order → specimen → process → review) | P0 |
| FR-009 | System must support billing claim lifecycle with AI risk scoring | P0 |
| FR-010 | System must allow communication with patients via WhatsApp/SMS/in-app | P0 |
| FR-011 | System must manage ward beds with occupancy tracking | P0 |
| FR-012 | System must support staff scheduling with shift management | P0 |
| FR-013 | System must provide patient consent management with cryptographic tokens | P0 |
| FR-014 | System must maintain HIPAA-compliant immutable audit trail | P0 |
| FR-015 | System must operate offline with queue-and-sync for mutations | P1 |
| FR-016 | System must support real-time updates via WebSockets (Pusher) | P0 |
| FR-017 | System must provide AI-powered clinical assessment from symptoms | P1 |
| FR-018 | System must provide AI-powered claim rejection risk analysis | P1 |
| FR-019 | System must support medication adherence reminders via WhatsApp | P1 |
| FR-020 | System must support mobile deployment via Capacitor (iOS/Android) | P2 |

---

## 3. Non-Functional Requirements

| ID | Requirement | Target | Priority |
|----|-------------|--------|----------|
| NFR-001 | Availability | 99.9% uptime (excluding maintenance windows) | P0 |
| NFR-002 | API Response Time (p95) | < 500ms for non-AI endpoints | P0 |
| NFR-003 | AI Response Time (p95) | < 8s for AI Scribe, < 5s for translation | P1 |
| NFR-004 | Concurrent Users | Support 100 simultaneous staff users, 500 patient users | P0 |
| NFR-005 | Data Freshness | Queue updates propagated in < 2s via Pusher | P0 |
| NFR-006 | Security | OWASP Top 10 compliance, HIPAA compliance | P0 |
| NFR-007 | Audit Completeness | 100% of clinical actions logged with immutable records | P0 |
| NFR-008 | Data Retention | Audit logs: 6 years, Patient records: lifetime + 10yr | P0 |
| NFR-009 | Accessibility | WCAG 2.1 AA compliance | P2 |
| NFR-010 | Browser Support | Chrome, Firefox, Safari (last 2 major versions) | P1 |
| NFR-011 | Mobile Support | Responsive web + Capacitor native wrapper | P1 |
| NFR-012 | Scalability | Horizontally scalable API layer (stateless) | P1 |
| NFR-013 | Backup RPO | 5 minutes (continuous WAL archiving) | P0 |
| NFR-014 | Backup RTO | 1 hour (full restore from backup) | P0 |
| NFR-015 | Localization | English (initial), Hindi/Spanish (future) | P3 |

---

## 4. Suggested Tech Stack

### Frontend

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| Framework | Next.js | 16+ (App Router) | Server components, streaming, Turbopack, React 19 |
| Language | TypeScript | 5.x | Type safety, better IDE support, fewer runtime errors |
| UI Primitives | Tailwind CSS | 4.x | Utility-first, design system integration, smaller bundles |
| Components | Radix UI / shadcn/ui | Latest | Accessible, unstyled primitives for headless UI |
| State (Client) | Zustand | 5.x | Lightweight, tiny bundle, selector-based re-renders |
| State (Server) | TanStack React Query | 5.x | Server state caching, optimistic updates, invalidation |
| Forms | React Hook Form + Zod | Latest | Performant forms with schema validation |
| Animations | Framer Motion | 12.x | Page transitions, micro-interactions, layout animations |
| Icons | Lucide React | Latest | Consistent icon set, tree-shakeable |
| Charts | Recharts | Latest | React-native charting, composable, responsive |
| Routing | Next.js App Router | Built-in | File-based routing, route groups, parallel routes |
| Real-time Client | Pusher JS | Latest | WebSocket client for real-time events |

### Backend

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| Framework | Next.js API Routes | 16+ | Co-located with frontend, serverless-ready |
| Language | TypeScript | 5.x | Shared types with frontend |
| ORM | Prisma | 7.x | Type-safe queries, migrations, RLS support |
| Validation | Zod | Latest | Schema validation, shared between client and server |
| Auth | NextAuth v5 | beta | JWT, credentials, OAuth, Prisma adapter |
| Rate Limiting | @upstash/ratelimit | Latest | Redis-based, horizontally scalable |
| Event Bus | EventEmitter (Node built-in) | Built-in | Simple pub/sub for internal events |
| Background Jobs | Inngest or BullMQ | Latest | Reliable job queue with retries, scheduling |
| File Storage | AWS S3 / Cloudflare R2 | — | PHI-safe document storage with presigned URLs |

### Database

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| Database | PostgreSQL | 16+ | Mature, reliable, RLS, full-text search, pgvector |
| Hosting | Neon (serverless) | — | Branching, PITR, connection pooling, autoscaling |
| Vector Store | pgvector | Latest | No additional infrastructure for embeddings |
| Cache | Upstash Redis | — | Serverless Redis, rate limiting, session cache, AI cache |
| Migrations | Prisma Migrate | 7.x | Declarative schema management |

### AI Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Primary LLM | Groq (Llama 3) | Low latency, competitive pricing, real-time capable |
| Fallback LLM | OpenAI (GPT-4o-mini) | High reliability SLA |
| Clinical LLM | Anthropic Claude 3.5 Sonnet | Best medical reasoning |
| Embeddings | OpenAI text-embedding-3-small | 1536 dim, cost-effective |
| Vector Store | pgvector | Co-located with PostgreSQL |
| Prompt Management | Flat files + YAML config | Versioned, auditable, cacheable |
| Streaming | SSE (Server-Sent Events) | Native browser support, no additional deps |

### Infrastructure

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Hosting | Vercel (web) + Railway / Fly.io (API) | Serverless edge, global distribution |
| Container | Docker + Docker Compose | Local dev parity, CI consistency |
| Orchestration | Docker Swarm (simple) or Kubernetes (future) | Horizontal scaling |
| CDN | Vercel Edge / Cloudflare | Static assets, image optimization |
| Monitoring | Sentry (errors) + Datadog/Grafana (APM) | Error tracking, performance monitoring |
| CI/CD | GitHub Actions | Lint → test → build → deploy pipeline |
| Secrets | GitHub Secrets + Vercel Environment Variables | Encrypted at rest |

### Messaging & Notifications

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| SMS/WhatsApp | Twilio | Reliable, programmable, webhook support |
| Email | Resend / SendGrid | Transactional email (receipts, summaries) |
| Push Notifications | Service Worker + FCM | Web push + Capacitor native push |
| In-App | Pusher + Zustand toast | Real-time in-app notifications |

---

## 5. Recommended Coding Standards

### TypeScript (Primary Language)
- `strict: true` in tsconfig
- No `any` — use `unknown` and type guards
- Prefer interfaces over types for object shapes
- Use `z.infer<typeof schema>` for Zod-inferred types
- Shared types in `src/types/`:
  - `api.ts` — request/response types for every endpoint
  - `models.ts` — Prisma-generated model types
  - `events.ts` — Pusher event payload types
  - `ai.ts` — Prompt input/output schemas

### Naming Conventions
- **Files:** `kebab-case.ts` for utilities, `PascalCase.tsx` for components
- **Components:** PascalCase
- **Functions:** camelCase
- **Constants:** UPPER_SNAKE_CASE
- **Types/Interfaces:** PascalCase
- **CSS classes:** Utility-based (Tailwind), not custom naming
- **API routes:** `src/app/api/v1/{resource}/{id}/route.ts`
- **Services:** `src/services/{domain}/{name}.service.ts`

### Folder Structure
```
src/
├── app/                    # Next.js App Router
├── components/             # Shared UI components
├── features/              # Feature-specific components
├── hooks/                 # Shared React hooks
├── lib/                   # Core utilities and clients
├── services/               # Business logic services
├── stores/                # Zustand stores
├── types/                 # Shared TypeScript types
├── validation/            # Zod schemas
└── utils/                 # Pure utility functions
```

### Code Quality
- ESLint + Prettier (enforced in CI)
- Husky pre-commit hooks (lint-staged)
- No `console.log` in production — use structured logger
- All API routes wrapped in `asyncHandler` for consistent error handling
- All database queries use Prisma transactions for consistency
- All AI responses validated against Zod schemas

---

## 6. Production Readiness Checklist

### Security
- [ ] HTTPS enforced (TLS 1.3)
- [ ] CORS configured (whitelist known origins)
- [ ] Helmet.js security headers
- [ ] CSP (Content Security Policy) header
- [ ] HSTS header
- [ ] Rate limiting on all endpoints (Redis-backed)
- [ ] Login rate limiting (5 attempts/minute/IP)
- [ ] Account lockout (10 failed attempts)
- [ ] Password policy (min 8 chars, complexity)
- [ ] MFA for admin/doctor roles
- [ ] API keys rotated regularly
- [ ] Secrets in environment variables / secret manager (not in code)
- [ ] SQL injection prevention (Prisma parameterized queries)
- [ ] XSS prevention (React escaping + CSP)
- [ ] CSRF protection (SameSite cookies + CSRF tokens)
- [ ] PHI scrubbed from logs and Sentry
- [ ] Database encryption at rest
- [ ] Backup encryption in transit
- [ ] Dependency vulnerability scanning (npm audit, Snyk)

### Performance
- [ ] Lighthouse score target: 90+ Performance, 90+ Accessibility
- [ ] Bundle size budget: < 200KB JS initial load
- [ ] Image optimization (next/image)
- [ ] Font subsetting (Inter variable font)
- [ ] Code splitting by route groups
- [ ] React.lazy for heavy components (charts, AI panels)
- [ ] Virtual scrolling for long lists
- [ ] API response caching (Cache-Control headers)
- [ ] Database query optimization (EXPLAIN ANALYZE on slow queries)
- [ ] Connection pooling tuned for instance count
- [ ] CDN for static assets

### Monitoring & Alerting
- [ ] Sentry error tracking (client + server)
- [ ] APM for API route performance
- [ ] Database query monitoring (slow query log)
- [ ] AI endpoint monitoring (latency, error rate, token count)
- [ ] Business metric dashboards (queue length, wait times, consultations)
- [ ] Uptime monitoring (health check endpoint)
- [ ] Alert thresholds configured:
  - Error rate > 1% → Pager
  - AI latency > 10s → Slack notification
  - Queue length > 50 → page nurse manager
  - Claim rejection rate > 20% → page billing

### Reliability
- [ ] Graceful degradation when AI is unavailable
- [ ] Offline mode with mutation queue
- [ ] Background job retries (exponential backoff)
- [ ] Webhook retry with idempotency keys
- [ ] Database connection pooling with circuit breaker
- [ ] Health check at `/api/health` (DB, AI, Pusher, Redis)
- [ ] Readiness probe for container orchestration
- [ ] Liveness probe for container orchestration

### Backup & Disaster Recovery
- [ ] Daily full database backup (30-day retention)
- [ ] Continuous WAL archiving (5-minute RPO)
- [ ] Weekly logical dump (pg_dump)
- [ ] Monthly restore test from backup
- [ ] Documented disaster recovery plan
- [ ] Cross-region backup (if cloud-hosted)

### Compliance
- [ ] HIPAA audit trail (immutable, append-only)
- [ ] Data retention policies enforced (6-year audit logs, 10-year patient records)
- [ ] PHI access logging (who accessed what patient data, when)
- [ ] Consent management with cryptographic verification
- [ ] Emergency access procedure with audit logging
- [ ] BAA (Business Associate Agreement) with all vendors (Neon, Vercel, Groq, Twilio, Pusher, Sentry)

### Testing
- [ ] Unit test coverage > 80% for services
- [ ] Integration tests for all API endpoints
- [ ] E2E tests for critical user journeys
- [ ] AI response validation tests
- [ ] Performance/load tests (k6)
- [ ] Security scan (OWASP ZAP)
- [ ] Accessibility audit (axe-core)

### Operational Excellence
- [ ] CI/CD pipeline (lint → test → build → deploy)
- [ ] Staging environment (production-like)
- [ ] Feature flags for gradual rollout
- [ ] Database migration automation (deploy migrate in CI)
- [ ] Rollback plan documented
- [ ] Incident response runbook
- [ ] On-call rotation established
- [ ] Post-mortem process for incidents
