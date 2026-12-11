---
name: jexxxus
description: Route a JEXXXUS agent task to the right skill. Use when the user mentions JEXXXUS, Console, BLXCKBOOK, the CLI, MCP, or api.jexxx.us and the specific skill is not already loaded.
---

# JEXXXUS

Docs: https://docs.jexxx.us/console

Pick one skill and follow it.

| Ask | Skill |
| --- | --- |
| Sign in, expired session, 401 | `jexxxus-auth-setup` |
| MCP client config or tool calls | `jexxxus-mcp-usage` |
| HTTP to api.jexxx.us | `jexxxus-api` |
| Contacts, journal, playlists, exports | `jexxxus-account-write` |
| Terminal `jexxxus` and BYOK models | `jexxxus-cli` |
| console.jexxx.us pages | `jexxxus-console` |
| BLXCKBOOK feed, messages, vault files | `jexxxus-blxckbook` |

If a named tool is missing, call `tools/list` (MCP) or `GET https://api.jexxx.us/api/v1/tools/schema`. A 401 means sign in again. If a secret appears in chat, stop and tell the user to rotate it. Never print tokens.
