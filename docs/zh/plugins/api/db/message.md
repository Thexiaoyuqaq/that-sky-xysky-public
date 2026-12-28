# messageRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

站内消息（收件箱）与管理员消息管理。通过 `api.db.messageRepository` 访问。数据在 `messages` 表，全局消息的已读状态在 `global_message_user_status` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getMessages` | `userId, limit = 50` | 数组 | 返回玩家可见且未过期的消息（`to_user_id = userId` 或 `'all'`），整行 `messages.*`；按数据库原序，`limit` 默认 50 |
| `getUnreadMessageCount` | `userId` | 数字 | 返回可见、未过期且没有 `effective_seen_at` 的消息数 |
| `getPopupMessagesSince` | `userId, since` | 数组 | 返回 `sent_at >= since` 的本人消息，字段 `message_id, sent_at, properties` |
| `getMessagesWithStatus` | `userId, messageIds = null, limit = 50` | 数组 | 返回消息整行并附带 `effective_received_at / effective_seen_at / effective_redeemed_at`；传 `messageIds` 时按 ID 查，否则查未收到（`effective_received_at` 为空）的最近 `limit` 条 |
| `getMessage` | `messageId, userId` | 行或 `null` | 返回单条消息（仅限发给该用户或全局消息） |
| `markMessagesReceived` | `userId, messageIds, timestamp` | 无 | 把发给该用户的这些消息的 `received_at` 设为给定 Unix 秒；只改本人私信行 |
| `markMessagesSeen` | `userId, messageIds, timestamp` | 无 | 把发给该用户的这些消息的 `seen_at` 设为给定 Unix 秒 |
| `markMessageRedeemed` | `messageId, userId, timestamp` | 无 | 把发给该用户的该消息的 `redeemed_at` 设为给定 Unix 秒 |
| `getGlobalMessageIds` | `messageIds` | 数组 | 返回其中 `to_user_id = 'all'` 的消息 ID（`[{ message_id }]`） |
| `upsertGlobalMessageStatus` | `messageId, userId, field, timestamp` | 无 | 更新 `global_message_user_status` 的指定列（`received_at / seen_at / redeemed_at`），按 `(message_id, user_id)` 插入或更新 |
| `getAllMessages` | `userId, limit = 50, offset = 0` | 数组 | 分页返回玩家可见消息，带 `effective_*` 状态列，按 `sent_at` 倒序 |
| `adminGetAllMessages` | — | 数组 | 返回全部消息（不区分收件人），按 `sent_at` 倒序 |
| `adminInsertMessage` | `messageId, toUserId, fromUserId, subject, body, messageType, sentAt, expiresAt, attachmentsJson, propertiesJson` | `{ storedId, result }` | 插入消息；`messageId` 会自动规整为 24 位 hex（见下） |
| `adminDeleteMessage` | `messageId` | 数字 | 删除消息，返回删除行数 |
| `adminDeleteGlobalMessageStatus` | `messageId` | 无 | 删除该消息的所有全局已读状态 |
| `adminClearAllMessages` | — | 无 | 清空 `global_message_user_status` 和 `messages` |
| `adminUpdateMessage` | `messageId, subject, body, messageType, expiresAt, attachmentsJson, propertiesJson` | 数字 | 更新消息内容，返回更新行数 |
| `getUserCount` | — | 数字 | 返回 `users` 表总人数 |

## 状态列说明

- 每条消息自带 `received_at / seen_at / redeemed_at`（面向单人消息）；全局消息（`to_user_id = 'all'`）的每个用户状态存在 `global_message_user_status`。
- 查询结果里的 `effective_received_at / effective_seen_at / effective_redeemed_at` = `COALESCE(global_message_user_status.*, messages.*)`，可直接当最终状态用。
- `messages` 整行列：`message_id, to_user_id, from_user_id, subject, body, message_type, sent_at, expires_at, attachments, properties, received_at, seen_at, redeemed_at`。

## adminInsertMessage 的 ID 规整

`messageId` 若不是 24 位小写 hex：
- 取 `sentAt`（缺省当前秒）的十六进制后 8 位作为前缀；
- 剩余部分只保留十六进制字符、转小写并补齐到 16 位；
- 拼成 `timePart + body` 共 24 位 hex。

返回 `{ storedId, result }`，`storedId` 是实际入库的 ID。此方法**不推送 WebSocket**，需要推送时由调用方使用 `api.ws` 或业务层通知。

## 示例

```js
const msg = api.db.messageRepository;
const unread = await msg.getUnreadMessageCount(userId);
const list = await msg.getMessagesWithStatus(userId);
const { storedId } = await msg.adminInsertMessage(
  null, userId, 'system', '标题', '正文', 'notice',
  Math.floor(Date.now() / 1000), null, '[]', '{}'
);
```
