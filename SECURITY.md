# Security Policy

## Responsible Disclosure

MediLink OS handles protected health information (PHI) and is subject to HIPAA regulations. We take security seriously. If you discover a security vulnerability, please follow the responsible disclosure process below.

**Do not** open public GitHub issues for security vulnerabilities.

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 0.x     | Security patches   |

During the 0.x development phase, all reported vulnerabilities will be addressed as rapidly as possible. Once a 1.0 release is published, only the latest stable version will receive security patches.

## Security Reporting Process

1. **Report via email** to the security team at [security@medilink-os.example.com] — do not use the public issue tracker.
2. **Include details**: affected version, vulnerability type, steps to reproduce, and any proof of concept.
3. **Expect acknowledgment** within 48 hours.
4. **Coordinate disclosure** — we will work with you to understand the impact, develop a fix, and plan a coordinated release.
5. **Credit** — we will acknowledge your contribution in the release notes and CHANGELOG (unless you prefer to remain anonymous).

We commit to:
- Responding to reports within 48 hours.
- Providing status updates every 7 days.
- Releasing a fix within 30 days for critical vulnerabilities.
- Coordinating public disclosure after a fix is available.

## Dependency Policy

- All dependencies are pinned to specific versions in lock files.
- Automated vulnerability scanning runs in CI.
- Critical dependency updates are treated as security incidents.
- Outdated or unmaintained dependencies are replaced promptly.
- Dependency licenses must be compatible with the MIT license.

## Secret Management Guidelines

- No secrets, API keys, passwords, or tokens are committed to the repository.
- All secrets are stored in environment variables or a secret manager (GitHub Secrets, Vercel Environment Variables).
- Secrets are rotated regularly and immediately upon any suspected compromise.
- `.env` files are gitignored and never committed.
- Production secrets use a dedicated secret management service.

## Healthcare Privacy Expectations

- All PHI must be encrypted at rest and in transit.
- PHI must never appear in logs, error reports, or diagnostic output.
- Sentry and monitoring tools must be configured to scrub PHI before transmission.
- Access to PHI is role-restricted and audit-logged.
- Data retention policies are enforced automatically.
- Patient consent is verified before any PHI access.
- All PHI access is logged immutably for HIPAA compliance.
