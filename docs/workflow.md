# Workflow

NeNe Trace uses issue-driven development and inherits the NENE2 collaboration model.

## Standard Flow

1. Create or reuse a GitHub Issue.
2. Read the operational log in private `nene-origin/internal-docs/trace/todo/current.md`, `docs/roadmap.md`, and the relevant scope docs.
3. Branch from `main`: `type/issue-number-summary`.
4. Implement the smallest useful change.
5. Update docs when boundaries or contracts change.
6. Run the relevant self-review checklist.
7. Commit with Conventional Commits and include `(#issue)` in the subject.
8. Push, open a PR with `Closes #number`, merge after checks, and sync `main`.

Do **not** commit directly to `main`.

## Phase 0 Order

1. Governance bootstrap.
2. OpenAPI contract for projects, defects, media, notes, and audit events.
3. PHP runtime scaffold.
4. First vertical slice: create and list defects.
5. Admin UI scaffold.

Last updated: 2026-06-30
