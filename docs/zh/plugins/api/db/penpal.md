# penpalRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

笔友匹配、消息和状态。通过 `api.db.penpalRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getActivePenpalsCount` | `userId` | 数字 | 返回活跃笔友数量 |
| `countPenpals` | `userId, status?` | 数字 | 按状态统计笔友数量 |
| `getPenpalQueueEntry` | `userId` | 行或 `null` | 返回玩家的匹配队列记录 |
| `findPenpalMatch` | `userId` | 行或 `null` | 查找可匹配的笔友 |
| `getPenpal` | `penpalId, userId` | 行或 `null` | 返回笔友关系 |
| `addPenpalQueue` | `userId, preferredLanguage` | 无 | 加入匹配队列 |
| `removePenpalQueue` | `userId` | 无 | 离开匹配队列 |
| `createPenpal` | `penpalId, userId, partnerId` | 无 | 创建笔友关系 |
| `updatePenpalStatus` | `penpalId, userId, status` | 无 | 更新笔友状态 |
| `getPenpalsWithUnread` | `userId` | 数组 | 返回有未读消息的笔友 |
| `findPenpalMatchByLanguage` | `userId, language` | 行或 `null` | 按语言查找匹配 |
| `createPenpalFull` | `penpalId, userId, partnerId, nickname, source` | 无 | 创建完整笔友关系 |
| `getPenpalActive` | `penpalId, userId` | 行或 `null` | 返回有效的笔友关系 |
| `insertPenpalMessage` | `messageId, penpalId, fromUserId, toUserId, message, messageType` | 无 | 写入笔友消息 |
| `updatePenpalMessageCount` | `penpalId` | 无 | 更新消息计数 |
| `getOtherSidePenpal` | `partnerId, userId` | 行或 `null` | 返回对方视角的笔友关系 |
| `getPenpalMessages` | `userId, partnerId, limit, offset` | 数组 | 分页返回笔友消息 |
| `markPenpalMessagesRead` | `userId, partnerId` | 无 | 标记消息已读 |
| `updatePenpalNickname` | `penpalId, userId, nickname` | 无 | 更新笔友昵称 |
| `updatePenpalStatusByPartner` | `partnerId, userId, status` | 无 | 从对方视角更新状态 |
| `getPenpalsByFriends` | `userId, friendIds` | 数组 | 返回好友中同时是笔友的人 |
| `getPenpalStatusCounts` | `userId` | 行 | 按状态统计数量 |
| `getPenpalBySenderReceiver` | `userId, partnerId` | 行或 `null` | 按发送者和接收者查笔友关系 |
