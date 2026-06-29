# Coding Standards

NeNe Trace follows NENE2 conventions.

## Backend

- PHP `>=8.4`.
- Every PHP file starts with `declare(strict_types=1);`.
- Domain-grouped folders, not layer-first folders.
- Handler → UseCase → RepositoryInterface → PdoRepository.
- No SQL outside `Pdo*Repository`.
- No business logic in handlers.
- Use typed DTOs at boundaries.
- Public JSON uses snake_case.
- Tenant tables include `organization_id`.
- Every mutation writes an audit event when the runtime is implemented.

## Frontend

- Follow feature-sliced placement when the frontend is added.
- API calls go through a shared typed client.
- No hardcoded user-facing strings once i18n catalogs exist.
- No raw secrets or admin tokens in embed/public surfaces.

## Documentation

- Repository documentation is English.
- Use `docs/terms.md` for identifiers.
- Scope changes require ADR updates.

Last updated: 2026-06-30
