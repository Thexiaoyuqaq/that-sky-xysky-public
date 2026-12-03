# socialFeedRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

社交动态、点赞、评论、隐藏、举报和超级喜欢。通过 `api.db.socialFeedRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `createSocialFeed` | `socialFeedId, userId, poolType, poolName, message, commentsEnabled, tags, extraData, posX, posY, posZ, createdAt, expireAt, metadata = {}` | 无 | 创建动态 |
| `incrementFeedCommentCount` | `replyTo` | 无 | 评论数加 1 |
| `getUserFeeds` | `userId, poolType, poolName, now` | 数组 | 返回玩家自己发的动态 |
| `getUserFeedsByTarget` | `targetUserId, poolType, poolName, now, requesterUserId?` | 数组 | 返回指定玩家对外的动态 |
| `isFeedVisibleToUser` | `socialFeedId, requesterUserId` | `boolean` | 动态是否对请求者可见 |
| `getFeedsByIds` | `socialFeedIds` | 数组 | 按 ID 批量查询动态 |
| `getFeedsByIdsContext` | `socialFeedIds, authorId?, sharerId?` | 数组 | 按 ID 查询，并带作者/分享者上下文 |
| `getFeedByIdLike` | `socialFeedId, authorId` | 行或 `null` | 按 ID 和作者查询 |
| `getFeedLike` | `socialFeedId, userId` | 行或 `null` | 查询点赞记录 |
| `getLikedFeedIds` | `userId, feedIds` | 数组 | 返回已点赞的动态 ID |
| `deleteFeedLike` | `socialFeedId, userId` | 无 | 删除点赞 |
| `insertFeedLike` | `socialFeedId, userId, createdAt` | 无 | 写入点赞 |
| `insertFeedHide` | `socialFeedId, userId, createdAt?` | 无 | 写入隐藏记录 |
| `insertFeedReport` | `socialFeedId, userId, authorId?, createdAt?` | 无 | 写入举报记录 |
| `insertSuperLike` | `userId, socialFeedId, broadcastId, eventId, createdAt?` | 无 | 写入超级喜欢记录 |
| `incrementFeedLikeCount` | `socialFeedId, delta = 1` | 无 | 点赞数增减 |
| `updateFeedState` | `socialFeedId, state` | 无 | 更新动态状态 |
| `retirePreviousComments` | `parentId, userId, keepSocialFeedId?` | 无 | 让旧评论失效，只保留指定评论 |
| `getFeedComments` | `replyTo` | 数组 | 返回某条动态的评论 |
| `updateFeedCommentsEnabled` | `socialFeedId, enabled` | 无 | 开关评论 |
| `reconcileFeedExpirations` | `lifetimeMs` | 无 | 按生命周期清理过期动态 |
| `getCuratedFeeds` | `poolType, poolName, now, limit, minCreatedAt?` | 数组 | 返回推荐流 |
| `getCuratedFeedsByAuthors` | `poolType, poolName, now, authorIds, limit = 300, minCreatedAt?` | 数组 | 只从指定作者取推荐流 |
| `getCuratedFeedsExcludingAuthors` | `poolType, poolName, now, excludedAuthorIds, limit = 500, minCreatedAt?` | 数组 | 排除指定作者的推荐流 |
| `getCuratedFeedsCount` | `poolType, poolName, now, minCreatedAt?` | 数字 | 推荐流数量 |
| `updateFeedContent` | `socialFeedId, userId, message, isPrivate` | 无 | 更新动态内容 |
| `updateFeedChildrenEnabled` | `socialFeedId, enabled` | 无 | 开关子内容 |
| `getFeedHide` | `socialFeedId, userId` | 行或 `null` | 查询隐藏记录 |
| `deleteFeedHide` | `socialFeedId, userId` | 无 | 删除隐藏记录 |
| `incrementFeedHideCount` | `socialFeedId, delta = 1` | 无 | 隐藏数增减 |
| `getFeedReport` | `socialFeedId, userId` | 行或 `null` | 查询举报记录 |
| `incrementFeedReportCount` | `socialFeedId, delta = 1` | 无 | 举报数增减 |
| `incrementFeedAttemptCount` | `socialFeedId, delta = 1` | 无 | 尝试数增减 |
| `incrementFeedSucceedCount` | `socialFeedId, delta = 1` | 无 | 成功数增减 |
| `incrementFeedSuperLikeCount` | `socialFeedId, delta = 1` | 无 | 超级喜欢数增减 |
| `getSuperLike` | `userId, socialFeedId, broadcastId, eventId` | 行或 `null` | 查询超级喜欢 |
| `deleteSuperLike` | `userId, socialFeedId, broadcastId, eventId` | 无 | 删除超级喜欢 |
| `getAccumulatedLikesCount` | `poolType, poolName, authorId` | 数字 | 统计累计点赞 |
| `hasSuperLikeBroadcaster` | `userId, broadcastId, eventId` | `boolean` | 是否有超级喜欢广播 |
| `getHiddenFeedIds` | `userId, feedIds` | 数组 | 返回已隐藏的动态 ID |
| `mergeFeedExtraData` | `socialFeedId, patch` | 无 | 合并动态的额外数据 |
| `markPenpalRead` | `penpalId, viewerId` | 无 | 标记笔友动态已读 |
| `deletePenpalFeed` | `penpalId, viewerId` | 无 | 删除笔友动态 |
| `insertPenpalReport` | `penpalId, userId, createdAt?` | 无 | 记录笔友动态举报 |
| `getPenpalFeeds` | `userId, friendIds, now` | 数组 | 收件箱：发给 `userId` 的笔友动态，`friendIds` 非空时只取这些发送者；同一发送者只返回最新一条，按时间倒序 |
| `getPenpalsByAuthor` | `userId, authorId, now` | 数组 | 指定作者发给 `userId`（或未指定收件人）的笔友动态 |
| `hasReceivedPenpal` | `viewerId, friendId, now` | `boolean` | `friendId` 的收件箱里是否有未删除、未过期的笔友动态（不限制发送者） |
| `getPenpalFeedBySenderReceiver` | `senderId, receiverId, now` | 行或 `null` | 按方向查笔友动态：先查 `sender → receiver`，没有再查反向 |
| `getPenpalFeedBySender` | `senderId, receiverId, now` | 行或 `null` | 只查 `sender → receiver` 这一个方向的笔友动态 |
| `retirePreviousPenpals` | `userId, receiverId` | 数字 | 把该发送者发给该收件人的旧笔友留言置为 `deleted`，返回影响行数 |
| `getChildFeeds` | `parentId, now, limit = 100` | 数组 | 返回某条动态的子内容（子 feed） |

笔友查询兼容带横线和不带横线两种 UUID 写法（`user_id` 带 `:hash` 后缀也能匹配）。

## 笔友行为约定

- `pool_type = "SocialFeedPenpal"` 的动态存在 `social_feeds` 表，收件人写在 `posted_to` 列（同时冗余在 `extra_data.posted_to`）。
- `get_penpals` 返回收件箱（别人发给我的），同一发送者只返回最新一条；`get_penpal_by_sender_receiver` 严格按请求的 `sender_id → receiver_id` 方向返回，无反向兜底。
- `get_penpal_status` 的 `received_from_others` 表示 **`friend_id` 的收件箱里是否存在任何留言**（`posted_to = friend_id`，不限制发送者），全部删除或过期后恢复为 `false`。
- create 收到 `SocialFeedPenpal` 时，同一发送者给同一收件人只保留最新一条，旧行置为 `deleted`。
