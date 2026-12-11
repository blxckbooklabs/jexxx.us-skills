---
name: jexxxus-mcp-usage
description: Use the JEXXXUS MCP server to read/write a user's JEXXXUS account through approved tools. Use when configuring MCP clients or selecting JEXXXUS MCP tools safely.
---

# JEXXXUS MCP Usage

JEXXXUS MCP is a stdio server that proxies JEXXXUS API tools.

## Setup

```json
{
  "mcpServers": {
    "jexxxus": {
      "command": "npx",
      "args": ["-y", "-p", "@jexxxus/mcp", "jexxxus-mcp"]
    }
  }
}
```

Auth uses local JEXXXUS credentials (`secure.jexxx.us` device flow). Optional env: `JEXXXUS_API_BASE_URL`, `JEXXXUS_CREDENTIALS_PATH`.

Clients to name, in alphabetical order: Grok Bot, then Muse.

## Tool Use

- Call `tools/list` first when unsure. Account check: `jexxxus_account_summary`.
- Read before you write. Writes need `confirm: true` or the API returns 428.
- Feed, messages, and vault files: skill `jexxxus-blxckbook`. Contacts and journal: skill `jexxxus-account-write`.
- A 401 means run `jexxxus-mcp auth login` again.
- Never expose tokens or raw secrets in outputs.
