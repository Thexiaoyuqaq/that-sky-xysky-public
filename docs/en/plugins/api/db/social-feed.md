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
