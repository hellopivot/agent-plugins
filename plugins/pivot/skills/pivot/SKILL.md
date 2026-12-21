---
name: pivot
description: Use the Pivot MCP tools correctly. Use whenever the user mentions Pivot or asks to read, search, send, react to or edit Pivot messages; look at or change Pivot spaces, rooms, blocks, goals, assignments, labels, roles or members; or check, triage or clear their Pivot inbox or notifications.
---

# Working in Pivot

Pivot is a collaboration app. Organizations hold **spaces**; a space holds
**rooms** (chat and calls), **blocks** (pages, goals, assignments, forms and
other content) and **members**. The `pivot` MCP server exposes Pivot's REST API
as tools, so each tool call is one API request made as whoever the user
authorized: themself, or an organization's integration user.

## Before the first call

- If no Pivot tools are available, or calls fail with an `auth` error whose
  `status` is 401, the user needs to sign in. In Claude Code: run `/mcp`,
  select **pivot** and choose **Authenticate**. In Codex: run
  `codex mcp login pivot`. A browser opens on Pivot's **Authorize access**
  screen; they pick **Personal** or an organization, then **Authorize**.
- Most tools need an `organizationId`, and many a `spaceId`. Start with
  `get_my_profile` and `get_my_organizations`, then
  `get_spaces_by_organization_id_v2` to find the space. Don't guess IDs.
- `get_my_profile`, `get_my_organizations` and the notification tools exist only
  when the user signed in as **Personal**. If they are missing, the connection
  acts as an organization; say so rather than reporting a failure.

## Reading

- Fetch only what the question needs. When the user wants everything, page
  until the tool says there is no more, as below.
- Most list tools take `limit` (default 50, maximum 500) and return
  `nextCursor` and `hasMore`. While `hasMore` is true, call again with
  `nextCursor` as `cursor`. `list_block_children` takes `pageSize` and returns
  only `nextCursor`; stop when it is empty.
- A read over 4 MiB fails with a `validation` error that names the paging
  argument to use. For `get_block_by_id` with `includeDescendants`, page the
  children with `list_block_children` instead.
- A thread: `get_thread_messages` with the thread root's ID as `parentId`.
  While `hasMore` is true, call again with `nextCursorSentAt` and
  `nextCursorMessageId` as `cursorSentAt` and `cursorMessageId`.
- Room history: `get_room_messages` returns newest first and has no `hasMore`.
  While `shardHasMore` is true, call again with `nextCursorSentAt` and
  `nextCursorMessageId` as `cursorSentAt` and `cursorMessageId`. When it is
  false, older messages may still exist: if `nextPartitionCursor` is set and is
  not earlier than the room's `createdAt` (from `get_room_by_id`), call again
  with only `cursorSentAt` set to `nextPartitionCursor`. Otherwise you have the
  whole history.
- Inbox: `get_my_notifications`, filtered by `types` and `query`. For example,
  review requests are `{"types": ["NOTIFICATION_TYPE_MENTIONED_MESSAGE"], "query": "review"}`.

## Writing

Writes are real and visible to other people. Confirm with the user before you
send a message, invite someone, change membership or roles, or delete anything,
unless they already asked for that exact action.

- Message tools (`edit_message`, `delete_message`, reactions) need the message's
  `sentAt`, and `threadRootMessageId` for a reply in a thread. Read the message
  first to get them.
- Reactions: `react_to_message` and `react_to_block_response` **replace** the
  caller's whole list of emoji on that item. To add one emoji, read the item's
  `reactions`, then send the caller's existing emoji plus the new one.
  `clear_message_reaction` and `clear_block_response_reaction` remove them.
  Other people's reactions are never touched.
- `create_block` can write the block's data in the same call, for example a
  goal's status and assignees: pass up to 20 `blockData` entries shaped like
  `create_block_data` bodies. Check `blockDataResults`: a failed entry keeps the
  block and the other entries. Retrying with the same `requestId` returns
  `replayed: true` and writes nothing again.
- `update_space_role` changes only the fields sent, but `permissions` replaces
  the role's whole set, so send every permission the role should keep.
- Archiving notifications takes each item's `id` and `createdAt`;
  `unarchive_my_notifications` puts them back in the inbox as read.

## Errors

Failed calls carry `error.code` and the REST `error.status`:

| Code           | Meaning and what to do                                                                                                                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `auth`         | `status` 401: not signed in or token revoked; ask the user to sign in again, as above. `status` 403: signed in but not allowed; say which identity lacks access, since signing in again won't help. |
| `not_found`    | Wrong ID, or the identity can't see it. Organization identities need access to the space.                                                                                                           |
| `validation`   | Fix the arguments the message names, such as a missing `sentAt` or a too-large page.                                                                                                                |
| `rate_limited` | Back off, then retry.                                                                                                                                                                               |
| `internal`     | Server error. After a write, read the item back before retrying: the write may have landed.                                                                                                         |
