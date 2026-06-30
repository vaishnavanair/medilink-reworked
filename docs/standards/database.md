# Database Coding Standards

## Naming Conventions

| Construct          | Convention        | Example                    |
|--------------------|-------------------|----------------------------|
| Tables             | PascalCase        | `ClinicalNote`             |
| Columns            | camelCase         | `patientId`                |
| Primary keys       | `id`              | `id String @id @default(cuid())` |
| Foreign keys       | camelCase + entity name | `patientId`          |
| Indexes            | B-tree by default | Index frequently queried columns |
| Enums              | PascalCase        | `VisitStatus`, `BedType`   |
| Junction tables    | Concatenated names | `PatientDoctor`           |

## Schema Design

- All tables use `cuid()` primary keys for distributed uniqueness.
- Timestamps: `createdAt` and `updatedAt` on every table.
- Soft deletes: use `deletedAt DateTime?` nullable column for recoverable deletion.
- Enums for status fields with finite states.
- JSON columns for flexible structured data (vitals, medications, result data).
- Foreign keys are always indexed.

## Prisma Conventions

- Prisma schema is the single source of truth for the data model.
- All queries use Prisma's type-safe query builder.
- Transactions for multi-step operations (consultation completion, billing).
- Eager loading with `include` for related data — avoid N+1 queries.
- Raw queries only when Prisma cannot express the query (full-text search, partition management).

## Migration Conventions

- Migration naming: `YYYYMMDD_HHMMSS_description` (e.g., `20260630_120000_add_vital_log_index`).
- One migration per logical change — squash related changes into a single migration.
- Migrations are reviewed in PRs like code.
- Never edit a migration after it has been applied in a shared environment.
- Test migrations against a copy of production schema before deployment.

## Query Performance

- Index all foreign keys.
- Index columns used in `WHERE`, `ORDER BY`, and `JOIN` clauses.
- Composite indexes for multi-column query patterns.
- Avoid `SELECT *` in production queries.
- Use `EXPLAIN ANALYZE` on slow queries.
- Partition large tables (AuditLog by month, VitalLog by month).

## Data Integrity

- Foreign key constraints enabled at the database level.
- Unique constraints for business keys (email, phone, employeeCode).
- NOT NULL for required fields.
- Default values for status fields.
- CHECK constraints for value ranges where appropriate.

## Testing Expectations

- Test database as separate instance or Neon branch.
- Seed scripts for development, staging, and production.
- Migration rollback tested before deployment.
- RLS policies verified in integration tests.

## Review Expectations

- Schema changes do not break existing queries.
- Indexes are added for new query patterns.
- Migration is reversible (has a down migration or rollback plan).
- No hardcoded IDs in seed data.
- Data retention and privacy requirements are satisfied.
