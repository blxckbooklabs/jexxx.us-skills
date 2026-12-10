---
name: jexxxus-api-readonly
description: Read JEXXXUS public/authenticated API surfaces safely. Use when an agent needs account/context data from api.jexxx.us without performing destructive actions.
---

# JEXXXUS API Readonly

Base URL: `https://api.jexxx.us` (override only when explicitly requested).

## Rules

- Default to GET/read operations.
- Use user-approved auth (Clerk/JEXXXUS session via secure device flow) when required.
- Do not request Supabase/Clerk/admin private keys.
- Do not execute destructive tool endpoints unless the user explicitly asks and confirms.
- Redact tokens, cookies, and credential file contents.

## Useful checks

- Schema: `GET /api/v1/tools/schema`
- Account summary tool (via MCP/API tool execution): `jexxxus_account_summary`
