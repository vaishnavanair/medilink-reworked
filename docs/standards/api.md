# API Design Standards

## REST Conventions

- All endpoints are prefixed with `/api/v1/` for versioning.
- Resource names are plural: `/api/v1/visits`, `/api/v1/patients`.
- Standard CRUD mapping:

| Method   | Resource                | Action                |
|----------|-------------------------|-----------------------|
| `GET`    | `/resource`             | List resources        |
| `POST`   | `/resource`             | Create resource       |
| `GET`    | `/resource/:id`         | Get resource          |
| `PATCH`  | `/resource/:id`         | Update resource       |
| `DELETE` | `/resource/:id`         | Delete resource       |
| `POST`   | `/resource/:id/action`  | Custom action         |

- Query parameters for filtering, sorting, and pagination:
  - `?status=WAITING&doctorId=123`
  - `?page=1&limit=20&sort=createdAt&order=desc`

## Request Validation

- All request bodies are validated using Pydantic (Python) or Zod (TypeScript).
- Validation errors return 422 with field-level details.
- Query and path parameters are validated at the route level.

## Response Format

Success responses return the resource directly. List responses wrap in a paginated envelope:

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

Error responses follow a consistent structure:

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

Error codes: `VALIDATION_ERROR`, `AUTH_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `AI_SERVICE_ERROR`, `INTERNAL_ERROR`.

## Authentication & Authorization

- Public endpoints: health check, kiosk check-in, login, signup.
- Protected endpoints require JWT in `Authorization: Bearer <token>` header.
- Role-based access controlled via permission middleware.
- Patient-level data access controlled via consent guard.
- All auth failures return 401 (unauthenticated) or 403 (unauthorized).

## Pagination

- Cursor-based pagination for real-time and streaming data (queue, messages).
- Offset-based pagination for static or historical data (audit logs, billing history).
- Default page size: 20. Max page size: 100.

## Rate Limiting

- Rate limit headers on all responses: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- Per-endpoint limits configured in application config.
- Per-user limits for authenticated endpoints.
- Per-IP limits for public endpoints.

## Documentation

- All endpoints are documented with request/response schemas and examples.
- API documentation is auto-generated from code annotations.
- Breaking changes require a new API version (`/api/v2/`).
- Deprecated endpoints include `Sunset` header with deprecation date.

## Review Expectations

- All inputs are validated before reaching business logic.
- Error handling covers all known failure modes.
- Rate limiting is applied.
- Audit logging is in place for clinical actions.
- Response times meet performance budgets.
