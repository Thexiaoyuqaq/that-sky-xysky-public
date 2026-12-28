# socialFeedPenpalRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

社交动态中的「笔友留言」——即 `social_feeds` 表里 `pool_type = 'SocialFeedPenpal'` 的行。通过 `api.db.socialFeedPenpalRepository` 访问。

笔友留言的收件人写在 `posted_to` 列（同时冗余在 `extra_data.posted_to`），发送者是 `user_id`。动态本体见 [socialFeedRepository](social-feed.md)，独立的笔友关系表见 [penpalRepository](penpal.md)。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPenpalFeeds` | `userId, friendIds, now = Date.now()` | 数组 | 读取 `posted_to = userId` 的可见未过期笔友留言，按时间倒序；`friendIds` 非空时只保留这些发送者；同一发送者只返回最新一条 |
| `hasReceivedPenpal` | `viewerId, friendId, now = Date.now()` | `boolean` | `friendId` 的收件箱里是否存在任何可见未过期留言（不限制发送者） |
| `retirePreviousPenpals` | `userId, receiverId` | 数字 | 把 `userId → receiverId` 的旧留言置为 `state = 'deleted'`，返回更新行数 |
| `getPenpalFeedBySender` | `senderId, receiverId, now = Date.now()` | 行或 `null` | 严格按 `sender → receiver` 方向取最新一条可见未过期留言 |
| `markPenpalRead` | `penpalId, viewerId` | 数字 | 在 `extra_data` 写入 `read_at`（ISO 字符串）；仅发送者或收件人可操作 |
| `deletePenpalFeed` | `penpalId, viewerId` | 数字 | 把留言置为 `deleted`；仅发送者或收件人可操作 |
| `insertPenpalReport` | `penpalId, userId, createdAt = 当前秒` | 无 | 写入 `penpal_reports`；同一用户同一留言只记一次 |

## 参数与匹配约定

- 用户 ID 兼容带横线、不带横线两种 UUID，也兼容带 `:hash` 后缀；比较时统一去掉后缀和横线并转小写。
- `penpalId` 是留言的 `social_feed_id`，查找时兼容「完整 ID / 完整 ID 前缀 / 基础 UUID 前缀」三种写法。
- `friendIds` 里的全零 UUID 会被自动忽略；为空数组时不过滤发送者。
- 「可见」指 `state` 为 `normal` 或 `NULL`；「未过期」指 `expire_at` 为 `NULL` 或大于 `now`。
- 同一发送者的去重发生在查询层：按 `user_id` 去掉 `:hash` 及横线后比较，只保留最新一条。`retirePreviousPenpals` 则把旧行真正改成 `deleted`。

## 与协议接口的对应

| 协议接口 | 对应方法 |
| --- | --- |
| `get_penpals` | `getPenpalFeeds` |
| `get_penpal_status` 的 `received_from_others` | `hasReceivedPenpal` |
| `get_penpal_by_sender_receiver` | `getPenpalFeedBySender` |
| `read_penpal` | `markPenpalRead` |
| `delete_penpal` | `deletePenpalFeed` |
| `report_penpal` | `insertPenpalReport` |

创建 `pool_type = 'SocialFeedPenpal'` 的留言走 `socialFeedRepository.createSocialFeed`，`postedTo` 传收件人；需要替换同一发送者的旧留言时调用 `retirePreviousPenpals`。

## 示例

```js
const penpals = await api.db.socialFeedPenpalRepository.getPenpalFeeds(userId, friendIds);
const hasUnread = await api.db.socialFeedPenpalRepository.hasReceivedPenpal(viewerId, friendId);
await api.db.socialFeedPenpalRepository.markPenpalRead(penpalId, viewerId);
```
