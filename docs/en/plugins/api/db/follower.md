# followerRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Follow relationships. Access with `api.db.followerRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `addFollower` | `followerId, followedId, nickname?` | Row or `null` | Add a follow; returns the existing row if present |
| `getFollowRecord` | `followerId, followedId` | Row or `null` | The follow record |
| `removeFollower` | `followerId, followedId` | Number | Remove a follow and return affected rows |
| `getFollowedIds` | `followerId` | Array | IDs the player follows |
| `getFollowerCount` | `userId` | Number | Follower count |
| `isFollowing` | `followerId, followedId` | `boolean` | Whether the follow exists |

A `:` suffix on IDs is stripped before use.
