# ADR 0003: Dual-tier Deployment

Date: 2026-06-30

## Status

Accepted

## Context

NeNe products are designed for both simple self-hosting and Docker/VPS
deployment.

## Decision

NeNe Trace will target:

- Tier A: shared hosting friendly deployment where practical
- Tier B: Docker/VPS deployment for teams that want a full local stack

The same application codebase should serve both tiers.

## Consequences

Runtime choices should avoid unnecessary always-on infrastructure in the core
MVP. Optional services can be added later behind documented adapters.
