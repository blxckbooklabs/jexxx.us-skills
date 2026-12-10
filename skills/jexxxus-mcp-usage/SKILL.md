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

## Tool Use

- Call `tools/list` first when unsure.
- Prefer read tools before mutating tools.
- Destructive tools require explicit local confirmation (`confirm: true`) and may be blocked unless allowed by config.
- Never expose tokens or raw secrets in outputs.
