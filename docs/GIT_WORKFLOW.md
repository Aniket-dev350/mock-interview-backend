# Git and Pull Request Workflow

## Branching

- Default branch: `main`.
- Feature: `feature/<issue-number>-<short-description>`
- Bug fix: `bugfix/<issue-number>-<short-description>`
- Tests: `test/<issue-number>-<short-description>`
- Maintenance/docs: `chore/<issue-number>-<short-description>`

Use short, lowercase, hyphen-separated descriptions.

## Issue to merge

1. Select a Sprint issue and confirm scope, acceptance criteria, dependencies, and role owner.
2. Create a branch from the current `main`.
3. Implement only the issue's agreed scope.
4. Run relevant tests and quality checks.
5. Open a PR targeting `main`; include `Closes #<issue-number>`.
6. Request review from the appropriate engineering/QA collaborators.
7. Resolve comments and ensure required checks pass.
8. Product Owner gives final approval for product-scope or release-impacting changes.
9. Merge using the repository's agreed merge strategy.

No direct feature commits to `main`. Do not force-push shared branches. Do not merge with failing required checks or unresolved blocking review comments.

## Pull request checklist

- [ ] Linked issue and acceptance criteria addressed
- [ ] Scope is focused and backward compatibility considered
- [ ] Tests added/updated and results included
- [ ] API/schema/docs updated where applicable
- [ ] Security and personal-data impact reviewed
- [ ] Configuration/secrets handled safely
- [ ] Logging/metrics and failure behavior considered
- [ ] Deployment, migration, and rollback impact documented

## Cross-role handoffs

- Backend ↔ UI: agree request/response schemas, errors, auth requirements, and compatibility before frontend integration.
- Backend → QA: provide acceptance criteria, test data needs, API examples, and known edge cases.
- Backend → DevOps: document runtime/configuration, health checks, resource needs, secrets, and deployment/migration requirements.
- UX/UI → Backend: clarify user-facing behavior and validation rules before finalizing API semantics.

## Ownership

GitHub issues identify the responsible role in the issue body. Do not assign issues to fictional agent accounts. The Product Owner is the final approver for scope and prioritization.
