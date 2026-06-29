# Canonical Terms

This file is the single source of truth for NeNe Trace identifiers.
Typos, spelling variants, and unregistered identifiers block merge.

## Product Names

| Canonical | Never |
| --- | --- |
| **NeNe Trace** | NeNe trace, NeneTrace, nene trace |
| Repo `nene-trace` | nene_trace, nene-bug, nene-qa |
| PHP namespace `NeneTrace\` | `NeNeTrace\`, `NeneBug\` |

## Core Domain

| Term | Meaning |
| --- | --- |
| **defect** | A reported bug, issue, or acceptance finding tracked by the product |
| **defect record** | One structured defect entry |
| **project** | A tenant-scoped work area containing defect records |
| **evidence** | Screenshot, media, exported log, or file attached to a defect |
| **media asset** | Uploaded file stored in the media library |
| **lightbox** | UI preview for screenshots and media assets |
| **audit event** | Append-only record of a mutation |
| **verification** | Confirmation that a fix actually resolves the defect |
| **customer note** | Customer-visible comment |
| **internal note** | Team-only comment |

## Status Values

| Canonical | Meaning |
| --- | --- |
| `new` | Reported, not triaged |
| `triaged` | Classified and ready for work |
| `in_progress` | Fix or investigation is underway |
| `fixed` | Implementer marked fixed |
| `verified` | Reviewer confirmed the fix |
| `closed` | Lifecycle complete |
| `wont_fix` | Intentionally not fixed |
| `duplicate` | Same as another defect |

## Fields

| Field | Type | Notes |
| --- | --- | --- |
| `organization_id` | string | Tenant scope |
| `project_id` | string | Parent project |
| `defect_id` | string | Defect identifier |
| `title` | string | Short summary |
| `description_markdown` | string | Markdown body; Mermaid allowed in fenced blocks |
| `status` | enum | See status values |
| `priority` | enum | `low`, `medium`, `high`, `critical` |
| `severity` | enum | `minor`, `major`, `critical`, `blocker` |
| `assignee_id` | string nullable | User assigned to resolve |
| `reporter_id` | string | User who reported |
| `verified_by` | string nullable | User who verified |
| `fixed_at` | datetime nullable | When marked fixed |
| `verified_at` | datetime nullable | When verified |

## Forbidden Variants

| Banned | Use instead |
| --- | --- |
| `bug` as entity name | `defect` |
| `issue` as entity name | `defect` |
| `Controller` suffix | `Handler` |
| `Service` suffix | `UseCase` |
| `Repo` suffix | `RepositoryInterface` / `PdoXxxRepository` |
| camelCase JSON fields | snake_case fields |

Last updated: 2026-06-30
