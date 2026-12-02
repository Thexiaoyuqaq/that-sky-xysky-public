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
