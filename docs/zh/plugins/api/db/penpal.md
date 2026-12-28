# penpalRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

传统笔友系统（`penpals` / `penpal_messages` / `penpal_queue` 表）。通过 `api.db.penpalRepository` 访问。

> 0.35.x 客户端里的「笔友留言」已改为 `social_feeds` 中 `pool_type = 'SocialFeedPenpal'` 的行，对应仓库是 [socialFeedPenpalRepository](social-feed-penpal.md)。本仓库操作的是独立的 `penpals` 关系表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getActivePenpalsCount` | `userId` | 数字 | 返回 `status = 'active'` 的笔友数量 |
| `countPenpals` | `userId, status = null` | 数字 | 统计笔友数量；`status` 为空时统计全部 |
| `getPenpalQueueEntry` | `userId` | 行或 `null` | 返回玩家的匹配队列记录（`penpal_queue` 整行） |
| `findPenpalMatch` | `userId` | 行或 `null` | 从队列里找任意一个其他玩家 |
| `findPenpalMatchByLanguage` | `userId, language` | 行或 `null` | 从队列里找 `preferred_language = language` 的其他玩家 |
| `getPenpal` | `penpalId, userId` | 行或 `null` | 返回该用户视角的笔友关系整行 |
| `addPenpalQueue` | `userId, preferredLanguage` | 无 | 加入匹配队列（插入忽略，已存在不更新） |
| `removePenpalQueue` | `userId` | 无 | 离开匹配队列 |
| `updatePenpalStatus` | `penpalId, userId, status` | 无 | 更新该用户视角的笔友状态 |
| `updatePenpalStatusByPartner` | `partnerId, userId, status` | 无 | 更新 `partnerId → userId` 方向且当前 `active` 的笔友状态 |
| `getPenpalsWithUnread` | `userId` | 数组 | 返回 `active` 笔友整行，并附带 `unread_count`（发给该用户且 `is_read = 0` 的消息数） |
| `createPenpalFull` | `penpalId, userId, partnerId, nickname, source` | 无 | 创建笔友关系（`status = 'active'`、`message_count = 0`） |
| `getPenpalActive` | `penpalId, userId` | 行或 `null` | 返回该用户视角下 `active` 的笔友关系 |
| `insertPenpalMessage` | `messageId, penpalId, fromUserId, toUserId, message, messageType` | 无 | 写入笔友消息；`messageType` 缺省 `'text'`，`is_read = 0` |
| `updatePenpalMessageCount` | `penpalId` | 无 | `message_count` 加 1 并刷新 `last_message_at`（两个方向的行都会更新） |
| `getOtherSidePenpal` | `partnerId, userId` | 行或 `null` | 返回对方视角的 `active` 笔友关系，只含 `{ penpal_id }` |
| `getPenpalMessages` | `userId, partnerId, limit, offset` | 数组 | 返回两人之间的消息（双向），按 `created_at` 倒序；`limit` 1..500 默认 50，`offset` 0..100000 默认 0 |
| `markPenpalMessagesRead` | `userId, partnerId` | 无 | 把 `partnerId → userId` 的未读消息标为已读 |
| `updatePenpalNickname` | `penpalId, userId, nickname` | 无 | 更新该用户视角的笔友昵称 |

举报笔友留言请用 [socialFeedPenpalRepository](social-feed-penpal.md) 的 `insertPenpalReport`。

## 已删除的方法

以下旧文档里的方法已移除：`createPenpal`（用 `createPenpalFull`）、`getPenpalsByFriends`、`getPenpalStatusCounts`（用 `countPenpals` / `getActivePenpalsCount`）、`getPenpalBySenderReceiver`（用 `getPenpal` / `getOtherSidePenpal`）。

## 表字段

- `penpals`：`id, penpal_id, user_id, partner_id, nickname, status, message_count, matched_at, last_message_at, source`。
- `penpal_messages`：`id, message_id, penpal_id, from_user_id, to_user_id, message, message_type, is_read, created_at`。
- `penpal_queue`：`id, user_id, preferred_language, queued_at`。

## 示例

```js
const penpal = api.db.penpalRepository;
await penpal.addPenpalQueue(userId, 'zh');
const match = await penpal.findPenpalMatchByLanguage(userId, 'zh');
if (match) {
  await penpal.removePenpalQueue(userId);
  await penpal.removePenpalQueue(match.user_id);
}
```
