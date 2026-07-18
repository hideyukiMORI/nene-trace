# NeNe Trace

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![PHP 8.4](https://img.shields.io/badge/PHP-8.4-777BB4?logo=php)](https://www.php.net/)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-lightgrey)]()

**Self-hosted defect tracking for teams that have outgrown Excel bug sheets.**

NeNe Trace is a lightweight, audit-friendly defect management application for
Japanese SMB development teams, SI projects, QA reviews, and acceptance testing.
It replaces spreadsheet-based bug lists with structured tickets, screenshots,
Markdown, Mermaid diagrams, media lightbox previews, role-based sharing, and a
complete audit trail.

Built on [NENE2](https://github.com/hideyukiMORI/NENE2).

> **Traceability first, not a developer-only issue tracker.** NeNe Trace focuses
> on the lifecycle from report → triage → fix → verification → acceptance,
> including evidence and history. It is not trying to become Jira.

## Domain

| Product | Repository | What it owns |
| --- | --- | --- |
| **NeNe Trace** | `nene-trace` (this) | Defect records, screenshots, verification evidence, audit trail |
| **NeNe Records** | `nene-records` | Flexible typed content / CMS platform |
| **NeNe Vault** | `nene-vault` | Long-term received-document archive |
| **NeNe Deal** | `nene-deal` | Sales pipeline |
| **NeNe Invoice** | `nene-invoice` | Quotes, invoices, and payments |

## Goals

- Replace Excel / spreadsheet defect sheets with a structured, team-shared app.
- Keep screenshots and related media close to the defect record.
- Support Markdown and Mermaid for readable reproduction steps and technical notes.
- Preserve every meaningful change in an append-only audit log.
- Separate customer-visible notes from internal team notes.
- Export data for acceptance reviews and legacy spreadsheet workflows.

## Documentation

| Topic | Document |
| --- | --- |
| Agent entry | [`AGENTS.md`](./AGENTS.md) |
| Scope contract | [`docs/explanation/scope-contract.md`](./docs/explanation/scope-contract.md) |
| Canonical terms | [`docs/terms.md`](./docs/terms.md) |
| Product vision | [`docs/explanation/product-vision.md`](./docs/explanation/product-vision.md) |
| Domain model | [`docs/explanation/domain-model.md`](./docs/explanation/domain-model.md) |
| API contract | [`docs/openapi/openapi.yaml`](./docs/openapi/openapi.yaml) |
| NENE2 inheritance | [`docs/inheritance-from-nene2.md`](./docs/inheritance-from-nene2.md) |
| Workflow | [`docs/workflow.md`](./docs/workflow.md) |
| Current work | private `nene-origin/internal-docs/trace/todo/current.md` |
| Roadmap | [`docs/roadmap.md`](./docs/roadmap.md) |

## Local Ports

NeNe Trace owns the `91` lane.

| Service | Port | Env var |
| --- | --- | --- |
| API | `9100` | `NENE_TRACE_PORT` |
| phpMyAdmin | `9101` | `NENE_TRACE_PHPMYADMIN_PORT` |
| Frontend dev | `5191` | `NENE_TRACE_FRONTEND_PORT` |
| MySQL | `3411` | `NENE_TRACE_MYSQL_PORT` |

Avoid sibling lanes: `81**` Deal, `82**` NENE2, `83**` Clear, `84**` Profile,
`85**` Invoice, `86**` Vault, `87**` Field, `88**` Suite, `89**` Corpus/Contact,
`90**` Payout, and `180**` Records.

## Quick Start

Runtime scaffolding will land after the governance and contract phase.

```bash
composer install
composer check
```
