# ADR-001: Monorepo Architecture

**Status:** Accepted

**Date:** 2026-06-30

**Author:** Lead Software Architect

---

## Context

MediLink OS is a healthcare operations platform with multiple applications (Next.js frontend, FastAPI backend) and shared packages (UI components, types, utilities, configuration). The team needs a repository structure that enables:

- Atomic cross-cutting changes across frontend and backend.
- Shared type definitions and validation schemas between client and server.
- Consistent tooling, linting, and formatting across all packages.
- Simplified dependency management for shared libraries.
- Single CI pipeline that validates the entire system.

The alternatives of polyrepo (separate repositories per application) and monorepo were evaluated.

### Key Factors

- The frontend and backend share domain types, validation schemas, and utility functions.
- Business logic changes often span both frontend and backend (e.g., adding a claim field must update the schema, API, and UI).
- The team is small and benefits from reduced coordination overhead.
- A monorepo simplifies version alignment across packages.

---

## Decision

Adopt a monorepo architecture using pnpm workspaces with Turborepo for build orchestration.

### Structure

```
medilink-os/
├── apps/          # Deployable applications
│   ├── web/       # Next.js frontend
│   └── api/       # FastAPI backend
├── packages/      # Shared libraries
│   ├── ui/        # React component library
│   ├── shared/    # Utilities and helpers
│   ├── types/     # TypeScript type definitions
│   └── config/    # ESLint, TypeScript presets
├── docs/          # Documentation
├── scripts/       # Automation
└── infrastructure/# Deployment configs
```

---

## Alternatives Considered

### Polyrepo (Separate Repositories)

- **Pros:** Independent versioning, independent CI, team autonomy.
- **Cons:** Cross-repo changes require multiple PRs and coordinated releases. Shared type definitions require a separate npm publish workflow. Increased overhead for a small team.

### Single Repository without Workspaces

- **Pros:** Simple to set up.
- **Cons:** No dependency isolation between packages. Difficult to build independent subsets. No clear ownership boundaries.

### Nx Monorepo

- **Pros:** Advanced build graph, distributed caching, code generation.
- **Cons:** Heavier tooling, steeper learning curve. Nx's task orchestration and caching are powerful but add complexity beyond what Turborepo provides for this project's needs.

---

## Consequences

### Positive

- **Atomic changes:** A single PR can update schema definitions, API handlers, and UI components.
- **Shared types:** TypeScript types are defined in `packages/types` and consumed by both `apps/web` and `apps/api`, ensuring type consistency.
- **Unified tooling:** ESLint, TypeScript, and formatting configurations are defined in `packages/config` and inherited by all packages.
- **Simplified CI:** One pipeline builds, lints, and tests the entire system.
- **Single version:** All packages are versioned together, eliminating dependency mismatch issues.

### Negative

- **Repository size:** The repository will grow larger over time. Git performance may degrade with very long history. Mitigation: `.gitignore` excludes build artifacts and dependencies.
- **CI time:** All packages are built in CI even when only one changes. Mitigation: Turborepo caching skips unchanged packages.
- **Access control:** Cannot restrict access to specific packages. Mitigation: Not a concern for a single-team project. CODEOWNERS can enforce review requirements.

### Mitigations

- Turborepo caching for incremental builds.
- pnpm workspace isolation prevents accidental cross-package dependencies.
- Clear package boundaries and README files define ownership.
- CODEOWNERS file for review requirements.

---

## Related

- [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
- [CONTRIBUTING.md](../../CONTRIBUTING.md)
