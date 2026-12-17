---
name: jexxxus-account-write
description: Create and update the signed-in member's BLXCKBOOK contacts, journal, events, playlists, and vault export through MCP or the API. Use when the user asks an agent to change their own account data.
---

# JEXXXUS account writes

Docs: https://docs.jexxx.us/console-mcp

Sign in first (`jexxxus-auth-setup`). Read with `account_query` or `jexxxus_account_summary` before a write. Every write sends `confirm: true`.

Tools, all scoped to the signed-in user:

- Contacts: `add_contact`, `update_contact`, `delete_contact`, `update_contact_context`, `upload_contact_markdown`
- Call summaries: `generate_call_summary` (generates & saves AI summaries for pending BLXCKBOOK / NXT call transcripts; optional `contactName`, `transcriptId`, `limit`, `regenerate`; non-destructive)
- Journal: `add_journal_entry`, `update_journal_entry`, `delete_journal_entry`
- Events and dates: `manage_contact_event`, `manage_date_invite`, `add_timeline_event`
- Playlists: `manage_playlist`
- Export: `export_vault`, `sync_export_file`
- Connections: `list_notifications`, `connect_contact_back`, `get_relationship_status`, `mark_notifications_read`, `get_point_ledger`

There is no write-as-another-user flag. Feed posts, messages, and vault media use `jexxxus-blxckbook`.
