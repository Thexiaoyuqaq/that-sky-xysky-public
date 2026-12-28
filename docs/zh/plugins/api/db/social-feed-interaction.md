# socialFeedInteractionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

社交动态的互动明细与计数器：点赞、隐藏、举报、超级喜欢。通过 `api.db.socialFeedInteractionRepository` 访问。

动态本体（创建、查询、状态、评论）在 [socialFeedRepository](social-feed.md)。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getFeedLike` | `socialFeedId, userId` | 行或 `null` | 用户是否点赞该动态；返回 `{ id }` |
| `getLikedFeedIds` | `userId, feedIds` | `Map` | 批量查已点赞动态，键为 `social_feed_id`，值为点赞时间 `created_at` |
| `deleteFeedLike` | `socialFeedId, userId` | 数字 | 删除点赞记录，返回删除行数 |
| `insertFeedLike` | `socialFeedId, userId, createdAt` | 无 | 写入点赞记录 |
| `incrementFeedLikeCount` | `socialFeedId, delta = 1` | 无 | `total_like_count` 与 `score` 同时增减，结果不小于 0 |
| `getFeedHide` | `socialFeedId, userId` | 行或 `null` | 查询隐藏记录；返回 `{ id }` |
| `insertFeedHide` | `socialFeedId, userId, createdAt = 当前秒` | 无 | 写入隐藏记录；同一用户同一动态只保留一条 |
| `deleteFeedHide` | `socialFeedId, userId` | 数字 | 删除隐藏记录，返回删除行数 |
| `incrementFeedHideCount` | `socialFeedId, delta = 1` | 无 | `total_hide_count` 增减，不小于 0 |
| `getHiddenFeedIds` | `userId, feedIds` | `Set` | 返回给定动态中该用户已隐藏的 ID 集合 |
| `getFeedReport` | `socialFeedId, userId` | 行或 `null` | 查询举报记录；返回 `{ id }` |
| `insertFeedReport` | `socialFeedId, userId, authorId = null, createdAt = 当前秒` | 无 | 写入举报记录；同一用户同一动态只保留一条 |
| `incrementFeedReportCount` | `socialFeedId, delta = 1` | 无 | `total_report_count` 增减，不小于 0 |
| `incrementFeedAttemptCount` | `socialFeedId, delta = 1` | 无 | `total_attempt_count` 增减，不小于 0 |
| `incrementFeedSucceedCount` | `socialFeedId, delta = 1` | 无 | `total_succeed_count` 增减，不小于 0 |
| `incrementFeedSuperLikeCount` | `socialFeedId, delta = 1` | 无 | `total_super_like_count` 增减，不小于 0 |
| `getSuperLike` | `userId, socialFeedId, broadcastId, eventId` | 行或 `null` | 查询超级喜欢记录；返回 `{ id }` |
| `insertSuperLike` | `userId, socialFeedId, broadcastId, eventId, createdAt = 当前秒` | 无 | 写入超级喜欢记录 |
| `deleteSuperLike` | `userId, socialFeedId, broadcastId, eventId` | 数字 | 删除超级喜欢记录，返回删除行数 |
| `hasSuperLikeBroadcaster` | `userId, broadcastId, eventId` | `boolean` | 该用户是否对某次广播超级喜欢过（忽略 `social_feed_id`） |

## 参数与匹配约定

- `userId` 允许带 `:hash` 后缀，查询时按 `user_id LIKE 'uuid%'` 匹配；因此同一条 `social_feed_likes / hides / reports / super_likes` 记录对同一用户的不同形态都命中。
- `insertFeedHide`、`insertFeedReport`、`insertSuperLike` 用插入忽略（唯一键冲突时不覆盖），重复调用不会写第二条。
- `socialFeedId` 在明细表里是**精确匹配**，不走前缀；超级喜欢的 `socialFeedId` 一律转成字符串存储，`broadcastId` 转字符串、`eventId` 转整数。
- `delta` 为 0、非数字或 `socialFeedId` 为空时计数器方法直接返回；正数/负数都会把计数下限钳到 0（`score` 只在 `incrementFeedLikeCount` 中同步变化）。

## 各明细表字段

| 表 | 列 |
| --- | --- |
| `social_feed_likes` | `id, social_feed_id, user_id, created_at` |
| `social_feed_hides` | `id, social_feed_id, user_id, created_at` |
| `social_feed_reports` | `id, social_feed_id, user_id, author_id, created_at` |
| `social_feed_super_likes` | `id, user_id, social_feed_id, broadcast_id, event_id, created_at` |

`created_at` 为 Unix 秒；`social_feed_reports` 的 `author_id` 是被举报动态的作者（可空），管理端举报查询会用到它。

## 示例

```js
const likes = api.db.socialFeedInteractionRepository;
const likedMap = await likes.getLikedFeedIds(userId, feedIds); // Map<feedId, likedAt>
if (!likedMap.has(feedId)) {
  await likes.insertFeedLike(feedId, userId, Math.floor(Date.now() / 1000));
  await likes.incrementFeedLikeCount(feedId, 1);
}
```
