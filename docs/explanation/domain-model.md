# Domain Model

## Organization

Tenant boundary. Every project, defect record, media asset, note, and audit event
belongs to one `organization_id`.

## Project

Work area for a product, client delivery, release, or acceptance test.

Key fields:

- `project_id`
- `organization_id`
- `name`
- `description`
- `status`

## Defect

One reported bug or acceptance finding.

Key fields:

- `defect_id`
- `organization_id`
- `project_id`
- `title`
- `description_markdown`
- `status`
- `priority`
- `severity`
- `reporter_id`
- `assignee_id`
- `fixed_at`
- `verified_by`
- `verified_at`

## Media Asset

Uploaded screenshot or supporting file used as evidence.

Media assets are metadata records; storage paths must not appear in API responses.

## Defect Note

Comment attached to a defect.

Visibility:

- `customer` — customer-visible
- `internal` — team-only

## Audit Event

Append-only record of a mutation.

Required fields:

- `audit_event_id`
- `organization_id`
- `actor_id`
- `target_type`
- `target_id`
- `action`
- `before_json`
- `after_json`
- `created_at`

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> new
    new --> triaged
    triaged --> in_progress
    in_progress --> fixed
    fixed --> verified
    verified --> closed
    triaged --> wont_fix
    new --> duplicate
```

Last updated: 2026-06-30
