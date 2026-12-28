# followerRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Follow relationships. Access with `api.db.followerRepository`. Data in `followers`: one row per `(follower_id, followed_id)`; `follower_id` follows `followed_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `addFollower` | `followerId, followedId, nickname = null` | Row or `null` | Add a follow; returns the existing row when already present; `null` when an id is empty |
| `getFollowRecord` | `followerId, followedId` | Row or `null` | Follow row `{ follower_id, followed_id, nickname, created_at, updated_at }` |
| `removeFollower` | `followerId, followedId` | Number | Unfollow; returns deleted rows |
| `getFollowedIds` | `followerId` | Array | Followed `followed_id` list (original case) |
| `getFollowedCreators` | `followerId` | Array | Follow list for the client: `[{ creator, nickname, last_modified }]`; `nickname` prefers the follow nickname, then `users.username`; `last_modified` is `updated_at` or `created_at` in Unix seconds |
| `getFollowerCount` | `userId` | Number | Follower count (`followed_id = userId`) |
| `countFollowed` | `followerId` | Number | How many users this user follows |
| `isFollowing` | `followerId, followedId` | `boolean` | Whether the user already follows |
| `setFollowNickname` | `followerId, followedId, nickname` | Row or `null` | Change the follow nickname and refresh `updated_at`; `null` when the row is missing |

## Notes

- A `:` suffix (e.g. `uuid:hash`) is stripped from ids; all comparisons use the normalized id.
- Older docs missed `countFollowed`, `getFollowedCreators` and `setFollowNickname`; they are included here.

## Example

```js
const follower = api.db.followerRepository;
await follower.addFollower(userId, creatorId, 'favorite creator');
const creators = await follower.getFollowedCreators(userId);
const n = await follower.countFollowed(userId);
```
