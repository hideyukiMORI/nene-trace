# Naming Conventions

Canonical identifiers live in [`../terms.md`](../terms.md).

## PHP

| Role | Pattern | Example |
| --- | --- | --- |
| Handler | `{Verb}{Noun}Handler` | `CreateDefectHandler` |
| UseCase | `{Verb}{Noun}UseCase` | `CreateDefectUseCase` |
| Input DTO | `{Verb}{Noun}Input` | `CreateDefectInput` |
| Output DTO | `{Verb}{Noun}Output` | `CreateDefectOutput` |
| Repository interface | `{Entity}RepositoryInterface` | `DefectRepositoryInterface` |
| PDO repository | `Pdo{Entity}Repository` | `PdoDefectRepository` |

Do not use `Controller`, `Service`, `Manager`, or `Repo` suffixes for new app code.

## API / DB

- JSON fields: snake_case.
- DB tables: plural snake_case.
- Status values: registered in `docs/terms.md`.
- Problem Details slugs: kebab-case.

Last updated: 2026-06-30
