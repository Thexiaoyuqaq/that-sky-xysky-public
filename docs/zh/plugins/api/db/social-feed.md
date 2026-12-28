# socialFeedRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

社交动态本体（`social_feeds` 表）的读写与查询。通过 `api.db.socialFeedRepository` 访问。

点赞 / 隐藏 / 举报 / 超级喜欢等互动明细与计数器在 [socialFeedInteractionRepository](social-feed-interaction.md)，笔友动态在 [socialFeedPenpalRepository](social-feed-penpal.md)。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `createSocialFeed` | `socialFeedId, userId, poolType, poolName, message, commentsEnabled, tags, extraData, posX, posY, posZ, createdAt, expireAt, metadata = {}` | 无 | 插入一条动态，`state = 'normal'`，计数器归零 |
| `incrementFeedCommentCount` | `replyTo` | 无 | 给 `replyTo` 指向的动态 `total_comment_count` 加 1 |
| `getUserFeedsByTarget` | `targetUserId, poolType, poolName, now, requesterUserId = null` | 数组 | 返回目标玩家在指定池内未过期且 `state = 'normal'` 的动态，按发布倒序，过滤私密动态 |
| `isFeedVisibleToUser` | `socialFeedId, requesterUserId` | `{ visible, feed }` | 判断动态对请求者是否可见；找不到动态时为 `{ visible: false, feed: null }` |
| `getFeedsByIdsContext` | `socialFeedIds, authorId = null, sharerId = null` | 数组 | 按 ID 批量查询整行，支持 `uuid` 前缀匹配；`authorId` 非空且非零 UUID 时限定作者 |
| `getFeedByIdLike` | `socialFeedId, authorId` | 行或 `null` | 按 ID 或 `uuid` 前缀查一条动态 |
| `updateFeedState` | `socialFeedId, state` | 数字 | 修改动态状态，返回受影响行数 |
| `retirePreviousComments` | `parentId, userId, keepSocialFeedId = null` | 数字 | 把该用户对 `parentId` 的旧评论置为 `deleted`，可保留一条 |
| `getFeedComments` | `replyTo` | 数组 | 返回某动态的可见评论（`pool_type = 'SocialFeedComment'`），按时间升序 |
| `updateFeedCommentsEnabled` | `socialFeedId, enabled` | 无 | 开关评论 |
| `reconcileFeedExpirations` | `lifetimeMs` | 数字 | 按 `创建时间 + lifetimeMs` 重算并回写 `expire_at`，返回更新行数 |
| `getCuratedFeedsByAuthors` | `poolType, poolName, now, authorIds, limit = 300, minCreatedAt = null` | 数组 | 只取指定作者未过期动态，按 `score / total_like_count / created_at` 倒序 |
| `getCuratedFeedsExcludingAuthors` | `poolType, poolName, now, excludedAuthorIds, limit = 500, minCreatedAt = null` | 数组 | 排除指定作者取推荐流，排序同上 |
| `updateFeedContent` | `socialFeedId, userId, message, isPrivate` | 数字 | 仅作者本人可改正文与私密标记；`isPrivate` 写入 `extra_data.private` |
| `updateFeedChildrenEnabled` | `socialFeedId, enabled` | 数字 | 开关子内容 |
| `getChildFeeds` | `parentId, now = Date.now(), limit = 100` | 数组 | 返回 `reply_to` 指向父动态的未过期子 feed（不含评论），按时间倒序；上限 500 |
| `mergeFeedExtraData` | `socialFeedId, patch` | 数字 | 把 `patch` 浅合并进 `extra_data`，返回更新行数 |
| `getAccumulatedLikesCount` | `poolType, poolName, authorId` | 数字 | 汇总正常状态动态的 `total_like_count`；参数为空的项不加筛选 |

## 参数约定

- `socialFeedId` 形如 `uuid:8位hash`。除 `updateFeedState`、`updateFeedCommentsEnabled`、`updateFeedChildrenEnabled` 用精确匹配外，其余查询都是「完全匹配 或 `uuid` 前缀匹配」（`getFeedByIdLike`、`getFeedsByIdsContext`、`getFeedComments`、`getChildFeeds`、`updateFeedContent`、`mergeFeedExtraData`）。
- `userId` / `authorId` 允许带 `:hash` 后缀，匹配时按 `user_id LIKE 'uuid%'`；`isZeroUuid` 判断为全零的 `authorId` 不生效。
- 评论和子 feed 的 `reply_to` 存**基础 UUID**（即父 feed 的 `uuid` 部分），不是带 hash 的完整 ID。

## createSocialFeed 的 metadata

第 14 个参数 `metadata` 是可选的补充字段，支持：

| 字段 | 写入列 | 说明 |
| --- | --- | --- |
| `levelId` | `level_id` | 缺省用 `poolName` |
| `authorId` | `author_id` | 缺省用 `userId` 去掉 `:hash` |
| `contentType` | `content_type` | |
| `content` | `content` | |
| `recordingId` | `recording_id` | |
| `childrenEnabled` | `children_enabled` | 转成 0/1 |
| `parentFeed` | `reply_to` | 缺省从 `extraData.reply_to` 解析 |
| `postedTo` | `posted_to` | 笔友收件人 |

`tags`、`extraData` 原样写入；`posX / posY / posZ` 对应 `location_xz_x / location_y / location_xz_z`；`create_at` 和 `created_at` 都写 `createdAt`，`expire_at` 写 `expireAt`。

## 返回行字段

`selectAll()` 返回的整行包含：`social_feed_id, user_id, pool_type, pool_name, level_id, author_id, content_type, content, recording_id, message, comments_enabled, children_enabled, tags, extra_data, reply_to, posted_to, state, location_xz_x, location_y, location_xz_z, score, total_like_count, total_report_count, total_hide_count, total_super_like_count, total_comment_count, total_reported_comment_count, total_attempt_count, total_succeed_count, is_poisoned, create_at, created_at, expire_at`。

- `create_at` / `expire_at` 是**毫秒**时间戳；`created_at` 与 `create_at` 同值。
- `state`：`normal` 可见；`deleted` 视为已删除。
- `extra_data` 是 JSON 字符串，常用键 `private`、`reply_to`、`posted_to`、`read_at`。
- `total_attempt_count` / `total_succeed_count` 只在互动仓库维护，create 时不显式置零。

## 可见性规则

`getUserFeedsByTarget` 与 `isFeedVisibleToUser` 共用同一规则：

- `extra_data.private` 为真时只有作者本人可见。
- `pool_type = 'SocialFeedComment'` 且 `extra_data.private` 缺失时也视为私密，只有作者可见。
- `getCuratedFeedsByAuthors` / `getCuratedFeedsExcludingAuthors` 只要求 `state = 'normal'` 且未过期，不套用上面的私密规则；需要过滤时自行检查 `extra_data.private`。

## 示例

```js
const feeds = await api.db.socialFeedRepository.getUserFeedsByTarget(
  userId, 'SocialFeedPool', 'public', Date.now(), requesterId
);
const { visible, feed } = await api.db.socialFeedRepository.isFeedVisibleToUser(feedId, requesterId);
await api.db.socialFeedRepository.updateFeedState(feedId, 'deleted');
```

## 相关

- 点赞 / 隐藏 / 举报 / 超级喜欢与计数器：`socialFeedInteractionRepository`
- 笔友动态：`socialFeedPenpalRepository`
- 举报查询：`reportRepository`
