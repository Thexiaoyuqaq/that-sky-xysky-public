# messageRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

In-game mail (inbox) and admin message management. Access with `api.db.messageRepository`. Data in `messages`; per-user state of global messages lives in `global_message_user_status`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getMessages` | `userId, limit = 50` | Array | Visible, unexpired messages (`to_user_id = userId` or `'all'`), `messages.*`; database order, `limit` default 50 |
| `getUnreadMessageCount` | `userId` | Number | Visible, unexpired messages without `effective_seen_at` |
| `getPopupMessagesSince` | `userId, since` | Array | Own messages with `sent_at >= since`: `message_id, sent_at, properties` |
| `getMessagesWithStatus` | `userId, messageIds = null, limit = 50` | Array | Message rows plus `effective_received_at / effective_seen_at / effective_redeemed_at`; with `messageIds` looks up by id, otherwise the latest `limit` messages not yet received (`effective_received_at` null) |
| `getMessage` | `messageId, userId` | Row or `null` | One message (only if addressed to the user or global) |
| `markMessagesReceived` | `userId, messageIds, timestamp` | Nothing | Set `received_at` (Unix seconds) on these messages addressed to the user; personal rows only |
| `markMessagesSeen` | `userId, messageIds, timestamp` | Nothing | Set `seen_at` (Unix seconds) on these messages addressed to the user |
| `markMessageRedeemed` | `messageId, userId, timestamp` | Nothing | Set `redeemed_at` (Unix seconds) on this message addressed to the user |
| `getGlobalMessageIds` | `messageIds` | Array | Which of the ids have `to_user_id = 'all'` (`[{ message_id }]`) |
| `upsertGlobalMessageStatus` | `messageId, userId, field, timestamp` | Nothing | Upsert a column (`received_at / seen_at / redeemed_at`) in `global_message_user_status` by `(message_id, user_id)` |
| `getAllMessages` | `userId, limit = 50, offset = 0` | Array | Paged visible messages with `effective_*` columns, newest first by `sent_at` |
| `adminGetAllMessages` | — | Array | All messages (any recipient), newest first |
| `adminInsertMessage` | `messageId, toUserId, fromUserId, subject, body, messageType, sentAt, expiresAt, attachmentsJson, propertiesJson` | `{ storedId, result }` | Insert a message; `messageId` is normalized to 24 hex chars (see below) |
| `adminDeleteMessage` | `messageId` | Number | Delete the message; returns deleted rows |
| `adminDeleteGlobalMessageStatus` | `messageId` | Nothing | Delete all global status rows of the message |
| `adminClearAllMessages` | — | Nothing | Clear `global_message_user_status` and `messages` |
| `adminUpdateMessage` | `messageId, subject, body, messageType, expiresAt, attachmentsJson, propertiesJson` | Number | Update the message; returns updated rows |
| `getUserCount` | — | Number | Total rows in `users` |

## Status columns

- Each message carries `received_at / seen_at / redeemed_at` (personal messages); for global messages (`to_user_id = 'all'`) each user's state lives in `global_message_user_status`.
- Result columns `effective_received_at / effective_seen_at / effective_redeemed_at` = `COALESCE(global_message_user_status.*, messages.*)` and can be used directly.
- Full `messages` columns: `message_id, to_user_id, from_user_id, subject, body, message_type, sent_at, expires_at, attachments, properties, received_at, seen_at, redeemed_at`.

## `adminInsertMessage` id normalization

When `messageId` is not 24 lowercase hex chars:
- the last 8 hex digits of `sentAt` (default now, seconds) become the prefix;
- the remaining non-hex chars are dropped, lowercased and padded to 16 chars;
- the result is `timePart + body`, 24 hex chars.

It returns `{ storedId, result }` where `storedId` is the id actually stored. This method does **not** push WebSocket messages; push from the caller via `api.ws` or the business layer.

## Example

```js
const msg = api.db.messageRepository;
const unread = await msg.getUnreadMessageCount(userId);
const list = await msg.getMessagesWithStatus(userId);
const { storedId } = await msg.adminInsertMessage(
  null, userId, 'system', 'Title', 'Body', 'notice',
  Math.floor(Date.now() / 1000), null, '[]', '{}'
);
```
