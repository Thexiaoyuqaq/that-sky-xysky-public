# socialFeedInteractionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Interaction records and counters for social feed posts: likes, hides, reports and super likes. Access with `api.db.socialFeedInteractionRepository`.

The posts themselves (create, query, state, comments) are in [socialFeedRepository](social-feed.md).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getFeedLike` | `socialFeedId, userId` | Row or `null` | Whether the user liked the post; returns `{ id }` |
| `getLikedFeedIds` | `userId, feedIds` | `Map` | Batch lookup of liked posts; key `social_feed_id`, value like time `created_at` |
| `deleteFeedLike` | `socialFeedId, userId` | Number | Delete the like record; returns deleted rows |
| `insertFeedLike` | `socialFeedId, userId, createdAt` | Nothing | Write a like |
| `incrementFeedLikeCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_like_count` and `score` together, never below 0 |
| `getFeedHide` | `socialFeedId, userId` | Row or `null` | Hide record (`{ id }`) |
| `insertFeedHide` | `socialFeedId, userId, createdAt = now (sec)` | Nothing | Write a hide; one row per user + post |
| `deleteFeedHide` | `socialFeedId, userId` | Number | Delete the hide; returns deleted rows |
| `incrementFeedHideCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_hide_count`, never below 0 |
| `getHiddenFeedIds` | `userId, feedIds` | `Set` | IDs among `feedIds` hidden by the user |
| `getFeedReport` | `socialFeedId, userId` | Row or `null` | Report record (`{ id }`) |
| `insertFeedReport` | `socialFeedId, userId, authorId = null, createdAt = now (sec)` | Nothing | Write a report; one row per user + post |
| `incrementFeedReportCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_report_count`, never below 0 |
| `incrementFeedAttemptCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_attempt_count`, never below 0 |
| `incrementFeedSucceedCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_succeed_count`, never below 0 |
| `incrementFeedSuperLikeCount` | `socialFeedId, delta = 1` | Nothing | Adjusts `total_super_like_count`, never below 0 |
| `getSuperLike` | `userId, socialFeedId, broadcastId, eventId` | Row or `null` | Super like record (`{ id }`) |
| `insertSuperLike` | `userId, socialFeedId, broadcastId, eventId, createdAt = now (sec)` | Nothing | Write a super like |
| `deleteSuperLike` | `userId, socialFeedId, broadcastId, eventId` | Number | Delete the super like; returns deleted rows |
| `hasSuperLikeBroadcaster` | `userId, broadcastId, eventId` | `boolean` | Whether the user super-liked a broadcast (ignores `social_feed_id`) |

## Matching rules

- `userId` may carry a `:hash` suffix; lookups match with `user_id LIKE 'uuid%'`, so all forms of the same user hit the same row.
- `insertFeedHide`, `insertFeedReport` and `insertSuperLike` use insert-ignore: a duplicate key does not overwrite.
- `socialFeedId` in the detail tables is matched **exactly**; super-like `socialFeedId` and `broadcastId` are stored as strings and `eventId` as an integer.
- Counter methods do nothing when `delta` is 0 / not a number or `socialFeedId` is empty; both positive and negative deltas clamp at 0 (`score` only moves in `incrementFeedLikeCount`).

## Tables

| Table | Columns |
| --- | --- |
| `social_feed_likes` | `id, social_feed_id, user_id, created_at` |
| `social_feed_hides` | `id, social_feed_id, user_id, created_at` |
| `social_feed_reports` | `id, social_feed_id, user_id, author_id, created_at` |
| `social_feed_super_likes` | `id, user_id, social_feed_id, broadcast_id, event_id, created_at` |

`created_at` is Unix seconds; `social_feed_reports.author_id` is the reported post's author (nullable) and is used by the admin report listing.

## Example

```js
const likes = api.db.socialFeedInteractionRepository;
const likedMap = await likes.getLikedFeedIds(userId, feedIds); // Map<feedId, likedAt>
if (!likedMap.has(feedId)) {
  await likes.insertFeedLike(feedId, userId, Math.floor(Date.now() / 1000));
  await likes.incrementFeedLikeCount(feedId, 1);
}
```
