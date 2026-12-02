# messageRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

站内消息。通过 `api.db.messageRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getMessages` | `userId, limit = 50` | 数组 | 返回玩家最近的消息 |
| `getUnreadMessageCount` | `userId` | 数字 | 返回未读数量 |
| `getPopupMessagesSince` | `userId, since` | 数组 | 返回某个时间之后需要弹窗的消息 |
| `getMessagesWithStatus` | `userId, messageIds?, limit = 50` | 数组 | 返回消息和玩家的已读/领取状态 |
| `getMessage` | `messageId, userId` | 行或 `null` | 返回单条消息 |
| `markMessagesReceived` | `userId, messageIds, timestamp` | 无 | 标记为已收到 |
| `markMessagesSeen` | `userId, messageIds, timestamp` | 无 | 标记为已读 |
| `markMessageRedeemed` | `messageId, userId, timestamp` | 无 | 标记附件已领取 |
| `getGlobalMessageIds` | `messageIds` | 数组 | 返回其中的全局消息 ID |
| `upsertGlobalMessageStatus` | `messageId, userId, field, timestamp` | 无 | 更新玩家对全局消息的状态字段 |
| `getAllMessages` | `userId, limit = 50, offset = 0` | 数组 | 分页返回玩家消息 |
| `adminGetAllMessages` | — | 数组 | 管理端返回全部消息 |
| `adminInsertMessage` | `messageId, toUserId, fromUserId, subject, body, messageType, sentAt, expiresAt, attachmentsJson, propertiesJson` | 无 | 管理端插入消息 |
| `adminDeleteMessage` | `messageId` | 无 | 管理端删除消息 |
| `adminDeleteGlobalMessageStatus` | `messageId` | 无 | 管理端删除全局消息状态 |
| `adminClearAllMessages` | — | 无 | 管理端清空消息 |
| `adminUpdateMessage` | `messageId, subject, body, messageType, expiresAt, attachmentsJson, propertiesJson` | 无 | 管理端更新消息 |
| `getUserCount` | — | 数字 | 返回用户数量 |
