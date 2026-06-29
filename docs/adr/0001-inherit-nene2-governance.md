# ADR 0001: Inherit NENE2 Governance

Date: 2026-06-30

## Status

Accepted

## Context

NeNe Trace is part of the NeNe product family and should be readable, typed,
issue-driven, and compatible with NENE2 runtime patterns.

## Decision

NeNe Trace inherits NENE2 governance:

- issue-driven workflow
- OpenAPI-first API contracts
- Handler → UseCase → RepositoryInterface → PdoRepository layering
- strict terminology registry
- self-review checklists
- no secrets in git

## Consequences

The repository starts with governance docs before runtime code.
Future deviations require ADRs.
