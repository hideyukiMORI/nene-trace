# AI Tools

NeNe Trace is designed to be AI-readable and MCP-ready, but AI tools must use
documented HTTP boundaries.

## Rules

- No direct database access for AI tools.
- MCP tools map to OpenAPI operations.
- Start with read-only tools.
- Write tools require authentication, authorization, audit events, and clear
  operator intent.
- Do not expose internal notes to reviewer-scoped tools.

## Candidate Tools

- `trace_list_projects`
- `trace_list_defects`
- `trace_get_defect`
- `trace_list_audit_events`

Last updated: 2026-06-30
