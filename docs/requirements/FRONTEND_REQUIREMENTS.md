# Frontend Requirements — MediLink OS

## 1. Product Overview

MediLink OS is a single-page healthcare operations platform serving a single hospital deployment. It is **not multi-tenant**. The frontend is a client-side rendered React application delivered via Next.js App Router. It provides seven role-specific dashboards ("modes") within a shared shell, real-time queue visualization, AI-assisted clinical documentation, financial operations, laboratory workflows, pharmacy dispensing, and patient self-service.

**Observed behavior:** All pages are `'use client'`. There is no static generation, no server components for pages, and no TypeScript. The architecture document states this is intentional.

**Assumption:** For a production rewrite, SSR/SSG should be adopted for performance and SEO where appropriate, and TypeScript should replace JavaScript for type safety.

---

## 2. User Roles

| Role | Slug (JWT) | Description |
|------|-----------|-------------|
| Patient | `patient` | Self-service: view journey, vitals, lab reports, messages, consents, blockchain locker, preventive care |
| Doctor | `doctor` | Clinical: live queue, AI scribe, patient history, lab results, consultation wizard, DDI |
| Admin | `admin` | Command center: ops intelligence, revenue leakage, staff management, ward management, audit logs |
| Nurse | `nurse` | Triage: patient queue, vitals entry, bed status |
| Pharmacist | `pharmacist` | Pharmacy: prescription queue, drug inventory, DDI override |
| Cashier | `cashier` | Billing: billing dashboard, claims manager, payments |
| Lab Tech | `labTech` | Laboratory: test orders, specimen collection, result entry, report review |

---

## 3. Complete Page Hierarchy

```
/login                          — Authentication (Login + Signup tabs)
/kiosk                          — Public patient self check-in (no auth)
/ (dashboard)                   — Role-dispatched mode container
  ├── patient/                  — Patient Mode (My Health)
  │   ├── My Journey            — Visit timeline, prescriptions, upcoming appointments
  │   ├── Vital Tracker         — Time-series vital logs with trend charts
  │   ├── Hospital Messages     — In-app chat, WhatsApp history
  │   ├── Lab Reports           — AI-translated lab results
  │   ├── Blockchain Locker     — Decentralized health record vault
  │   └── My Consents           — Consent management & audit log
  ├── doctor/                   — Doctor Mode (Clinical Ops)
  │   ├── Live Queue            — Real-time patient queue with triage status
  │   ├── AI Scribe             — Voice transcript → SOAP note pipeline
  │   ├── Consultation Wizard   — 5-step guided consultation (Patient Info → Symptoms → AI Assessment → DDI → Finalize)
  │   ├── Patient History       — Past visits, notes, lab results
  │   └── Lab Results           — Completed lab reports
  ├── admin/                    — Admin Mode (Command Center)
  │   ├── Command Center        — Real-time ops dashboard, KPIs, system health
  │   ├── Staff & Tasks         — Staff roster, shift scheduling, attendance
  │   ├── Ward Management       — Bed occupancy, acuity triage, maintenance, discharge tracking
  │   ├── Ops Intelligence      — Trend analytics, wait times, no-show rates
  │   └── Revenue Leakage       — Claims risk scoring, flagged claims, recoverable amounts
  ├── nurse/                    — Nurse Mode (Nursing Ops)
  │   ├── Patient Queue         — Triage queue showing patients needing vitals
  │   ├── Vitals Entry          — BP, HR, temp, SpO2 capture form
  │   └── Bed Status            — Ward bed availability overview
  ├── pharmacist/               — Pharmacy Mode
  │   ├── Prescription Queue    — Pending prescriptions with DDI warnings
  │   └── Drug Inventory        — Stock levels, batch tracking, expiry alerts
  ├── cashier/                  — Billing Mode
  │   ├── Billing Dashboard     — Claims summary, collections, outstanding
  │   └── Claims Manager        — CRUD claims, submit, adjust, record payments
  └── labTech/                  — Laboratory Mode
      ├── Test Orders           — Lab order queue with status workflow
      └── Completed Reports     — Reviewed reports ready for doctor review
```

---

## 4. Navigation Flow

The app uses a **shell layout** with persistent Sidebar + Topbar. The `page.js` dispatches which mode component renders based on JWT role.

```
/login ──(auth success)──▶ / (DashboardContainer)
                                │
                    ┌───────────┼────────────┐
                    │ role map  │            │
                    ▼           ▼            ▼
              PatientMode  DoctorMode ...  LabTechMode
                    │           │                │
              (sidebar nav to (sidebar nav to  (sidebar nav to
               sub-views)     sub-views)       sub-views)
```

**Observed:** All sub-views are rendered as inline sections within the mode component using `useState` toggling. There is no actual routing (no `/doctor/queue` path). The sidebar links are `href="#"` anchors that do nothing — navigation is state-driven, not URL-driven.

**Recommended:** Implement actual route groups for each mode (`/doctor/queue`, `/doctor/scribe`, `/doctor/lab-results`) using Next.js parallel routes or nested layouts. This enables deep linking, browser history support, and better code splitting.

---

## 5. Component Architecture

```
RootLayout (layout.js)
└── AuthProvider (SessionProvider)
    └── DashboardContainer (page.js)
        ├── OfflineBanner
        ├── Toast (portal)
        ├── SidebarOverlay (mobile)
        ├── Sidebar
        │   ├── BrandLogo
        │   └── NavSection[]
        │       └── NavItem[]
        ├── MainWrapper
        │   ├── Topbar
        │   │   ├── MobileHamburger
        │   │   ├── ModeSwitcher (desktop segmented / mobile dropdown)
        │   │   ├── SearchBar
        │   │   ├── LiveStatus
        │   │   ├── NotificationBell
        │   │   ├── SettingsButton
        │   │   ├── UserProfile
        │   │   └── SignOutButton
        │   └── ContentArea
        │       └── ErrorBoundary
        │           └── PageTransition (Framer Motion)
        │               └── ModeComponent (conditional render)
        │                   ├── PatientMode
        │                   ├── DoctorMode
        │                   ├── AdminMode
        │                   ├── NurseMode
        │                   ├── PharmacyMode
        │                   ├── CashierMode
        │                   └── LabTechMode
        │
        └── Consolidated UI Components (shared)
            ├── Card / CardHeader / CardTitle
            ├── Button (primary, outline, ghost, danger)
            ├── Badge (success, danger, warning, info, neutral, primary)
            ├── StatCard
            ├── PulseDot
            ├── AnimatedCard
            ├── DataTable
            ├── StatusBadge
            ├── Modal / Drawer
            ├── ConfirmDialog
            ├── Skeleton / LoadingSpinner
            └── EmptyState
```

---

## 6. State Management Strategy

**Observed:** Zustand store with a single global store containing queue, messages, adminMetrics, and toast state.

**Recommended architecture:**

```
@/store/
├── useAuthStore.js         — Session user, role, permissions (derived from NextAuth)
├── useQueueStore.js        — Visit queue, real-time subscription, filters
├── usePatientStore.js      — Selected patient context, vitals, history
├── useClinicalStore.js     — Current consultation, transcript, AI note, DDI warnings
├── useBillingStore.js      — Claims list, active claim, payment state
├── usePharmacyStore.js     — Prescriptions, inventory, dispensing state
├── useLabStore.js          — Lab orders, selected order, result form
├── useNotificationsStore.js— Toast queue, real-time alerts, unread count
├── useUiStore.js           — Sidebar state, theme, active mode, modals
└── useOfflineStore.js      — Pending sync count, online status, mutation queue
```

**Principles:**
- Zustand slices are **domain-separated** — not one monolithic store.
- Server state (queue, metrics, messages) is **fetched and cached**, not stored redundantly.
- Use React Query / TanStack Query for server state with optimistic updates, background refetching, and cache invalidation.
- Zustand holds **client-only UI state** (active tab, form state, modal open/close, selected item).
- Pusher events invalidate React Query caches rather than mutating Zustand directly.

---

## 7. Authentication Flow

1. User visits `/login` → either enters credentials or clicks demo role card.
2. `signIn('credentials', { email, password, redirect: false })` is called.
3. NextAuth v5 Credentials provider verifies against `prisma.user` with bcrypt.
4. On success, JWT is created containing `{ id, name, email, role, department, patientId, doctorId }`.
5. Session callback exposes these fields to the client.
6. On success, `router.push('/')` redirects to dashboard.
7. Middleware (`proxy.js`) protects all routes except `/login`, `/api/auth/*`, `/api/health`, `/api/kiosk`, static assets.
8. Unauthenticated API requests receive 401 JSON. Unauthenticated pages redirect to `/login?callbackUrl=...`.
9. Session `maxAge` is 8 hours.

**Recommended additions:**
- OAuth providers (Google, Microsoft) for staff SSO.
- Passwordless email magic link for patients.
- MFA via TOTP for admin/doctor roles.
- Session rotation on privilege escalation.
- Rate-limit login attempts per IP (5 attempts/minute).
- Account lockout after 10 failed attempts.

---

## 8. Dashboard Design

Each role-mode dashboard follows this pattern:

```
┌──────────────────────────────────────────────────┐
│ PageHeader: Title + Description + Action Button  │
├──────────────────────────────────────────────────┤
│ StatGrid (3-6 stat cards)                        │
├──────────────────────────────────────────────────┤
│ DashboardGrid (left: primary content, right:     │
│  secondary/sidebar content)                      │
│ ┌─────────────────┬────────────────────────┐     │
│ │ Primary Panel   │ Secondary Panel        │     │
│ │ e.g. Live Queue │ e.g. System Metrics    │     │
│ │ DataTable/Cards │ Mini charts/KPIs       │     │
│ └─────────────────┴────────────────────────┘     │
├──────────────────────────────────────────────────┤
│ Bottom sections (tabular data, audit logs, etc.) │
└──────────────────────────────────────────────────┘
```

**Doctor Dashboard Layout (3-column):**
```
┌──────────┬──────────────────┬──────────┐
│ Queue    │ Consultation     │ Context  │
│ (1fr)    │ Workspace (2fr)  │ Panel    │
│          │                  │ (1fr)    │
│ Patient  │ Transcript +     │ Patient  │
│ list     │ AI Note +        │ History  │
│          │ Vitals           │ Lab      │
│          │                  │ Results  │
└──────────┴──────────────────┴──────────┘
```

**Nurse Triage Layout (2-column):**
```
┌──────────┬──────────────────┐
│ Pending  │ Vitals Capture   │
│ Queue    │ Form             │
│ (1fr)    │ (2fr)            │
└──────────┴──────────────────┘
```

---

## 9. Responsive Behavior

**Breakpoints:**
- Desktop: ≥1024px — full sidebar + topbar with segmented switcher
- Tablet: 768-1023px — sidebar visible, reduced spacing, hidden right column on Doctor grid
- Mobile: <768px — sidebar becomes off-canvas drawer, grid collapses to single column, search hidden, user name hidden, mode switcher becomes dropdown

**Mobile specific:**
- `--topbar-height` reduces to 56px
- Sidebar transforms to slide-out drawer with overlay backdrop
- `dashboard-grid` becomes `1fr` single column
- `stat-grid` becomes `2-column` grid
- All touch targets ≥40px height
- Search bar hidden on mobile
- `doctor-grid` right column hidden
- Framer Motion `AnimatePresence` for smooth transitions

---

## 10. Accessibility Requirements

**Observed:**
- ARIA live region (`role="status"`, `aria-live="polite"`) for screen reader announcements (Pusher queue events write to `window.__ariaAnnounce`)
- `:focus-visible` outline styling with `2px solid var(--color-primary-light)`
- Semantic HTML (`<header>`, `<nav>`, `<main>`, `<aside>`)
- Color contrast via CSS variables

**Recommended (production minimum):**
- WCAG 2.1 AA compliance target
- All interactive elements keyboard accessible
- Focus trap in modals and drawers
- Skip-to-content link
- All icons have `aria-hidden="true"` or accessible labels
- Form inputs have associated `<label>` elements
- Error messages linked to inputs via `aria-describedby`
- Color not the sole indicator of status (use icons + text)
- Reduced motion media query for Framer Motion animations
- Screen reader announcements for loading states (loading → loaded transitions)
- High-contrast mode support

---

## 11. Design System

**Observed CSS custom properties in `globals.css`:**

| Token Category | Examples |
|---------------|----------|
| Colors | `--color-primary: #1e40af`, `--color-secondary: #0f766e` |
| Surfaces | `--color-background: #f0f4f8`, `--color-surface: #ffffff` |
| Text | `--color-text-main: #0f172a`, `--color-text-muted: #64748b` |
| Status | `--color-success: #059669`, `--color-danger: #dc2626`, `--color-warning: #d97706`, `--color-info: #0284c7` |
| Spacing | 8px base system: `--space-1` through `--space-12` |
| Typography | Inter font, 6 sizes from `xs` to `3xl` |
| Shadows | 6 levels from `xs` to `xl`, plus colored variants |
| Radius | 6 levels from `sm` to `full` |
| Transitions | `fast` (120ms), `base` (200ms), `slow` (350ms), `spring` (400ms) |
| Layout | `--sidebar-width: 240px`, `--topbar-height: 60px` |

**Recommended:**
- Migrate to Tailwind CSS with a design token plugin (or CSS modules + PostCSS design token transform)
- Use a shared `tokens.json` that generates both CSS variables and JS constants
- Component library (Radix UI primitives or Headless UI) for accessible dialog, popover, select, dropdown, combobox

---

## 12. Theme Architecture

**Observed:** No dark mode implementation. Single light theme defined in `globals.css`.

**Recommended:**
- CSS custom properties with `[data-theme="dark"]` overrides
- Theme toggle persisted in `localStorage`
- System preference detection via `prefers-color-scheme`
- Framer Motion color transition when switching themes
- Dark mode for all surfaces, text, borders, shadows, and status colors

---

## 13. Routing

**Observed:**
- Single page at `/` with state-driven sub-view switching
- No URL-based routing for sub-views
- No deep linking support
- No browser back/forward handling for sub-navigation

**Recommended:**
- Next.js App Router route groups:
  ```
  /(patient)/dashboard
  /(patient)/vitals
  /(patient)/messages
  /(patient)/lab-reports
  /(doctor)/queue
  /(doctor)/scribe
  /(doctor)/lab-results
  /(admin)/command-center
  /(admin)/staff
  /(admin)/wards
  /(nurse)/triage
  /(pharmacist)/prescriptions
  /(pharmacist)/inventory
  /(cashier)/dashboard
  /(cashier)/claims
  /(labtech)/orders
  /(labtech)/reports
  ```
- Role-based route protection in layout-level middleware
- Active route highlighted in sidebar via `usePathname()`
- `loading.js` files for route-level loading states
- `error.js` files for route-level error boundaries

---

## 14. Error Handling

**Observed:**
- React Error Boundary at mode-level catches exceptions and shows "Reconnect Subsystem" UI
- API routes catch errors and return JSON with appropriate status codes
- Console warnings on non-critical failures (e.g., audit log write failure)
- No raw error internals exposed to client

**Recommended:**
- Global error boundary at `app/error.js` level
- Route-level error boundaries per mode group
- Sentry integration for both client and server errors (already configured)
- Error display component with retry action
- Offline error state for network failures
- Form-level error messages (inline validation)
- Toast notifications for transient errors
- Audit log entries for critical errors

---

## 15. Loading States

**Observed:**
- Zustand `isLoading*` flags for queue, metrics, messages
- Spinner with `Loader2` + `spin` animation
- Skeleton loader CSS class with shimmer animation

**Recommended:**
- Skeleton components matching card/list shapes for each view
- Suspense boundaries with fallbacks for route-level loading
- Progressive loading: skeleton → content with fade-in animation
- Streaming SSR for data-dependent sections
- Optimistic UI updates for mutations (already partially implemented)
- Loading indicators on buttons during async operations

---

## 16. Form Validation

**Observed:** Minimal inline validation (checking `phone.length < 5`, `symptoms.trim().length > 0`).

**Recommended:**
- Zod schemas for all form data (shared between client and server)
- Real-time validation on blur
- Error messages displayed inline below each field
- Disabled submit button until form is valid
- Unsaved changes warning on navigation
- Auto-save draft for long forms (consultation wizard)
- Form state persisted in sessionStorage on page refresh

---

## 17. Permissions

**Observed:**
- Two-layer frontend RBAC:
  1. `ROLE_MODE_MAP` — maps JWT role to allowed mode slugs
  2. `handleSetActiveMode()` — silently rejects unauthorized mode switches
- Sidebar renders only the current role's nav items
- Topbar mode switcher only shows allowed modes
- API middleware (`proxy.js`) enforces endpoint-level role restrictions
- `withRoleGuard()` HOF enforces role checks in API handlers
- `consentGuard.js` enforces patient-level consent for data access
- Emergency Break Glass override with audit logging

**Recommended:**
- Permission matrix defined in a single source of truth (e.g., `permissions.json` or database table)
- Feature flags per role (not just page-level, but button-level visibility)
- Action-level permissions: `canCreatePatient`, `canDispenseMedication`, `canOverrideDDI`, `canBypassConsent`
- Frontend permission hook: `usePermission('billing:claim:submit')` → boolean
- Backend permission middleware using same matrix
- Audit log every denied access attempt (already partially implemented)

---

## 18. Charts

**Observed:** No chart library included. Dashboard shows raw numbers without visualization.

**Recommended:**
- Recharts or visx for all data visualization
- Admin dashboard:
  - Line chart: Daily patient volume (7-day rolling)
  - Bar chart: Wait times by hour/doctor
  - Pie/donut chart: Revenue by category (consultation, medication, lab, ward)
  - Area chart: Experience score trend
  - Heatmap: Peak hours for staffing optimization
- Patient dashboard:
  - Line chart: Vital trends (BP, HR, glucose over time)
  - Radar/spider chart: Health metrics overview
- Doctor dashboard:
  - Bar chart: Consultation completion rate
  - Gauge: Queue pressure indicator
- Cashier dashboard:
  - Stacked bar: Claims by status (DRAFT, SUBMITTED, PAID, REJECTED)
  - Funnel: Claims rejection analysis

---

## 19. Notifications

**Observed:**
- Toast component (Zustand `toast` state, auto-dismiss after 4s)
- Real-time Pusher events: `queue-updated`, `pharmacy-updated`, `lab-order-created`, `message-received`, `compliance-reminded`
- Service Worker for offline caching
- Capacitor local notifications for medication reminders

**Recommended:**
- Toast notification queue (stack multiple toasts)
- Notification types: success, error, warning, info
- In-app notification center with history (stored in DB)
- Push notifications via service worker (web push API)
- Sound cues for critical alerts (already partially implemented with Web Audio API)
- Badge count on sidebar/Topbar notification bell
- Notification preferences per user role
- Email/SMS/WhatsApp notification channels (already partially implemented)
- Notification grouping and deduplication

---

## 20. Performance Optimizations

**Observed:**
- Service Worker for offline caching (`/sw.js`)
- IndexedDB offline mutation queue
- Zustand minimises re-renders via selector equality
- Framer Motion `layoutId` for shared layout animations
- `useMemo` for role mode computation

**Recommended:**
- Code splitting via route groups and dynamic imports
- Image optimization with `next/image`
- Bundle analysis with `@next/bundle-analyzer`
- React.lazy + Suspense for heavy components (consultation wizard, charts)
- Virtual scrolling for long lists (queue, claims, lab orders) via `react-window` or `@tanstack/virtual`
- Debounced search inputs
- Memoized selectors for Zustand (already partially using Zustand)
- Persistent caching of API responses (React Query cache)
- Prefetching of likely navigation targets
- Optimized bundle: tree-shake lucide-react icons (import individually)
- Webpack/terser config for production minification
- CDN for static assets
- Font subsetting for Inter variable font

---

## 21. Folder Structure (Recommended)

```
src/
├── app/                          # Next.js App Router (route groups)
│   ├── layout.js                 # Root layout
│   ├── page.js                   # Dashboard redirect / role dispatch
│   ├── login/
│   ├── kiosk/
│   ├── (patient)/                # Patient route group
│   │   ├── layout.js
│   │   ├── dashboard/
│   │   ├── vitals/
│   │   ├── messages/
│   │   ├── lab-reports/
│   │   ├── blockchain/
│   │   └── consents/
│   ├── (doctor)/                 # Doctor route group
│   │   ├── layout.js
│   │   ├── queue/
│   │   ├── scribe/
│   │   ├── patient/[id]/
│   │   └── lab-results/
│   ├── (admin)/                  # Admin route group
│   │   ├── layout.js
│   │   ├── command-center/
│   │   ├── staff/
│   │   ├── wards/
│   │   ├── intelligence/
│   │   └── revenue/
│   ├── (nurse)/
│   │   ├── layout.js
│   │   ├── triage/
│   │   └── vitals/
│   ├── (pharmacist)/
│   │   ├── layout.js
│   │   ├── prescriptions/
│   │   └── inventory/
│   ├── (cashier)/
│   │   ├── layout.js
│   │   ├── billing/
│   │   └── claims/
│   ├── (labTech)/
│   │   ├── layout.js
│   │   ├── orders/
│   │   └── reports/
│   └── api/                      # API routes (unchanged structure)
│
├── components/                   # Shared UI components
│   ├── ui/                       # Design system primitives
│   │   ├── Button/
│   │   ├── Card/
│   │   ├── Badge/
│   │   ├── Modal/
│   │   ├── Toast/
│   │   ├── DataTable/
│   │   ├── Skeleton/
│   │   ├── EmptyState/
│   │   ├── ErrorBoundary/
│   │   └── LoadingSpinner/
│   ├── layout/                   # Shell components
│   │   ├── Sidebar/
│   │   ├── Topbar/
│   │   ├── ModeSwitcher/
│   │   └── OfflineBanner/
│   ├── forms/                    # Form components
│   │   ├── VitalsForm/
│   │   ├── ConsentForm/
│   │   └── PatientSearch/
│   ├── charts/                   # Chart components
│   │   ├── PatientVolumeChart/
│   │   ├── WaitTimeChart/
│   │   ├── RevenueChart/
│   │   └── VitalTrendChart/
│   └── ...domain-specific components
│
├── hooks/                        # Custom hooks
│   ├── useQueue.js
│   ├── useMetrics.js
│   ├── usePatient.js
│   ├── useBilling.js
│   ├── usePharmacy.js
│   ├── useLabOrders.js
│   ├── usePermissions.js
│   ├── useOnlineStatus.js
│   └── usePusher.js
│
├── stores/                       # Zustand stores (domain-split)
│   ├── uiStore.js
│   ├── queueStore.js
│   └── notificationStore.js
│
├── lib/                          # Utilities
│   ├── api/                      # API client (fetch wrappers)
│   │   ├── client.js
│   │   └── queries.js
│   ├── validation/               # Zod schemas
│   │   └── schemas.js
│   ├── pusher.js
│   ├── offlineSync.js
│   ├── native.js
│   └── formatting.js
│
└── types/                        # TypeScript types (if migrating)
    └── index.ts
```

---

## 22. Production Architecture

```
┌─────────────────────────────────────────────────────┐
│                    CDN (Vercel Edge)                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │ Static      │  │ Image       │  │ Service     │ │
│  │ Assets      │  │ Optimization│  │ Worker      │ │
│  └─────────────┘  └─────────────┘  └─────────────┘ │
├─────────────────────────────────────────────────────┤
│                Next.js Application Server             │
│  ┌─────────────────────────────────────────────────┐ │
│  │ Middleware (proxy.js) — Auth + RBAC + Redirect  │ │
│  ├─────────────────────────────────────────────────┤ │
│  │ App Router                                      │ │
│  │  ┌─────────┐ ┌─────────┐ ┌──────────────────┐  │ │
│  │  │ Pages   │ │ API     │ │ Server Actions   │  │ │
│  │  │ (SSR)   │ │ Routes  │ │ (future)         │  │ │
│  │  └─────────┘ └─────────┘ └──────────────────┘  │ │
│  ├─────────────────────────────────────────────────┤ │
│  │ Services Layer                                  │ │
│  │  ┌──────────┐ ┌──────────┐ ┌─────────────────┐ │ │
│  │  │ Auth     │ │ AI/LLM  │ │ Billing         │ │ │
│  │  │ Service  │ │ Service  │ │ Service         │ │ │
│  │  ├──────────┤ ├──────────┤ ├─────────────────┤ │ │
│  │  │ Pharmacy │ │ Lab      │ │ Communication   │ │ │
│  │  │ Service  │ │ Service  │ │ Service         │ │ │
│  │  └──────────┘ └──────────┘ └─────────────────┘ │ │
│  ├─────────────────────────────────────────────────┤ │
│  │ Background Jobs (Scheduler)                     │ │
│  │ ┌─────────────────────────────────────────────┐ │ │
│  │ │ Adherence Reminder Poller (15s interval)    │ │ │
│  │ │ Webhook Processor                           │ │ │
│  │ │ Data Retention Cleanup (daily cron)         │ │ │
│  │ └─────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────┤
│              External Services                        │
│  ┌──────────┐ ┌──────────┐ ┌────────┐ ┌──────────┐  │
│  │PostgreSQL│ │  Pusher   │ │ Groq   │ │ Sentry   │  │
│  │ (Neon)   │ │(WebSocket)│ │ (LLM)  │ │(Monitoring)│ │
│  ├──────────┤ ├──────────┤ ├────────┤ ├──────────┤  │
│  │ Twilio   │ │ Redis    │ │ S3/    │ │ Upstash  │  │
│  │ (WhatsApp)│ │(optional)│ │Blob    │ │(optional)│  │
│  └──────────┘ └──────────┘ └────────┘ └──────────┘  │
└─────────────────────────────────────────────────────┘
```
