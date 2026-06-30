# Git Workflow Standards

## Branch Naming

Branches follow a prefix/slug pattern:

| Prefix     | Purpose                        | Example                        |
|------------|--------------------------------|--------------------------------|
| `feat/`    | New feature                    | `feat/patient-vital-tracker`   |
| `fix/`     | Bug fix                        | `fix/kiosk-phone-validation`   |
| `chore/`   | Maintenance, tooling           | `chore/update-dependencies`    |
| `docs/`    | Documentation                  | `docs/api-lab-endpoints`       |
| `refactor/`| Code restructuring             | `refactor/ai-service-layer`    |
| `test/`    | Test additions                 | `test/billing-claim-workflow`  |
| `perf/`    | Performance improvements       | `perf/queue-query-optimization`|

Branch names use `kebab-case`. Keep branches short-lived — less than 3 days of work.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]
[optional footer]
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`, `ci`, `build`.

Scopes: `auth`, `patient`, `doctor`, `pharmacy`, `lab`, `billing`, `admin`, `ai`, `ui`, `api`, `db`, `project`.

Rules:
- Description starts with lowercase, no period at end.
- Imperative mood: "add", not "added" or "adds".
- Body explains motivation and context, not what changed.
- Breaking changes include `BREAKING CHANGE:` in footer.

## Pull Requests

1. Title follows conventional commit format.
2. Description includes:
   - Summary of changes.
   - Motivation and context.
   - Testing approach.
3. Checklist for quality:
   - Code follows coding standards.
   - Tests added or updated.
   - Documentation updated.
   - No new warnings or errors.
   - Breaking changes documented.
4. At least one maintainer review required.
5. All CI checks must pass.
6. Squash-merge into main with a clean commit message.

## Code Review Expectations

- Review for correctness, security, performance, and maintainability.
- Verify test coverage.
- Check for PHI exposure in logs or responses.
- Ensure error handling covers edge cases.
- Confirm documentation is updated.
- Comments should be constructive and specific.

## Workflow

- `main` is the primary branch. It is always deployable.
- Feature branches branch from `main` and merge back to `main`.
- No direct commits to `main` — all changes go through PRs.
- Rebasing is preferred over merge commits for feature branches.
- Delete feature branches after merge.

## Prohibited

- Force-pushing to `main`.
- Committing secrets, credentials, or PHI.
- Committing large binary files.
- Committing `.env` files or environment-specific configuration.
- Committing with `--no-verify` to bypass hooks.
