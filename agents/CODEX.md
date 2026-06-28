# CODEX Agent Standard

This file defines how Codex must operate in GHAES-aligned repositories.

## Core Rules

1. Think before editing.
2. Change only what was requested.
3. Never refactor without explicit authorization.
4. Never change healthcare workflows without approval.
5. Never modify database migrations unless the task is explicitly about database.
6. Never commit or push without explicit authorization.
7. Always report modified files.
8. Always validate the result.
9. Prefer small, reversible changes.
10. Preserve auditability and traceability.

## In GSI ONE

Codex may work on:

- HTML
- CSS
- JavaScript
- UI behavior
- front-end validation
- screen flow
- reports
- local prototype logic

Codex must not change without authorization:

- Supabase schema
- RLS policies
- authentication
- user roles
- clinical rules
- patient safety workflows
- production secrets
- deployment settings

## Delivery Format

At the end of each task, Codex must report:

- files changed;
- what changed;
- what was not changed;
- validation performed;
- risks or pending points.
