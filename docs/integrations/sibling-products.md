# Sibling Products

NeNe Trace is a standalone product. Sibling integrations use HTTP APIs only.

## Boundaries

| Product | Relationship |
| --- | --- |
| NeNe Records | Optional future links to structured content; no shared DB |
| NeNe Vault | Long-term document archive; Trace may link to Vault records later |
| NeNe Deal | Sales pipeline; no defect data ownership |
| NeNe Invoice | Billing; no quotes, invoices, payments, or tax logic in Trace |
| NeNe Suite | Future installable catalog entry |

## Rules

- Do not share databases.
- Do not import sibling source code.
- Do not duplicate sibling domain logic.
- Prefer stable HTTP contracts and OpenAPI references.

Last updated: 2026-06-30
