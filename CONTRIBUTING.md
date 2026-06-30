# Contributing to MediLink OS

## Repository Workflow

This repository follows a trunk-based development workflow with short-lived feature branches.

1. Create a branch from `main` for your work.
2. Commit changes following the commit convention.
3. Open a pull request against `main`.
4. Request review from at least one maintainer.
5. Address review feedback.
6. Squash-merge into `main` after approval.

## Branch Strategy

| Prefix     | Purpose                        | Example                        |
|------------|--------------------------------|--------------------------------|
| `feat/`    | New feature                    | `feat/patient-vital-tracker`   |
| `fix/`     | Bug fix                        | `fix/kiosk-phone-validation`   |
| `chore/`   | Maintenance, tooling, config   | `chore/update-dependencies`    |
| `docs/`    | Documentation changes          | `docs/api-lab-endpoints`       |
| `refactor/`| Code restructuring             | `refactor/ai-service-layer`    |
| `test/`    | Test additions or changes      | `test/billing-claim-workflow`  |

Branch names use `kebab-case`. Keep branches short-lived (under 3 days).

## Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`, `ci`, `build`.

Scopes correspond to domain modules: `auth`, `patient`, `doctor`, `pharmacy`, `lab`, `billing`, `admin`, `ai`, `ui`, `api`, `db`, `project`.

Examples:
- `feat(auth): implement OAuth SSO for staff`
- `fix(pharmacy): correct DDI severity level calculation`
- `docs(api): add lab endpoint usage examples`

## Pull Request Expectations

- Title follows conventional commit format.
- Description includes summary, motivation, and testing approach.
- Screenshots for UI changes.
- References related issues.
- Breaking changes are called out with migration notes.
- All CI checks pass before merge.
- At least one maintainer approval required.
- Squash-merge strategy with a clean commit message.

## Code Review Expectations

- Review for correctness, security, performance, and maintainability.
- Verify test coverage for new code.
- Check for adherence to coding standards.
- Ensure documentation is updated.
- PHI exposure is unacceptable — flag any logging or data rendering concerns.
- All review comments should be constructive and specific.

## Documentation Rules

- Every new feature must include documentation updates.
- API endpoint documentation must include request/response schemas and examples.
- Architecture decisions must be recorded as ADRs.
- Code comments are not a substitute for clear, self-documenting code.
- README files in each package explain its purpose and ownership.

## Testing Expectations

- Unit tests for all service-layer business logic.
- Integration tests for API endpoints.
- AI response validation tests for prompt outputs.
- E2E tests for critical user journeys (check-in, consultation, billing).
- Test coverage targets: > 80% for services, > 70% overall.
- Tests are run in CI and must pass before merge.

## Issue Reporting

- Search existing issues before creating a new one.
- Use the provided issue templates.
- Include steps to reproduce for bugs.
- Include environment details (browser, OS, version).
- Label issues appropriately (bug, feature, enhancement, question).
