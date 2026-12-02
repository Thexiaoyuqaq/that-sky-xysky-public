# chatRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

聊天记录和聊天违规。通过 `api.db.chatRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `insertChatMessage` | `messageId, fromUserId, toUserId, message, levelId, channel, invalid?, signature?, recordable?, sourceId?, roomId?` | 无 | 写入聊天记录；`invalid` 和 `recordable` 会转成 0/1，同时写入秒级和毫秒级时间 |
| `getRecordableMessages` | `fromUserId, fromMs, toMs` | 数组 | 返回时间范围内可录制且有效的消息，按时间升序 |
| `insertChatViolation` | `messageId, fromUserId, originalMessage, blocked, levelId, channel, violationReason, violationWords` | 无 | 写入违规记录；`violationWords` 数组会拼成逗号分隔字符串 |
