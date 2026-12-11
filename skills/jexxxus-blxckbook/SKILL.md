---
name: jexxxus-blxckbook
description: Read and write the signed-in member's BLXCKBOOK feed, messages, and vault assets through MCP or the API. Use when Grok Bot, Muse, or another agent should post, caption, reply, or store a photo or video.
---

# BLXCKBOOK for agents

Docs: https://docs.jexxx.us/console-skills

Sign in first. Read before you write. Every write includes `confirm: true`. Suggest a caption and alt text before posting media, then pass the member's approved wording.

## Feed

- `list_feed_posts` — recent posts, including `caption` and `alt_text`.
- `create_feed_post` — `body` is the post. Optional `caption`, `altText`, `visibility` (`public`, `connections`, `exclusive`), `mediaStoragePath`, `mediaKind` (`photo` or `video`), `taggedUserIds`.
- `update_own_feed_post` — same fields on `postId`. `clearMedia: true` removes the file pointer.
- `manage_own_feed_post` — `archive`, `restore`, or `permanent_delete`.

Media on a post points at a vault path. Create the file first.

## Messages

- `get_contact_message_history` — `contactName`, `contactId`, or `roomId`.
- `send_contact_message` — same locator plus `body`. Real rooms use `chat_messages`. Contacts without a linked account use simulated messages.

## Vault assets

- `get_vault_asset_details` — search by `title` or `assetId`. Returns caption, alt text, and where the file was shared.
- `manage_vault_asset` — `action` is `create`, `update`, or `delete`.
  - Create needs `kind` plus either `storagePath` (must start with the member's user id and a slash) or `mediaBase64` with `filename`. Decoded uploads cap at 4MB. Optional `title`, `caption`, `altText`, `visibility` (default `exclusive`), `contentType`.
  - Update and delete need `assetId`. Delete also removes the storage object when the path is owned.

These tools write only the signed-in member's rows. They do not accept another user's id.
