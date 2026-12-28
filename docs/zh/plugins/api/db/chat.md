# chatRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

聊天记录和聊天违规记录。通过 `api.db.chatRepository` 访问。

- `chat_messages`：每条聊天一行，同时保存秒级 `sent_at` 与毫秒级 `sent_at_ms`。
- `chat_violations`：内容审核命中的记录。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `insertChatMessage` | `messageId, fromUserId, toUserId, message, levelId, channel, invalid = false, signature = null, recordable = false, sourceId = null, roomId = null` | 无 | 写入聊天记录：`invalid`、`recordable` 转成 0/1，`room_id` 为空时写 `null` |
| `getRecordableMessages` | `fromUserId, fromMs, toMs` | 数组 | 返回该发送者在时间范围内 `recordable = 1` 且 `invalid = 0` 的消息，按 `sent_at_ms, id` 升序 |
| `insertChatViolation` | `messageId, fromUserId, originalMessage, blocked, levelId, channel, violationReason, violationWords` | 无 | 写入违规记录：`blocked` 转成 0/1；`violationWords` 为数组时用逗号拼成字符串 |

## 返回字段

`getRecordableMessages` 每项：`message_id, from_user_id, level_id, channel, message, signature, source_id, sent_at, sent_at_ms`。

`chat_violations` 列：`id, message_id, from_user_id, original_message, blocked, level_id, channel, violation_reason, violation_words, created_at`。
