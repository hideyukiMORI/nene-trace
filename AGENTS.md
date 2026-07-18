# Agent / AI Guide

Entry point for AI agents working on **NeNe Trace** (public repo `nene-trace`).

## Domain

| Product | Repository | Domain |
| --- | --- | --- |
| **NeNe Trace** | `nene-trace` (this) | Defect tracking, evidence, verification, audit trail |
| **NeNe Records** | `nene-records` | Flexible typed CMS / data platform |
| **NeNe Vault** | `nene-vault` | Received-document archive |
| **NeNe Deal** | `nene-deal` | Sales pipeline |
| **NeNe Invoice** | `nene-invoice` | Quote, invoice, payment management |

## Read First

- **Canonical terms:** `docs/terms.md` — check before writing any identifier
- **Scope contract:** `docs/explanation/scope-contract.md`
- **Product vision:** `docs/explanation/product-vision.md`
- **Domain model:** `docs/explanation/domain-model.md`
- **NENE2 inheritance:** `docs/inheritance-from-nene2.md`
- **Coding standards:** `docs/development/coding-standards.md`
- **Workflow:** `docs/workflow.md`
- **Current work:** private `nene-origin/internal-docs/trace/todo/current.md` (moved out of this public repo; read there for latest status/handoff)
- **Roadmap:** `docs/roadmap.md`

## Operating Rules

- **Issue-driven** — create or reuse a GitHub Issue before substantive edits.
- **No direct commits to `main`** — branch `type/issue-number-summary`.
- **Follow NENE2 conventions** — Handler → UseCase → RepositoryInterface → PdoRepository.
- **Do not** implement a generic project management suite or Jira clone.
- **Do not** store legal archive documents here — NeNe Vault owns long-term document archive.
- **Do not** add billing, quotes, payments, reconciliation, or sales pipeline features.
- **Every identifier** must match `docs/terms.md`; new identifiers update it in the same PR.
- **Multi-tenant by default** — tenant tables include `organization_id`.
- **Audit every mutation** — defect lifecycle changes, comments, attachments, and visibility changes are traceable.
- **Repository docs are English**; Issues, PRs, and commit descriptions may use Japanese when useful.
- **No secrets** in git.

## Framework

[NENE2](https://github.com/hideyukiMORI/NENE2) via Composer.
Use Packagist stable versions unless an ADR explicitly approves a temporary exception.
