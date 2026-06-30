# Backend Requirements — MediLink OS

## 1. Overall Architecture

MediLink OS uses a **monolithic backend** implemented entirely within Next.js API Routes. There is no separate backend server. All business logic, database access, AI inference, real-time event dispatch, background job scheduling, and third-party integrations run within the Next.js server process.

**Observed:** The backend is tightly coupled to the Next.js runtime. API routes live in `src/app/api/**/route.js`, middleware runs in `src/proxy.js`, and the Prisma client singleton is in `src/lib/prisma.js`.

**Assumption (production rewrite):** A dedicated backend service should be extracted into a separate process or module layer to enable independent scaling, testing, and deployment. This can still be Next.js API routes (using Route Handlers) but with a clean **service layer** separating HTTP concerns from business logic.

---

## 2. Recommended Architecture (Production)

```
┌──────────────────────────────────────────────────────────────┐
│                        HTTP Layer                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │ Routes   │ │ Middle-  │ │ Rate     │ │ Request          ││
│  │ (route.js)│ │ ware     │ │ Limiter  │ │ Validation (Zod) ││
│  └────┬─────┘ └──────────┘ └──────────┘ └──────────────────┘│
│       │                                                       │
├───────┼───────────────────────────────────────────────────────┤
│       │  Service Layer (Business Logic)                       │
│  ┌────▼──────────────────────────────────────────────────────┐│
│  │  AuthService  │  AIService   │  VisitService  │           ││
│  │  PatientSvc   │  DoctorSvc   │  BillingSvc    │           ││
│  │  PharmacySvc  │  LabSvc      │  MessageSvc    │           ││
│  │  WardSvc      │  StaffSvc    │  MetricsSvc    │           ││
│  │  ConsentSvc   │  AuditSvc    │  SchedulerSvc  │           ││
│  └────────────────────────────────────────────────────────────┘│
│       │                                                       │
├───────┼───────────────────────────────────────────────────────┤
│       │  Data Access Layer                                     │
│  ┌────▼──────────────────────────────────────────────────────┐│
│  │  Prisma ORM ───► PostgreSQL (via @prisma/adapter-pg)     ││
│  │  Redis (optional cache layer)                             ││
│  └───────────────────────────────────────────────────────────┘│
└───────────────────────────────────────────────────────────────┘
```

---

## 3. Services

Each domain should have a dedicated service module with its own file:

| Service | Responsibility |
|---------|---------------|
| `AuthService` | Login, signup, password reset, session management, MFA |
| `PatientService` | CRUD patients, search, demographics, ABHA ID management |
| `DoctorService` | Doctor profiles, specialization, availability, consultation count |
| `VisitService` | Queue management, check-in, triage, vitals capture, consultation flow |
| `ClinicalService` | AI scribe orchestration, SOAP notes, clinical note CRUD |
| `AIService` | Groq LLM integration, prompt management, response parsing, fallback logic |
| `PharmacyService` | Prescription management, inventory tracking, dispensing, DDI evaluation |
| `LabService` | Lab order workflow, specimen tracking, result entry, AI translation |
| `BillingService` | Claim management, charge aggregation, payment recording, AI audit |
| `MessageService` | Multi-channel messaging (WhatsApp, SMS, in-app, email), webhook handling |
| `WardService` | Bed management, discharge tracking, housekeeping, maintenance |
| `StaffService` | Staff roster, shift scheduling, attendance, role management |
| `ConsentService` | Consent token generation/verification, HMAC signing, emergency bypass |
| `AuditService` | HIPAA-compliant audit log writing, querying, retention |
| `MetricsService` | Operational KPI calculation, daily snapshots, trending |
| `SchedulerService` | Background job orchestration, adherence reminders, cleanup |
| `WebhookService` | Twilio webhook verification, intent classification, response generation |

---

## 4. Modules

```
services/
├── auth/
│   ├── auth.service.js
│   ├── auth.config.js
│   └── strategies/
│       ├── credentials.strategy.js
│       └── oauth.strategy.js
├── ai/
│   ├── ai.service.js
│   ├── prompts/              (loaded at startup, cached)
│   ├── models.js             (model config per task)
│   └── parsers.js            (response format validators)
├── clinical/
│   ├── clinical.service.js
│   ├── scribe.pipeline.js
│   └── compliance.engine.js
├── pharmacy/
│   ├── pharmacy.service.js
│   ├── ddi.engine.js
│   ├── inventory.service.js
│   └── dispensing.service.js
├── lab/
│   ├── lab.service.js
│   └── report.service.js
├── billing/
│   ├── billing.service.js
│   ├── claims.service.js
│   ├── aggregator.service.js
│   └── auditor.service.js
├── communication/
│   ├── message.service.js
│   ├── twilio.webhook.js
│   ├── intent.classifier.js
│   └── templates/            (message templates)
├── ward/
│   ├── ward.service.js
│   ├── bed.service.js
│   └── discharge.service.js
├── staff/
│   ├── staff.service.js
│   └── shift.service.js
├── patient/
│   ├── patient.service.js
│   └── consent.service.js
├── audit/
│   └── audit.service.js
├── metrics/
│   └── metrics.service.js
└── scheduler/
    └── scheduler.service.js
```

---

## 5. API Design

### REST Conventions

| Method | Resource | Action |
|--------|----------|--------|
| `GET` | `/api/v1/visits` | List visits (query params: status, doctorId, date range) |
| `POST` | `/api/v1/visits` | Create visit (check-in) |
| `GET` | `/api/v1/visits/:id` | Get visit detail |
| `PATCH` | `/api/v1/visits/:id` | Update visit (status, vitals, notes) |
| `DELETE` | `/api/v1/visits/:id` | Cancel visit (soft delete) |
| `GET` | `/api/v1/visits/:id/vitals` | Get vitals for a visit |
| `PATCH` | `/api/v1/visits/:id/vitals` | Update vitals |
| `POST` | `/api/v1/visits/:id/complete` | Complete consultation |

**Observed:** Current API routes do not use versioning. They use `/api/visits` (no `v1` prefix).

**Recommended:** Prefix all routes with `/api/v1/` to enable future API versioning without breaking existing clients.

---

## 6. Full API Route Inventory (Recommended)

```
Auth
  POST   /api/v1/auth/login              — Credentials login
  POST   /api/v1/auth/signup             — Patient self-registration
  POST   /api/v1/auth/logout             — Invalidate session
  POST   /api/v1/auth/refresh            — Refresh JWT
  POST   /api/v1/auth/forgot-password    — Send reset email
  POST   /api/v1/auth/reset-password     — Reset password with token

Health
  GET    /api/v1/health                  — Health check (container, DB, AI)

Patients
  GET    /api/v1/patients                — List (search, filter)
  POST   /api/v1/patients                — Create patient
  GET    /api/v1/patients/:id            — Get patient detail
  PATCH  /api/v1/patients/:id            — Update patient
  DELETE /api/v1/patients/:id            — Soft delete patient

Doctors
  GET    /api/v1/doctors                 — List doctors
  GET    /api/v1/doctors/:id             — Get doctor profile
  PATCH  /api/v1/doctors/:id             — Update doctor status (on break, etc.)

Visits
  GET    /api/v1/visits                  — List visits (queue)
  POST   /api/v1/visits                  — Check-in / create visit
  GET    /api/v1/visits/:id              — Get visit
  PATCH  /api/v1/visits/:id              — Update visit
  DELETE /api/v1/visits/:id              — Cancel visit
  POST   /api/v1/visits/:id/complete     — Complete consultation
  PATCH  /api/v1/visits/:id/vitals       — Record triage vitals

Clinical Notes
  GET    /api/v1/clinical-notes          — List notes (by visit, patient)
  GET    /api/v1/clinical-notes/:id      — Get clinical note
  PATCH  /api/v1/clinical-notes/:id      — Update note (physician sign)

AI
  POST   /api/v1/ai/scribe               — Generate SOAP note from transcript
  POST   /api/v1/ai/report               — Translate lab results to plain English
  POST   /api/v1/ai/assessment           — Generate clinical assessment
  POST   /api/v1/ai/summary              — Generate patient-friendly summary
  POST   /api/v1/ai/billing-audit        — Evaluate claim rejection risk

Pharmacy
  GET    /api/v1/pharmacy/prescriptions  — List pending prescriptions
  POST   /api/v1/pharmacy/dispense       — Dispense medication
  GET    /api/v1/pharmacy/inventory      — List inventory
  POST   /api/v1/pharmacy/inventory      — Add inventory item
  PATCH  /api/v1/pharmacy/inventory/:id  — Update inventory
  GET    /api/v1/pharmacy/medications    — List medication catalog
  POST   /api/v1/pharmacy/medications    — Add medication to catalog

Lab
  GET    /api/v1/lab/orders              — List lab orders
  POST   /api/v1/lab/orders              — Create lab order
  GET    /api/v1/lab/orders/:id          — Get order detail
  PATCH  /api/v1/lab/orders/:id          — Update order (status, specimen, results)
  POST   /api/v1/lab/orders/:id/process  — Process and AI-translate results
  GET    /api/v1/lab/reports             — List completed reports
  GET    /api/v1/lab/reports/:id         — Get report with AI translation

Billing
  GET    /api/v1/billing/claims          — List claims (filter by status)
  POST   /api/v1/billing/claims          — Create claim
  GET    /api/v1/billing/claims/:id      — Get claim detail
  PATCH  /api/v1/billing/claims/:id      — Update claim (adjustments)
  POST   /api/v1/billing/claims/:id/submit    — Submit to TPA
  POST   /api/v1/billing/claims/:id/pay       — Record payment
  GET    /api/v1/billing/claims/:id/receipt   — Generate receipt
  GET    /api/v1/billing/patient/:id          — Patient billing summary

Messages
  GET    /api/v1/messages                — List messages (by patientId)
  POST   /api/v1/messages                — Send message
  POST   /api/v1/messages/trigger        — Trigger compliance message
  POST   /api/v1/messages/webhook        — Twilio WhatsApp webhook
  POST   /api/v1/messages/snooze         — Snooze medication reminder

Ward
  GET    /api/v1/wards/beds              — List beds
  PATCH  /api/v1/wards/beds/:id          — Update bed status
  POST   /api/v1/wards/beds/:id/assign   — Assign patient to bed
  POST   /api/v1/wards/beds/:id/discharge— Discharge patient
  GET    /api/v1/wards/discharge         — Discharge tracker

Staff
  GET    /api/v1/staff                   — List staff
  POST   /api/v1/staff                   — Add staff member
  PATCH  /api/v1/staff/:id               — Update staff
  GET    /api/v1/staff/shifts            — List shifts
  POST   /api/v1/staff/shifts            — Create shift
  PATCH  /api/v1/staff/shifts/:id        — Update shift status

Consent
  GET    /api/v1/consent                 — List consents (by patient or accessor)
  POST   /api/v1/consent                 — Grant consent
  PATCH  /api/v1/consent/:id             — Revoke consent

Audit
  GET    /api/v1/audit                   — Query audit logs (admin only)

Metrics
  GET    /api/v1/metrics                 — Operational KPIs

Vitals
  GET    /api/v1/vitals                  — Vital logs (by patient, date range)
  POST   /api/v1/vitals                  — Record vital log

Kiosk
  POST   /api/v1/kiosk/check-in          — Self check-in by phone

Vitals (time-series)
  GET    /api/v1/vitals                  — List vital logs for patient
  POST   /api/v1/vitals                  — Record vital log entry
```

---

## 7. Authentication

**Observed:**
- NextAuth v5 with Credentials provider
- JWT strategy, 8-hour session max age
- Prisma adapter for session/user persistence
- bcrypt password hashing
- Role, department, patientId, doctorId encoded in JWT

**Recommended:**
- **Primary:** Credentials (email + bcrypt password)
- **SSO:** OAuth providers for staff (Google Workspace, Microsoft Entra ID)
- **Patient:** Passwordless email magic link or OTP to phone
- **MFA:** TOTP (time-based one-time password) for admin and doctor roles
- **Session rotation:** Issue new JWT every hour, invalidate old
- **Refresh tokens:** Short-lived access token (15min) + long-lived refresh token (7 days)
- **Device tracking:** Track active sessions per user, allow remote logout
- **Rate limiting:** 5 login attempts per IP per minute, account lockout after 10

---

## 8. Authorization & RBAC

**Observed:**
- Two-layer enforcement:
  1. Middleware (`proxy.js`) — coarse role checks per API path prefix
  2. `withRoleGuard()` — fine-grained per-route handler role checks
- Role hierarchy: PATIENT, DOCTOR, ADMIN, NURSE, PHARMACIST, CASHIER, LAB_TECH
- Consent guard (`consentGuard.js`) for patient-level data access
- Emergency Break Glass override for doctors/admins (audit-logged)

**Recommended:**

### Permission Matrix

Define permissions as data (database table or JSON):

```json
{
  "visit:create": ["NURSE", "RECEPTIONIST", "ADMIN"],
  "visit:complete": ["DOCTOR"],
  "visit:read": ["DOCTOR", "NURSE", "ADMIN", "PATIENT"],
  "pharmacy:dispense": ["PHARMACIST", "ADMIN"],
  "pharmacy:override_ddi": ["PHARMACIST"],
  "billing:submit_claim": ["CASHIER", "ADMIN"],
  "billing:approve_discount": ["ADMIN"],
  "lab:process_results": ["LAB_TECH", "ADMIN"],
  "consent:bypass": ["DOCTOR", "ADMIN"],
  "audit:read": ["ADMIN"],
  "staff:manage": ["ADMIN"],
  "ward:assign_bed": ["NURSE", "ADMIN"],
  "metrics:read": ["ADMIN", "DOCTOR", "NURSE"]
}
```

### Enforcement Layers

1. **Middleware** — JWT verification, role existence check, IP allowlist
2. **Route Guard** — `permissions.require('pharmacy:dispense')` in each handler
3. **Data Guard** — Row-level security (RLS) in PostgreSQL; consent guard in app
4. **Audit** — Every authorization decision logged (grant or deny)

---

## 9. Middleware

**Observed (`proxy.js`):**
- NextAuth middleware wrapping all routes
- Public route allowlist (`/login`, `/api/auth/*`, `/api/health`, `/api/kiosk`)
- Static asset bypass
- Role-based API path checks
- Auth redirect to `/login` for unauthenticated pages
- 401 JSON for unauthenticated API requests

**Recommended middleware pipeline:**

```
Request
  │
  ├── 1. IP Allowlist (admin routes)
  ├── 2. Rate Limiting (per IP)
  ├── 3. CORS Headers (if serving from different origin)
  ├── 4. Request Logging (method, path, duration)
  ├── 5. JWT Verification / Session Check
  ├── 6. Role Extraction
  ├── 7. Route Authorization (permission check)
  ├── 8. RLS Context Injection (PostgreSQL session variables)
  │
  └── Route Handler
```

---

## 10. Logging

**Observed:**
- `console.log` / `console.warn` / `console.error` throughout
- Audit log table in PostgreSQL for HIPAA compliance
- Sentry SDK configured (client, server, edge)

**Recommended:**
- Structured JSON logging with `pino` or `winston`
- Log levels: `debug`, `info`, `warn`, `error`, `fatal`
- Correlation IDs per request (extracted from `x-request-id` header)
- Log all API requests with method, path, status code, duration
- Sensitive data redaction (passwords, tokens, PHI) in log output
- Log shipping to centralized aggregator (Sentry + Grafana Loki / Datadog)
- Separate error tracking for: API errors, AI inference failures, database query errors, webhook processing errors
- Health check logging suppressed to avoid log noise

---

## 11. Monitoring

**Observed:**
- Sentry SDK with 10% client trace rate, 5% server trace rate
- PHI scrubbing on Sentry before transmission
- Docker healthcheck endpoint at `/api/health`

**Recommended:**
- **Application Performance Monitoring (APM):** Sentry Performance or Datadog
- **Database monitoring:** pg_stat_activity, slow query log, connection pool metrics
- **AI/LLM monitoring:** Token usage, latency per model, error rate per prompt type
- **Business metrics:** Active queue length, average wait time, daily consultations, revenue leaked
- **Custom metrics endpoint:** `GET /api/v1/metrics` returns structured KPIs
- **Alerting thresholds:**
  - Queue length > 50 → page nurse manager
  - AI scribe error rate > 5% → page engineering
  - Claim rejection rate > 20% → page billing manager
- **Health check should verify:** DB connectivity, AI API key validity, Pusher connectivity, Scheduler status

---

## 12. Validation

**Observed:** Manual validation in route handlers (e.g., `if (!transcript || !visitId)`).

**Recommended:**
- Zod schemas for all request bodies
- Shared schemas between client and server for form validation consistency
- Validation middleware or helper that returns standardized 422 responses
- Schema-per-endpoint pattern:

```js
import { z } from 'zod';

const createVisitSchema = z.object({
  patientId: z.string().cuid(),
  doctorId: z.string().cuid(),
  reason: z.string().min(1).max(500).optional(),
});

export async function POST(request) {
  const body = await request.json();
  const parsed = createVisitSchema.parse(body);
  // parsed is now typed and validated
}
```

- Database constraint validation (unique indexes, foreign keys)
- Business rule validation in service layer (e.g., cannot dispense expired medication)

---

## 13. Error Handling

**Observed:**
- try/catch in every route handler with generic error messages
- Specific handling for: SyntaxError (502), AI auth error (503), generic (500)
- Non-blocking error handling for audit log writes
- Console error logging

**Recommended global error handling:**

```
All API Routes
    │
    └── asyncHandler(fn)
          │
          ├── ZodError → 422 Unprocessable Entity (field-level errors)
          ├── AuthError → 401 Unauthorized
          ├── ForbiddenError → 403 Forbidden
          ├── NotFoundError → 404 Not Found
          ├── ConflictError → 409 Conflict
          ├── RateLimitError → 429 Too Many Requests
          ├── AIServiceError → 502 Bad Gateway (upstream AI)
          ├── ValidationError → 422
          └── Error → 500 Internal Server Error (with Sentry report)
```

Standardized error response format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request body",
    "details": [
      { "field": "email", "message": "Invalid email format", "code": "invalid_string" }
    ]
  },
  "requestId": "corr-abc123"
}
```

---

## 14. File Uploads

**Observed:** No file uploads implemented. Patient images, scanned documents, lab file attachments are not handled.

**Required:**
- Patient photo upload (avatar, identification)
- Lab report file attachments (PDF, DICOM, images)
- Insurance document uploads
- Prescription scan uploads
- Doctor signature capture

**Recommended:**
- Upload to S3-compatible object storage (AWS S3, Cloudflare R2, MinIO)
- Presigned URLs for direct client upload
- File type validation (MIME type whitelist)
- File size limits (5MB for images, 20MB for PDFs)
- PHI-safe storage: encrypted at rest, access-controlled URLs
- Image thumbnailing via sharp or external service
- Virus scanning before storage
- Upload progress indication in client

---

## 15. Background Jobs

**Observed:**
- In-process `setInterval` poller in `scheduler.js` (15s interval)
- Checks for expired snoozed reminders
- Sends adherence alarm messages via Prisma create + Pusher trigger

**Recommended:**
- Move to proper job queue (BullMQ + Redis or Inngest)
- Job types:
  - `adherence:reminder` — Send medication adherence reminder (scheduled, recurring)
  - `adherence:snooze-expired` — Process expired snoozes
  - `billing:claim-audit` — Run AI claim audit on new claims
  - `metrics:daily-snapshot` — Compute and store daily hospital metrics at midnight
  - `audit:cleanup` — Archive audit logs older than retention period
  - `data:retention` — Anonymize patient data after legal retention period
  - `notification:push` — Send push notifications via web push / FCM
  - `twilio:webhook-retry` — Retry failed webhook processing

---

## 16. Event Architecture (Pub/Sub)

**Observed:** Pusher real-time events for client notifications. No server-side event bus.

**Recommended internal event bus:**

```
Service Action
    │
    └── Event Bus (EventEmitter / Redis PubSub / RabbitMQ)
          │
          ├──► Audit Service (log every event)
          ├──► Pusher Service (notify connected clients)
          ├──► Metrics Service (update operational KPIs)
          ├──► Notification Service (push/email/SMS)
          └──► Webhook Service (outbound webhooks to partners)
```

**Events to emit:**

| Event | Trigger | Consumers |
|-------|---------|-----------|
| `visit.created` | Patient check-in | Queue, Metrics, Audit, Pusher |
| `visit.completed` | Consultation done | Billing, Metrics, Audit, Pusher |
| `clinical-note.created` | AI scribe complete | Pharmacy, Billing, Audit, Pusher |
| `lab.order.created` | Doctor orders lab | LabTech UI, Pusher |
| `lab.order.completed` | Lab tech enters results | Doctor UI, AI Translation, Pusher |
| `pharmacy.prescription.ready` | Pharmacist dispenses | Patient UI, WhatsApp, Pusher |
| `billing.claim.submitted` | Cashier submits claim | Admin UI, Metrics, Audit |
| `consent.granted` | Patient grants consent | Doctor UI, Audit |
| `consent.bypassed` | Emergency override | Audit, Admin UI |
| `adherence.reminder.sent` | Scheduler fires | Metrics, Audit |

---

## 17. Caching

**Observed:** In-memory `Map` for rate limiting state. No caching for database queries or API responses.

**Recommended:**
- **Redis** (Upstash or self-hosted):
  - Session cache (reduce DB lookups for JWT verification)
  - API response cache for read-heavy, slow-changing data (medication catalog, lab test catalog, staff list)
  - Rate limiting state (replace in-memory Map for horizontal scaling)
  - Queue position cache for instant display without DB query
  - Pusher event buffer for crash recovery
- **Application-level memoization:**
  - Prompt file cache (already implemented in `promptLoader.js`)
  - Config singleton (already `config.js`)
  - Prisma query result caching via `cacheStrategy`
- **CDN cache:**
  - Static assets (images, fonts, service worker)
  - API responses with `Cache-Control` headers for public data

---

## 18. Rate Limiting

**Observed:** Custom in-memory sliding window rate limiter in `rateLimit.js` using a `Map<ip, { count, resetAt }>`.

**Configurable limits:**
- Signup: 5/hour
- AI Scribe: 15/minute
- AI Report: 10/minute
- Vitals: 20/minute
- Staff API: 30/minute
- Default: 10/minute
- Cleanup interval: 5 minutes

**Recommended:**
- Replace in-memory with Redis-based rate limiting for horizontal scaling
- Use token bucket algorithm for more flexibility
- Per-endpoint rate limit configuration in database or config
- Per-user rate limits (not just per-IP) for authenticated endpoints
- Rate limit headers on all responses: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- Tiered limits: free/patient = lower, staff/doctor = higher

---

## 19. Security

**Observed:**
- bcrypt password hashing with salt rounds 10
- JWT-based session with signing secret
- HMAC consent token verification (SHA-256)
- Twilio webhook signature verification
- Role-based access control at middleware and handler level
- Patient-level consent guard
- Emergency bypass with audit logging
- Sentry PHI scrubbing configuration
- PostgreSQL Row-Level Security (RLS) configuration

**Additional production requirements:**
- **HTTPS enforcement** (TLS 1.3)
- **CORS strict configuration** (whitelist known origins)
- **Helmet.js** for security headers (X-Content-Type-Options, X-Frame-Options, CSP, HSTS)
- **API key rotation** for external services (Groq, Twilio, Pusher)
- **SQL injection prevention** (Prisma parameterized queries — already safe)
- **XSS prevention** (React's JSX escaping — already safe; CSP headers for defense in depth)
- **CSRF protection** for state-changing operations (Next.js API routes are same-origin only)
- **Secrets management** via environment variables (already done) → migrate to secret manager (HashiCorp Vault, AWS Secrets Manager)
- **Data encryption at rest** (PostgreSQL TDE or application-level encryption for PHI fields)
- **Data encryption in transit** (TLS for all external communications)
- **Session invalidation on password change**
- **Input sanitization** for webhook payloads and user-generated content
- **Audit log immutability** (append-only table, no update/delete allowed)
- **Rate limiting on auth endpoints** (already configured)
- **Account lockout** after failed attempts
- **Password policy** (minimum length, complexity, rotation)
- **Dependency vulnerability scanning** (npm audit, Snyk)

---

## 20. Scalability

**Observed:**
- Single-instance design (no Redis, no clusters, no multi-region)
- PostgreSQL connection pooling with `@prisma/adapter-pg`
- Next.js server with Turbopack (cold starts improved)
- Docker container with resource limits (512MB memory)

**Horizontal scaling considerations:**
- Next.js API routes are stateless — can scale horizontally behind a load balancer
- Session state is in JWT (not server memory) — no sticky sessions needed
- Rate limiting must move from in-memory to Redis for distributed instances
- Pusher channels handle real-time across instances
- Background scheduler must be singleton (only one instance runs jobs)
  - Use Redis lock or leader election
  - Or extract scheduler into separate service

**Vertical scaling:**
- Increase PostgreSQL connection pool size with more instances
- Increase Node.js memory limit (currently 512MB container limit)

---

## 21. API Versioning

**Recommended:**
- URL prefix versioning: `/api/v1/`, `/api/v2/`
- Version-specific route handlers in versioned directories:
  ```
  src/app/api/v1/visits/route.js
  src/app/api/v2/visits/route.js
  ```
- Deprecation headers: `Sunset: Sat, 31 Dec 2026 23:59:59 GMT`
- Minimum 6-month deprecation notice before removing old version
- Version changelog published in API docs

---

## 22. Testing Strategy

**Observed:**
- Playwright E2E tests in `tests/regression/` covering auth, billing, lab, pharmacy, security
- No unit tests
- No integration tests
- No contract tests

**Recommended:**

| Layer | Tool | Scope |
|-------|------|-------|
| Unit (services) | Vitest / Jest | All service functions, DDI engine, billing aggregator, consent token, DTO parsing |
| Integration (API) | Supertest + Vitest | Each API endpoint with real/mocked DB, test auth middleware, RBAC, request validation, error handling |
| Integration (DB) | Prisma test fixtures | Query patterns, seed data, RLS policies, migration rollback |
| AI | Vitest | Prompt template loading, response parsing, fallback logic, token counting |
| E2E | Playwright | Critical user journeys: patient check-in → doctor scribe → pharmacy dispense → cashier billing |
| E2E | Playwright | Offline sync, real-time Pusher updates, consent flow, emergency bypass |
| Security | OWASP ZAP | API scanning, auth bypass, injection, rate limit bypass |
| Performance | k6 / autocannon | Load test: queue polling, AI scribe concurrent requests, billing aggregator |

**Testing infrastructure:**
- Test database (separate PostgreSQL instance or Neon branch)
- AI mock (return deterministic JSON responses)
- Pusher mock (verify events emitted)
- Twilio mock (verify webhook signature verification)
- CI pipeline: lint → unit → integration → E2E (Playwright)

---

## 23. Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DNS (Cloudflare)                          │
├─────────────────────────────────────────────────────────────────┤
│                    CDN / WAF (Cloudflare)                        │
├─────────────────────────────────────────────────────────────────┤
│                  Load Balancer (ALB / Nginx)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           Docker Swarm / Kubernetes Cluster               │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │ Next.js  │  │ Next.js  │  │ Next.js  │  (auto-scaled)│   │
│  │  │ Instance │  │ Instance │  │ Instance │              │   │
│  │  │    #1    │  │    #2    │  │    #3    │              │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘              │   │
│  │       │             │             │                    │   │
│  │  ┌────▼─────────────▼─────────────▼──────────────┐    │   │
│  │  │           Scheduler (Singleton)                │    │   │
│  │  └───────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         External Dependencies                             │   │
│  │  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐  │   │
│  │  │PostgreSQL│  │  Redis   │  │  S3    │  │  Pusher  │  │   │
│  │  │ (Neon)   │  │(Upstash) │  │(R2/S3) │  │(WebSocket)│  │   │
│  │  └──────────┘  └──────────┘  └────────┘  └──────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```
