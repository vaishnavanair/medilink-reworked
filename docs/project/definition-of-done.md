# Definition of Done

A task, feature, or user story is considered done only when all of the following criteria are met.

---

## Build Requirements

- Code compiles without errors in both development and production modes.
- All linting and formatting rules pass (ESLint, Prettier, ruff).
- Type checking passes with zero errors (TypeScript strict mode, mypy).
- No new warnings or deprecation notices are introduced.
- Bundle size impact is evaluated and documented for frontend changes.

## Documentation Requirements

- Public API surfaces include appropriate documentation (JSDoc, docstrings).
- Architecture decisions are recorded as ADRs where applicable.
- Changes to API endpoints are reflected in API documentation.
- README files are updated if package purpose or usage changes.
- Changelog is updated with a description of the change.
- Package-level READMEs remain accurate.

## Testing Requirements

- Unit tests cover all new business logic (> 80% coverage for services).
- Integration tests cover new API endpoints.
- AI response validation tests exist for prompt changes.
- E2E tests are added for critical user journeys when applicable.
- All existing tests continue to pass.
- Edge cases and error states are tested.
- Test database migrations apply cleanly.

## Review Requirements

- Code is reviewed by at least one maintainer.
- All review comments are addressed or explicitly deferred.
- Code adheres to the coding standards in `docs/standards/`.
- No business logic resides in controller or route handler layers.
- Error handling covers all known failure paths.
- No secrets, credentials, or PHI are exposed in logs or responses.

## Security Requirements

- Input validation is applied at the API boundary.
- Authentication and authorization checks are in place for protected operations.
- Patient-level data access is controlled by consent verification.
- All clinical actions are logged in the immutable audit trail.
- No new dependencies with known vulnerabilities are introduced.
- OWASP Top 10 mitigations are verified for the change.

## Acceptance Criteria

- All acceptance criteria defined in the task or user story are met.
- The feature behaves correctly in the UI or API as specified.
- Edge cases defined in requirements are handled.
- Performance meets the targets defined in non-functional requirements.
- The change works in the supported browsers (Chrome, Firefox, Safari).

## Merge Requirements

- PR has been approved by at least one maintainer.
- All CI checks pass (lint, typecheck, test, security scan).
- Branch is up to date with the target branch (main).
- Commits are squashed into a single conventional commit.
- PR title and description accurately describe the change.
- Breaking changes are explicitly flagged with migration notes.
