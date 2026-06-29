# Requirements

## Functional Requirements

| ID | Requirement | Phase |
| --- | --- | --- |
| FR-01 | Operators can create organizations, users, and projects | Phase 1 |
| FR-02 | Users can create, update, assign, and close defect records | Phase 1 |
| FR-03 | Defect descriptions support Markdown | Phase 1 |
| FR-04 | Mermaid diagrams render from fenced code blocks | Phase 1 |
| FR-05 | Users can attach screenshots and media assets to defects | Phase 1 |
| FR-06 | Media assets can be previewed in a lightbox UI | Phase 2 |
| FR-07 | Customer-visible notes and internal notes are separated | Phase 1 |
| FR-08 | Every mutation writes an audit event | Phase 1 |
| FR-09 | Users can export defect lists for acceptance review | Phase 2 |
| FR-10 | OpenAPI documents public API contracts | Phase 1 |

## Non-functional Requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Multi-tenant data isolation via `organization_id` |
| NFR-02 | No secrets or credentials in uploaded evidence |
| NFR-03 | Evidence downloads must not expose storage paths |
| NFR-04 | Runtime follows NENE2 Handler → UseCase → Repository conventions |
| NFR-05 | Audit events are append-only |
| NFR-06 | Repository docs are English |

Last updated: 2026-06-30
