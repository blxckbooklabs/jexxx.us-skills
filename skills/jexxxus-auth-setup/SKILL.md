---
name: jexxxus-auth-setup
description: Set up secure JEXXXUS authentication for CLI, MCP, or agent workflows using secure.jexxx.us device auth. Use when a user needs to sign in, refresh credentials, or troubleshoot JEXXXUS auth without handling secrets directly.
---

# JEXXXUS Auth Setup

Use JEXXXUS device auth. Never ask the user to paste Supabase, Clerk, or backend private keys.

## Flow

1. Confirm the target surface: CLI (`jexxxus`), MCP (`jexxxus-mcp`), or Console (`console.jexxx.us`).
2. For CLI/MCP local auth, run:
   - `jexxxus auth login` (CLI) or `npx -y -p @jexxxus/mcp jexxxus-mcp auth login`
3. The user approves the device code at `https://secure.jexxx.us/auth/cli`.
4. Verify with `jexxxus auth status` / `jexxxus-mcp auth status`.
5. If expired, re-run login; do not invent tokens.

## Rules

- Credentials live locally at `~/.jexxxus/credentials.json` (mode 0600) unless overridden.
- Never print access/refresh tokens.
- For web Console access, use Clerk sign-in on `https://console.jexxx.us`.
