# socialFeedRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Social feed posts, likes, comments, hides, reports and super likes. Access with `api.db.socialFeedRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createSocialFeed` | `socialFeedId, userId, poolType, poolName, message, commentsEnabled, tags, extraData, posX, posY, posZ, createdAt, expireAt, metadata = {}` | Nothing | Create a post |
| `incrementFeedCommentCount` | `replyTo` | Nothing | Add 1 to the comment count |
| `getUserFeeds` | `userId, poolType, poolName, now` | Array | Posts by the player |
| `getUserFeedsByTarget` | `targetUserId, poolType, poolName, now, requesterUserId?` | Array | Posts by a target user, from the requester's view |
| `isFeedVisibleToUser` | `socialFeedId, requesterUserId` | `boolean` | Whether the post is visible to the requester |
| `getFeedsByIds` | `socialFeedIds` | Array | Batch lookup by ID |
| `getFeedsByIdsContext` | `socialFeedIds, authorId?, sharerId?` | Array | Batch lookup with author/sharer context |
| `getFeedByIdLike` | `socialFeedId, authorId` | Row or `null` | Lookup by ID and author |
| `getFeedLike` | `socialFeedId, userId` | Row or `null` | A like row |
| `getLikedFeedIds` | `userId, feedIds` | Array | Which of the posts the user liked |
| `deleteFeedLike` | `socialFeedId, userId` | Nothing | Remove a like |
| `insertFeedLike` | `socialFeedId, userId, createdAt` | Nothing | Insert a like |
| `insertFeedHide` | `socialFeedId, userId, createdAt?` | Nothing | Insert a hide |
| `insertFeedReport` | `socialFeedId, userId, authorId?, createdAt?` | Nothing | Insert a report |
| `insertSuperLike` | `userId, socialFeedId, broadcastId, eventId, createdAt?` | Nothing | Insert a super like |
| `incrementFeedLikeCount` | `socialFeedId, delta = 1` | Nothing | Adjust the like count |
| `updateFeedState` | `socialFeedId, state` | Nothing | Update post state |
| `retirePreviousComments` | `parentId, userId, keepSocialFeedId?` | Nothing | Retire old comments, keeping one |
| `getFeedComments` | `replyTo` | Array | Comments on a post |
| `updateFeedCommentsEnabled` | `socialFeedId, enabled` | Nothing | Toggle comments |
| `reconcileFeedExpirations` | `lifetimeMs` | Nothing | Clean up expired posts |
| `getCuratedFeeds` | `poolType, poolName, now, limit, minCreatedAt?` | Array | Curated feed |
| `getCuratedFeedsByAuthors` | `poolType, poolName, now, authorIds, limit = 300, minCreatedAt?` | Array | Curated feed limited to authors |
| `getCuratedFeedsExcludingAuthors` | `poolType, poolName, now, excludedAuthorIds, limit = 500, minCreatedAt?` | Array | Curated feed excluding authors |
| `getCuratedFeedsCount` | `poolType, poolName, now, minCreatedAt?` | Number | Curated feed count |
| `updateFeedContent` | `socialFeedId, userId, message, isPrivate` | Nothing | Update post content |
| `updateFeedChildrenEnabled` | `socialFeedId, enabled` | Nothing | Toggle child content |
| `getFeedHide` | `socialFeedId, userId` | Row or `null` | A hide row |
| `deleteFeedHide` | `socialFeedId, userId` | Nothing | Remove a hide |
| `incrementFeedHideCount` | `socialFeedId, delta = 1` | Nothing | Adjust the hide count |
| `getFeedReport` | `socialFeedId, userId` | Row or `null` | A report row |
| `incrementFeedReportCount` | `socialFeedId, delta = 1` | Nothing | Adjust the report count |
| `incrementFeedAttemptCount` | `socialFeedId, delta = 1` | Nothing | Adjust the attempt count |
| `incrementFeedSucceedCount` | `socialFeedId, delta = 1` | Nothing | Adjust the success count |
| `incrementFeedSuperLikeCount` | `socialFeedId, delta = 1` | Nothing | Adjust the super like count |
| `getSuperLike` | `userId, socialFeedId, broadcastId, eventId` | Row or `null` | A super like |
| `deleteSuperLike` | `userId, socialFeedId, broadcastId, eventId` | Nothing | Remove a super like |
| `getAccumulatedLikesCount` | `poolType, poolName, authorId` | Number | Accumulated likes |
| `hasSuperLikeBroadcaster` | `userId, broadcastId, eventId` | `boolean` | Whether a super like broadcast exists |
| `getHiddenFeedIds` | `userId, feedIds` | Array | Which posts the user hid |
| `mergeFeedExtraData` | `socialFeedId, patch` | Nothing | Merge extra data into a post |
| `markPenpalRead` | `penpalId, viewerId` | Nothing | Mark a pen pal post read |
| `deletePenpalFeed` | `penpalId, viewerId` | Nothing | Delete a pen pal post |
| `insertPenpalReport` | `penpalId, userId, createdAt?` | Nothing | Record a pen pal post report |
| `getPenpalFeeds` | `userId, friendIds, now` | Array | Inbox: pen pal posts addressed to `userId`, limited to `friendIds` senders when non-empty; only the newest post per sender, newest first |
| `getPenpalsByAuthor` | `userId, authorId, now` | Array | Pen pal posts by one author addressed to `userId` (or unaddressed) |
| `hasReceivedPenpal` | `viewerId, friendId, now` | `boolean` | Whether `friendId`'s inbox has any live (not deleted/expired) pen pal post, from any sender |
| `getPenpalFeedBySenderReceiver` | `senderId, receiverId, now` | Row or `null` | Directional lookup: `sender → receiver` first, then the reverse direction |
| `getPenpalFeedBySender` | `senderId, receiverId, now` | Row or `null` | Only the `sender → receiver` direction |
| `retirePreviousPenpals` | `userId, receiverId` | Number | Mark the sender's older pen pal posts to this recipient as `deleted`; returns affected rows |
| `getChildFeeds` | `parentId, now, limit = 100` | Array | Child feeds of a post |

Pen pal lookups accept dashed and unhyphenated UUID spellings (`user_id` values with a `:hash` suffix also match).

## Pen pal behaviour

- Pen pal posts (`pool_type = "SocialFeedPenpal"`) live in `social_feeds`; the recipient is stored in the `posted_to` column (mirrored in `extra_data.posted_to`).
- `get_penpals` returns the inbox (messages addressed to the viewer), with only the newest message per sender; `get_penpal_by_sender_receiver` strictly follows the requested `sender_id → receiver_id` direction with no reverse fallback.
- `get_penpal_status`'s `received_from_others` means **whether `friend_id`'s inbox contains any message at all** (`posted_to = friend_id`, any sender); it returns to `false` once every message is deleted or expired.
- When `create` receives `SocialFeedPenpal`, only the newest message per sender → recipient pair is kept; older rows are marked `deleted`.
