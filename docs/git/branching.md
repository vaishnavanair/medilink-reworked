# Git Branching Strategy

MediLink OS follows a trunk-based development model with short-lived branches and frequent integration into `main`.

---

## Branch Types

### `main`

The primary branch. Always deployable. All production releases are cut from `main`. Protected — no direct commits allowed.

### `develop`

(Optional) Integration branch for feature work before merging to `main`. Used when multiple features need coordinated testing before release. Not required for the current single-team workflow — `main` serves as both the integration and release branch.

### `feature/*`

Branches for new features, improvements, and non-critical fixes. Branch from `main`, merge back to `main`.

| Pattern            | Purpose                        | Example                           |
|--------------------|--------------------------------|-----------------------------------|
| `feat/<slug>`      | New feature                    | `feat/patient-vital-tracker`      |
| `fix/<slug>`       | Bug fix                        | `fix/kiosk-phone-validation`      |
| `chore/<slug>`     | Maintenance, tooling           | `chore/update-dependencies`       |
| `docs/<slug>`      | Documentation                  | `docs/api-lab-endpoints`          |
| `refactor/<slug>`  | Code restructuring             | `refactor/ai-service-layer`       |
| `test/<slug>`      | Test additions                 | `test/billing-claim-workflow`     |
| `perf/<slug>`      | Performance improvement        | `perf/queue-query-optimization`   |

### `release/*`

Release candidate branches. Created from `main` when a release is being prepared. Only bug fixes and documentation updates are allowed on release branches.

Pattern: `release/v<major>.<minor>.<patch>`

### `hotfix/*`

Emergency branches for production issues that cannot wait for the regular release cycle. Branch from the release tag, fix, then merge back to both `main` and the active release branch.

Pattern: `hotfix/<short-description>`

---

## Branch Lifecycle

1. Create a feature branch from `main`.
2. Make changes and commit following conventional commit standards.
3. Open a pull request against `main`.
4. Address review feedback.
5. Upon approval, squash-merge into `main`.
6. Delete the feature branch.
7. `main` is deployed (either immediately or in the next release cycle).

---

## Merge Strategy

- **Feature branches:** Squash-merge into `main`. This produces a single clean commit and keeps the commit history linear.
- **Release branches:** Merge commit into `main` to preserve the release boundary.
- **Hotfix branches:** Merge commit into `main` and cherry-pick or merge into the active release branch.

---

## Naming Conventions

- Branch names use `kebab-case`.
- Slashes separate the type prefix from the description: `feat/patient-vital-tracker`.
- Keep branch names short but descriptive (under 50 characters).
- No trailing slashes.
- No special characters beyond hyphens and forward slashes.

---

## Prohibited

- Direct commits to `main`.
- Force-pushing to `main` or `release/*` branches.
- Long-lived branches (target: under 3 days).
- Branches with unresolved conflicts when opening a PR.
- Branches names with issue numbers only — include a descriptive slug.
