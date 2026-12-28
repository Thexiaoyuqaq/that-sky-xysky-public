# socialFeedRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Reads and writes for social feed posts themselves (the `social_feeds` table). Access with `api.db.socialFeedRepository`.

Interaction records and counters (likes / hides / reports / super likes) live in [socialFeedInteractionRepository](social-feed-interaction.md); pen pal posts live in [socialFeedPenpalRepository](social-feed-penpal.md).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createSocialFeed` | `socialFeedId, userId, poolType, poolName, message, commentsEnabled, tags, extraData, posX, posY, posZ, createdAt, expireAt, metadata = {}` | Nothing | Insert a post with `state = 'normal'` and zeroed counters |
| `incrementFeedCommentCount` | `replyTo` | Nothing | Add 1 to `total_comment_count` of the feed that `replyTo` points at |
| `getUserFeedsByTarget` | `targetUserId, poolType, poolName, now, requesterUserId = null` | Array | Target player's unexpired `state = 'normal'` posts in the pool, newest first, private posts filtered |
| `isFeedVisibleToUser` | `socialFeedId, requesterUserId` | `{ visible, feed }` | Whether the post is visible to the requester; `{ visible: false, feed: null }` when missing |
| `getFeedsByIdsContext` | `socialFeedIds, authorId = null, sharerId = null` | Array | Batch lookup of full rows; accepts `uuid` prefix match; non-empty non-zero `authorId` restricts to that author |
| `getFeedByIdLike` | `socialFeedId, authorId` | Row or `null` | One post by exact id or `uuid` prefix |
| `updateFeedState` | `socialFeedId, state` | Number | Update `state`, returns affected rows |
| `retirePreviousComments` | `parentId, userId, keepSocialFeedId = null` | Number | Mark the user's earlier comments on `parentId` as `deleted`; optionally keep one |
| `getFeedComments` | `replyTo` | Array | Visible comments on a post (`pool_type = 'SocialFeedComment'`), oldest first |
| `updateFeedCommentsEnabled` | `socialFeedId, enabled` | Nothing | Toggle comments |
| `reconcileFeedExpirations` | `lifetimeMs` | Number | Recompute and write `expire_at = created + lifetimeMs`; returns updated rows |
| `getCuratedFeedsByAuthors` | `poolType, poolName, now, authorIds, limit = 300, minCreatedAt = null` | Array | Unexpired posts from the given authors, ordered by `score / total_like_count / created_at` desc |
| `getCuratedFeedsExcludingAuthors` | `poolType, poolName, now, excludedAuthorIds, limit = 500, minCreatedAt = null` | Array | Same ordering, excluding the given authors |
| `updateFeedContent` | `socialFeedId, userId, message, isPrivate` | Number | Author only: change text and the private flag (stored in `extra_data.private`) |
| `updateFeedChildrenEnabled` | `socialFeedId, enabled` | Number | Toggle child content |
| `getChildFeeds` | `parentId, now = Date.now(), limit = 100` | Array | Unexpired child feeds whose `reply_to` points at the parent (comments excluded), newest first; max 500 |
| `mergeFeedExtraData` | `socialFeedId, patch` | Number | Shallow-merge `patch` into `extra_data`; returns updated rows |
| `getAccumulatedLikesCount` | `poolType, poolName, authorId` | Number | Sum `total_like_count` over normal posts; empty arguments are ignored |

## Parameter rules

- `socialFeedId` looks like `uuid:8-char-hash`. Except `updateFeedState`, `updateFeedCommentsEnabled` and `updateFeedChildrenEnabled` (exact match), all lookups match "exact id OR `uuid` prefix" (`getFeedByIdLike`, `getFeedsByIdsContext`, `getFeedComments`, `getChildFeeds`, `updateFeedContent`, `mergeFeedExtraData`).
- `userId` / `authorId` may carry a `:hash` suffix and are matched with `user_id LIKE 'uuid%'`; an all-zero `authorId` is ignored.
- `reply_to` on comments and child feeds stores the **base UUID** (the `uuid` part of the parent id), not the full hashed id.

## `metadata` of `createSocialFeed`

| Field | Column | Notes |
| --- | --- | --- |
| `levelId` | `level_id` | defaults to `poolName` |
| `authorId` | `author_id` | defaults to `userId` without `:hash` |
| `contentType` | `content_type` | |
| `content` | `content` | |
| `recordingId` | `recording_id` | |
| `childrenEnabled` | `children_enabled` | stored as 0/1 |
| `parentFeed` | `reply_to` | defaults to `extraData.reply_to` |
| `postedTo` | `posted_to` | pen pal recipient |

`tags` and `extraData` are stored as given; `posX / posY / posZ` map to `location_xz_x / location_y / location_xz_z`; both `create_at` and `created_at` get `createdAt`, `expire_at` gets `expireAt`.

## Row fields

A full row from `selectAll()`: `social_feed_id, user_id, pool_type, pool_name, level_id, author_id, content_type, content, recording_id, message, comments_enabled, children_enabled, tags, extra_data, reply_to, posted_to, state, location_xz_x, location_y, location_xz_z, score, total_like_count, total_report_count, total_hide_count, total_super_like_count, total_comment_count, total_reported_comment_count, total_attempt_count, total_succeed_count, is_poisoned, create_at, created_at, expire_at`.

- `create_at` / `expire_at` are **millisecond** timestamps; `created_at` equals `create_at`.
- `state`: `normal` is visible; `deleted` is considered removed.
- `extra_data` is a JSON string; common keys are `private`, `reply_to`, `posted_to`, `read_at`.
- `total_attempt_count` / `total_succeed_count` are maintained by the interaction repository and not zeroed explicitly by `createSocialFeed`.

## Visibility

`getUserFeedsByTarget` and `isFeedVisibleToUser` share one rule: a post is private (owner only) when `extra_data.private` is truthy, or when `pool_type = 'SocialFeedComment'` and `extra_data.private` is missing. `getCuratedFeedsByAuthors` / `getCuratedFeedsExcludingAuthors` only require `state = 'normal'` and unexpired; check `extra_data.private` yourself if needed.

## Example

```js
const feeds = await api.db.socialFeedRepository.getUserFeedsByTarget(
  userId, 'SocialFeedPool', 'public', Date.now(), requesterId
);
const { visible, feed } = await api.db.socialFeedRepository.isFeedVisibleToUser(feedId, requesterId);
await api.db.socialFeedRepository.updateFeedState(feedId, 'deleted');
```

## Related

- Likes / hides / reports / super likes and counters: `socialFeedInteractionRepository`
- Pen pal posts: `socialFeedPenpalRepository`
- Report queries: `reportRepository`
