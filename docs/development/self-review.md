# Self Review

Before opening a PR, choose the relevant checklist.

## General

- [ ] The change has a GitHub Issue.
- [ ] The change stays within `docs/explanation/scope-contract.md`.
- [ ] New identifiers are registered in `docs/terms.md`.
- [ ] No secrets, local `.env`, uploaded media, or generated caches are committed.
- [ ] Documentation is updated for public behavior or contract changes.

## Backend

- [ ] Handlers are thin.
- [ ] Use cases contain business rules.
- [ ] SQL appears only in Pdo repositories.
- [ ] Tenant-scoped queries filter by `organization_id`.
- [ ] Mutations write audit events.

## API

- [ ] OpenAPI changed with runtime behavior.
- [ ] Errors use Problem Details.
- [ ] JSON fields are snake_case.

Last updated: 2026-06-30
