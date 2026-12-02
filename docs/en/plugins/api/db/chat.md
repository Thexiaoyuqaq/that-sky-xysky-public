# chatRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Chat messages and chat violations. Access with `api.db.chatRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `insertChatMessage` | `messageId, fromUserId, toUserId, message, levelId, channel, invalid?, signature?, recordable?, sourceId?, roomId?` | Nothing | Write a chat message; `invalid` and `recordable` become 0/1, both second and millisecond timestamps are stored |
| `getRecordableMessages` | `fromUserId, fromMs, toMs` | Array | Recordable, valid messages in the time range, ascending |
| `insertChatViolation` | `messageId, fromUserId, originalMessage, blocked, levelId, channel, violationReason, violationWords` | Nothing | Write a violation; an array of words is joined with commas |
