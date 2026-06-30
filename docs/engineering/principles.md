# Engineering Principles

These principles guide every engineering decision in MediLink OS. They are derived from the architecture decisions, coding standards, and operational requirements documented across the repository.

---

## Documentation First

Documentation precedes implementation. Requirements are immutable. Architecture decisions are recorded as ADRs before code is written. Coding standards are defined upfront and enforced in review. This ensures knowledge is preserved, audits are supported, and onboarding is efficient.

## API First

Service interfaces are designed before implementation. RESTful API contracts are defined with request/response schemas and validation rules. Frontend and backend agree on the API contract before building either side. This enables parallel development and clear separation of concerns.

## Layered Architecture

The system is organized into three layers — Presentation, Service, and Data Access. Each layer has a well-defined responsibility. Dependencies flow inward: Presentation depends on Service, Service depends on Data Access. No layer depends on the layer above it.

## Single Responsibility

Each module, class, and function has exactly one responsibility. A service handles one domain. A function performs one operation. This makes code testable, maintainable, and understandable.

## Dependency Injection

Dependencies are injected, not instantiated. Services receive their dependencies (database clients, external service clients, caching layers) through constructors or function parameters. This enables testing with mocks and reduces coupling.

## Composition over Inheritance

Behavior is composed from smaller, focused units rather than inherited from base classes. Shared functionality is extracted into composable utilities, middleware, or mixins. Inheritance is used only for genuine is-a relationships.

## Explicit Error Handling

Errors are handled explicitly and consistently. Every operation that can fail has error handling. Service errors are mapped to appropriate HTTP status codes in the API layer. Unhandled exceptions are caught by a global error handler, logged, and returned as standardized error responses. No error is silently swallowed.

## Small Pull Requests

Pull requests are small, focused, and reviewable in under 30 minutes. A PR addresses one concern — one feature, one bug fix, one refactoring. Large changes are broken into sequential PRs. This improves review quality and reduces merge conflicts.

## Testing Before Merge

No code is merged without testing. Unit tests verify business logic. Integration tests verify API behavior. Automated tests run in CI and must pass before merge. Test coverage is measured and maintained above defined thresholds.

## No Business Logic in Controllers

Route handlers (controllers) contain only HTTP concerns: request parsing, input validation, response formatting, status code selection. Business logic lives in the service layer. Controllers delegate to services and return the result.

## Fail Fast

Invalid inputs are rejected as early as possible. Validation occurs at the API boundary before any business logic executes. Configuration errors are detected at startup, not at runtime. Missing dependencies are identified immediately.

## Observability by Default

Every component emits structured logs, metrics, and traces. All service calls are measured for latency and error rate. Health check endpoints expose system status. Monitoring and alerting are configured before a service goes to production.

## Security is Everyone's Responsibility

Every engineer considers security implications of their changes. Input validation, authentication, authorization, and audit logging are not afterthoughts — they are designed in from the start. PHI protection is non-negotiable.

## Consistency Over Cleverness

Code should be immediately understandable by any team member. Prefer established patterns and conventions over novel solutions. Readability and maintainability are valued over brevity or performance tricks unless profiling proves otherwise.
