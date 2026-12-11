---
name: jexxxus-api
description: Call the JEXXXUS API at api.jexxx.us for the signed-in member's account, including confirmed writes. Use for HTTP tool execution, the public tool schema, and API keys. API keys are not MCP bearer tokens.
---

# JEXXXUS API

Docs: https://docs.jexxx.us/console-api

Base URL: `https://api.jexxx.us`.

- Public catalog: `GET /api/v1/tools/schema`.
- Run a tool: `POST /api/v1/tools/execute` with the device session. Body `{ "name", "arguments" }`. Writes need `"confirm": true` or the API returns 428.
- Account check: tool `jexxxus_account_summary`.
- API keys (`jxk_…`) are for the member's own HTTP clients. Create and revoke them on https://console.jexxx.us. The secret is shown once. Keys are not the MCP credential.

BLXCKCHAT Full UI and Mini are not BYOK. Only the CLI terminal model is BYOK.

Do not ask for Supabase, Clerk, or xdmin secrets. Do not print tokens.
