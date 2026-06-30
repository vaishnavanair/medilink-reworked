# Documentation Standards

## Purpose

Documentation is essential for a healthcare platform with strict compliance requirements, multiple domains, and a growing team. Documentation serves as:

- **Source of truth** for requirements and architecture decisions.
- **Onboarding material** for new team members.
- **Compliance evidence** for audits.
- **Reference** for API consumers and contributors.

## Documentation Types

| Type              | Location                  | Purpose                              |
|-------------------|---------------------------|--------------------------------------|
| Requirements      | `docs/requirements/`      | Immutable source requirements        |
| Architecture      | `docs/architecture/`      | System design, ADRs, decision records|
| Standards         | `docs/standards/`         | Coding conventions per technology    |
| Sprint Plans      | `docs/sprints/`           | Sprint goals, deliverables, risks    |
| API Reference     | `docs/api/`               | Endpoint documentation and examples  |
| Deployment Guides | `docs/deployment/`        | Setup, configuration, runbooks       |
| Security Docs     | `docs/security/`          | Policies, procedures, compliance     |
| Package READMEs   | Each package root         | Purpose, usage, ownership            |

## Format

- All documentation uses Markdown (CommonMark specification).
- Code blocks specify language for syntax highlighting.
- Diagrams use Mermaid for ERDs, flowcharts, and sequence diagrams.
- Tables for structured data.
- Headers use ATX-style (`#`).

## Structure

Every document should have:

1. **Title** — H1 header describing the document.
2. **Metadata** — Status, date, author for ADRs and decision docs.
3. **Body** — Clear, concise content organized with headers.
4. **Related links** — Cross-references to related documents.

## Style

- Write in plain English. Avoid jargon unless defined.
- Use active voice: "The service validates the request" not "The request is validated by the service".
- Be specific. Prefer "The login endpoint accepts email and password" over "The login endpoint handles credentials".
- Use examples where helpful.
- Short paragraphs and bullet lists for readability.
- One sentence per line in source for cleaner diffs.

## Quality Standards

- No lorem ipsum or placeholder text.
- No TODO comments in documentation.
- No incomplete sections — if a section is not ready, omit it entirely.
- All links are valid (relative links within the repository).
- Documents are reviewed alongside code changes.
- Outdated documentation is treated as a bug.

## Maintenance

- Documentation is updated in the same PR as the code change.
- PR review checklist includes: "Are docs updated?"
- Deprecation notices are clearly marked.
- Quarterly documentation review to identify stale content.
- Broken link detection in CI.

## Review Expectations

- Documentation is reviewed for accuracy, clarity, and completeness.
- Technical accuracy is verified by domain experts.
- Spelling and grammar are checked.
- Cross-references are verified.
- Examples are tested where applicable.
