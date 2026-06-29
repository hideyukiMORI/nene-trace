# ADR 0004: Multi-tenancy and Roles

Date: 2026-06-30

## Status

Accepted

## Context

Defect records often include customer evidence, screenshots, environment details,
and internal notes. Teams need organization-level isolation and role-based access.

## Decision

NeNe Trace will use `organization_id` as the tenant boundary.

Initial roles:

- `admin` — organization and project administration
- `member` — create and update defect records
- `reviewer` — customer or QA reviewer with restricted access

## Consequences

Every tenant table must include `organization_id`.
Repository queries must filter by tenant.
Reviewer visibility must respect customer/internal note separation.
