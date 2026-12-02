# followerRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

关注关系。通过 `api.db.followerRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `addFollower` | `followerId, followedId, nickname?` | 行或 `null` | 添加关注；已存在时直接返回原记录 |
| `getFollowRecord` | `followerId, followedId` | 行或 `null` | 返回关注记录 |
| `removeFollower` | `followerId, followedId` | 数字 | 取消关注，返回删除行数 |
| `getFollowedIds` | `followerId` | 数组 | 返回被关注者的 ID 列表 |
| `getFollowerCount` | `userId` | 数字 | 返回粉丝数 |
| `isFollowing` | `followerId, followedId` | `boolean` | 是否已关注 |

ID 里的 `:` 后缀会被截掉，只保留前面的部分。
