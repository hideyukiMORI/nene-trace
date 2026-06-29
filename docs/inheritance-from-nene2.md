# Inheritance From NENE2

NeNe Trace is a NENE2 consumer application.

## Inherited Conventions

- PHP 8.4 baseline.
- OpenAPI-first JSON API.
- RFC 9457 Problem Details for API errors.
- Handler → UseCase → RepositoryInterface → PdoRepository layering.
- Constructor injection.
- Domain-grouped source tree.
- Multi-tenant data isolation with `organization_id`.
- No SQL outside Pdo repositories.
- No secrets in logs, audit snapshots, or responses.

## Runtime Dependency

Use the Packagist package:

```json
{
  "require": {
    "hideyukimori/nene2": "^1.5"
  }
}
```

Do not use a local path dependency unless an ADR approves a temporary exception.

## Product-Specific Extensions

NeNe Trace adds:

- defect lifecycle workflow
- evidence/media attachment model
- Markdown and Mermaid rendering surface
- append-only audit events for defect changes

Last updated: 2026-06-30
