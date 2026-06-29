# ADR 0002: Separate From Sibling Products

Date: 2026-06-30

## Status

Accepted

## Context

NeNe Trace overlaps operationally with several sibling products, but its domain
is defect traceability, not billing, sales, document archive, or CMS.

## Decision

NeNe Trace owns defect records, evidence, verification, and audit history.

It must not share databases with sibling products. Integrations use documented
HTTP APIs only.

## Consequences

NeNe Trace can link to sibling resources later, but sibling product data remains
owned by those products.
