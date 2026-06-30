# Release Process

## Versioning Strategy

MediLink OS follows [Semantic Versioning 2.0.0](https://semver.org/):

- **MAJOR** (1.x.x): Breaking changes — incompatible API changes, major feature removals, database migrations that require downtime.
- **MINOR** (x.1.x): New features in a backward-compatible manner. New API endpoints, new UI capabilities, new AI features.
- **PATCH** (x.x.1): Bug fixes, performance improvements, security patches, documentation updates.

During initial development (0.x), the minor version indicates feature additions and the patch version indicates fixes. Breaking changes are allowed within 0.x but should be documented.

### Version in Code

- The current version is tracked in CHANGELOG.md and PROJECT_STATUS.md.
- Future package.json and pyproject.toml files will reflect the version.
- Git tags follow the `v<major>.<minor>.<patch>` pattern (e.g., `v0.1.0`).

## Release Candidates

Before a production release:

1. Create a `release/v<version>` branch from `main`.
2. Run full test suite and regression tests.
3. Deploy to a staging environment for validation.
4. Fix any release-blocking issues directly on the release branch.
5. Tag the release candidate: `v<version>-rc.1`.
6. Iterate with additional release candidates if needed (`-rc.2`, etc.).
7. When validated, merge the release branch into `main` with a merge commit.

## Git Tags

- All releases are tagged with an annotated tag: `git tag -a v<version> -m <message>`.
- Release candidates are tagged as pre-release: `v1.0.0-rc.1`.
- Tags are pushed to the remote repository: `git push origin v<version>`.
- Tags are immutable — once pushed, a tag is never deleted or moved.

## Release Notes

Release notes are published in two places:

1. **CHANGELOG.md** — Maintained in the repository following Keep a Changelog format.
2. **GitHub Releases** — Generated from the git tag, with content copied from CHANGELOG.md.

Each release note includes:
- Summary of changes since the last release.
- New features and enhancements.
- Bug fixes.
- Breaking changes with migration instructions.
- Dependency updates.
- Credits to contributors.

## Hotfix Process

For critical production issues:

1. Branch from the release tag: `git checkout -b hotfix/<description> v<current-version>`.
2. Apply the fix, following normal review process.
3. Merge into `main` and the active release branch.
4. Tag the new patch version: `v<major>.<minor>.<patch+1>`.
5. Deploy immediately.
6. Update CHANGELOG.md with the hotfix details.

### Hotfix Criteria

A hotfix is warranted when the issue:
- Causes data loss or corruption.
- Exposes PHI or creates a security vulnerability.
- Blocks all users from completing a core workflow (check-in, consultation, billing).
- Has no reasonable workaround.

## Rollback Strategy

If a release causes issues in production:

1. **Immediate:** Revert the deployment to the previous version using the CI/CD rollback mechanism.
2. **Short-term:** Identify the root cause and apply a fix.
3. **Long-term:** Add regression tests to prevent recurrence.

### Rollback Checklist

- [ ] Previous Docker images or build artifacts are available.
- [ ] Database migrations are backward-compatible (or have a rollback migration).
- [ ] Rollback does not lose data (soft rollback — keep new data, restore old code).
- [ ] Affected users are notified.
- [ ] Root cause is documented in an incident report.
