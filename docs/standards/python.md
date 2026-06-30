# Python Coding Standards

## Naming Conventions

| Construct       | Convention        | Example                 |
|-----------------|-------------------|-------------------------|
| Files           | snake_case        | `auth_service.py`       |
| Classes         | PascalCase        | `PatientService`        |
| Functions       | snake_case        | `get_patient_by_id()`   |
| Variables       | snake_case        | `visit_queue`           |
| Constants       | UPPER_SNAKE_CASE  | `MAX_RETRY_COUNT`       |
| Private members | _prefix           | `_cache`                |
| Type variables  | PascalCase        | `T`, `ResponseType`     |

## Folder Conventions

```
src/
├── api/             FastAPI route handlers
├── core/            Application configuration, middleware, dependencies
├── domains/         Domain modules (auth, patient, clinical, pharmacy, etc.)
│   ├── auth/
│   │   ├── service.py
│   │   ├── schemas.py
│   │   └── models.py
├── infra/           Database, cache, external service clients
├── ai/              AI service, prompts, model routing
├── lib/             Shared utilities
└── tests/           Test suite
```

## Formatting

- Line length: 100 characters.
- Indentation: 4 spaces.
- Use ruff for linting and formatting.
- Single quotes for strings unless the string contains a single quote.
- Blank lines: two around top-level definitions, one around method definitions.
- Imports: standard library, third-party, local. Alphabetical within each group.

## Type Hints

- All function signatures must include type hints.
- Use `Optional[X]` instead of `X | None` for compatibility with older Python versions (3.12+ allows `X | None`).
- Use `TypedDict` for structured dictionary types.
- Use `dataclasses` or `Pydantic` models for data containers.
- Avoid `Any` — use `object` or generic type constraints.

## Documentation

- Docstrings for all public modules, classes, and functions.
- Use Google-style docstrings.
- Module-level docstrings explain purpose and usage.
- Class docstrings explain responsibilities, not just descriptions.
- Include `Args` and `Returns` sections for functions.

## Testing Expectations

- pytest for all tests.
- Test files mirror source structure: `src/domains/auth/service.py` → `tests/domains/auth/service_test.py`.
- Factory fixtures for test data.
- Mock external services (HTTP calls, database, AI).
- Minimum 80% coverage for service layer.

## Review Expectations

- Type correctness verified with mypy.
- FastAPI dependency injection used correctly.
- Pydantic validation for all request/response schemas.
- Database queries use parameterized queries (never raw string interpolation).
- Error handling covers all exception paths.
- No secrets or credentials in code.
