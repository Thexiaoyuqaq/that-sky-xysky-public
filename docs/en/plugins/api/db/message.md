# messageRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

In-game mail. Access with `api.db.messageRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getMessages` | `userId, limit = 50` | Array | Recent messages |
| `getUnreadMessageCount` | `userId` | Number | Unread count |
| `getPopupMessagesSince` | `userId, since` | Array | Messages that should pop up after `since` |
| `getMessagesWithStatus` | `userId, messageIds?, limit = 50` | Array | Messages with the player's read/claim status |
| `getMessage` | `messageId, userId` | Row or `null` | One message |
| `markMessagesReceived` | `userId, messageIds, timestamp` | Nothing | Mark as received |
| `markMessagesSeen` | `userId, messageIds, timestamp` | Nothing | Mark as seen |
| `markMessageRedeemed` | `messageId, userId, timestamp` | Nothing | Mark attachments as claimed |
| `getGlobalMessageIds` | `messageIds` | Array | Which of the IDs are global messages |
| `upsertGlobalMessageStatus` | `messageId, userId, field, timestamp` | Nothing | Update one status field for a global message |
| `getAllMessages` | `userId, limit = 50, offset = 0` | Array | Page through messages |
| `adminGetAllMessages` | — | Array | Admin: all messages |
| `adminInsertMessage` | `messageId, toUserId, fromUserId, subject, body, messageType, sentAt, expiresAt, attachmentsJson, propertiesJson` | Nothing | Admin: insert a message |
| `adminDeleteMessage` | `messageId` | Nothing | Admin: delete a message |
| `adminDeleteGlobalMessageStatus` | `messageId` | Nothing | Admin: delete global message status |
| `adminClearAllMessages` | — | Nothing | Admin: clear messages |
| `adminUpdateMessage` | `messageId, subject, body, messageType, expiresAt, attachmentsJson, propertiesJson` | Nothing | Admin: update a message |
| `getUserCount` | — | Number | User count |
