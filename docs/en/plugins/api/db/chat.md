# chatRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Chat history and chat violations. Access with `api.db.chatRepository`.

- `chat_messages`: one row per chat message, storing both second-level `sent_at` and millisecond-level `sent_at_ms`.
- `chat_violations`: records that failed content moderation.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `insertChatMessage` | `messageId, fromUserId, toUserId, message, levelId, channel, invalid = false, signature = null, recordable = false, sourceId = null, roomId = null` | Nothing | Insert a chat message; `invalid` and `recordable` become 0/1; empty `room_id` is stored as `null` |
| `getRecordableMessages` | `fromUserId, fromMs, toMs` | Array | Messages from this sender in the time range with `recordable = 1` and `invalid = 0`, ordered by `sent_at_ms, id` asc |
| `insertChatViolation` | `messageId, fromUserId, originalMessage, blocked, levelId, channel, violationReason, violationWords` | Nothing | Insert a violation; `blocked` becomes 0/1; array `violationWords` are joined with commas |

## Row fields

`getRecordableMessages` items: `message_id, from_user_id, level_id, channel, message, signature, source_id, sent_at, sent_at_ms`.

`chat_violations` columns: `id, message_id, from_user_id, original_message, blocked, level_id, channel, violation_reason, violation_words, created_at`.
