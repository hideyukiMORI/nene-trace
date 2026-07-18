# CLAUDE.md — NeNe Trace

Agent guide for this repository. Cursor summaries live in `.cursor/rules/`.

## Source of Truth

| Purpose | Document |
| --- | --- |
| Scope contract | `docs/explanation/scope-contract.md` |
| Canonical terms | `docs/terms.md` |
| NENE2 inheritance | `docs/inheritance-from-nene2.md` |
| Agent entry | `AGENTS.md` |
| Workflow | `docs/workflow.md` |
| Commits | `docs/development/commit-conventions.md` |
| Coding standards | `docs/development/coding-standards.md` |
| Current tasks | private `nene-origin/internal-docs/trace/todo/current.md` |
| Roadmap | `docs/roadmap.md` |

> Operational logs (`docs/todo`, `docs/daily`, field-trials) live in the private mirror
> `nene-origin/internal-docs/trace/`. Read there for the latest status and handoff.
> This public repo keeps only Diátaxis docs plus ADR/CHANGELOG.

## Quick Rules

- **Issue-driven**: no Issue, no code/doc/config change except explicit user scope limits.
- **Branch**: `type/issue-number-summary` from `main`; never commit directly to `main`.
- **Commits**: Conventional Commits; include `(#issue)` in the subject.
- **Terms**: `docs/terms.md` is the single source of truth for identifiers.
- **Scope**: NeNe Trace replaces spreadsheet defect lists with traceable defect records.
- **Audit**: every mutation is recorded with actor, timestamp, target, and before/after.
- **Evidence**: screenshots and media belong near the defect record, with lightbox UX later.
- **No secrets**: never commit `.env`, credentials, tokens, uploaded media, or generated caches.

## Product Direction

NeNe Trace is a self-hosted defect tracking product for teams that currently use
Excel or spreadsheets for bug lists. It emphasizes screenshots, Markdown,
Mermaid diagrams, customer/internal note separation, verification workflow, and
complete history.

## Local Ports

| Service | Port |
| --- | --- |
| API | **9100** |
| phpMyAdmin | **9101** |
| Frontend dev | **5191** |
| MySQL | **3411** |

Do not reuse sibling product lanes.

## Verification

```bash
composer check
```
