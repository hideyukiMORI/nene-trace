# NENE2 Compliance

NeNe Trace inherits NENE2 application conventions.

## Required

- Use NENE2 framework objects where available.
- Keep HTTP handlers thin.
- Pass typed input DTOs into use cases.
- Keep domain logic independent of PSR-7, PDO, sessions, and templates.
- Use repository interfaces for persistence boundaries.
- Keep SQL in `Pdo*Repository` classes.
- Use Problem Details for API errors.
- Keep tenant isolation explicit with `organization_id`.

## Forbidden

- Layer-first folders such as `src/Handlers/` or `src/Repositories/`.
- `Controller`, `Service`, `Manager`, or `Repo` suffixes for core app objects.
- Raw `$_ENV`, `$_SERVER`, or `getenv()` outside configuration loading.
- Sharing databases with sibling products.
- Returning storage paths in API responses.

Last updated: 2026-06-30
