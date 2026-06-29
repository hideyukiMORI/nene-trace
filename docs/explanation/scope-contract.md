# Scope Contract

This document defines what NeNe Trace is and is not. PR review must respect it.

Terminology is binding: use [`../terms.md`](../terms.md).

## GOAL

Provide a lightweight, self-hosted defect tracking application for teams that
currently manage bugs and acceptance findings in Excel or spreadsheets.

NeNe Trace answers: what happened, where is the evidence, who changed what, and
whether the fix was verified?

## DO — NeNe Trace Owns

| # | Trace owns | Notes |
| --- | --- | --- |
| D1 | Defect records | Structured replacement for spreadsheet rows |
| D2 | Project-scoped defect lists | Tenant and project boundaries |
| D3 | Lifecycle workflow | `new` → `triaged` → `in_progress` → `fixed` → `verified` → `closed` |
| D4 | Screenshot and media evidence | Media library, previews, future lightbox UI |
| D5 | Markdown descriptions | Reproduction steps, expected/actual behavior |
| D6 | Mermaid diagrams | Sequence/state/process diagrams in markdown |
| D7 | Customer/internal note separation | Prevents leaking internal implementation notes |
| D8 | Audit events | Append-only mutation history with before/after |
| D9 | CSV / Excel export | Handoff to existing acceptance workflows |
| D10 | Multi-tenant organizations and roles | `organization_id`, admin/member/reviewer |
| D11 | OpenAPI-first API | Future MCP tools map to documented HTTP operations |

## DON'T — NeNe Trace Must Not Own

| # | Must NOT | Why | Belongs to |
| --- | --- | --- | --- |
| X1 | Become a generic Jira clone | Scope would become too broad | Dedicated PM tools |
| X2 | Manage billing, quotes, invoices, or payments | Wrong domain | NeNe Invoice |
| X3 | Manage sales opportunities | Wrong domain | NeNe Deal |
| X4 | Archive statutory documents long-term | Compliance-heavy archive domain | NeNe Vault |
| X5 | Store raw production secrets in defect evidence | Security risk | Operator process |
| X6 | Share databases with sibling products | Tenant and ownership boundary | HTTP integrations only |
| X7 | Rename shipped status values casually | Breaks exports and integrations | ADR required |

## Initial Personas

- Development company replacing an Excel bug sheet shared with customers.
- Internal IT team tracking acceptance findings from business users.
- QA / reviewer team collecting screenshots, reproduction steps, and verification evidence.

Last updated: 2026-06-30
