# followerRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

关注关系。通过 `api.db.followerRepository` 访问。数据在 `followers` 表：`(follower_id, followed_id)` 一行，`follower_id` 关注 `followed_id`。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `addFollower` | `followerId, followedId, nickname = null` | 行或 `null` | 添加关注；已存在时直接返回原记录；任一 ID 为空返回 `null` |
| `getFollowRecord` | `followerId, followedId` | 行或 `null` | 返回关注记录 `{ follower_id, followed_id, nickname, created_at, updated_at }` |
| `removeFollower` | `followerId, followedId` | 数字 | 取消关注，返回删除行数 |
| `getFollowedIds` | `followerId` | 数组 | 返回被关注者的 `followed_id` 列表（原始大小写） |
| `getFollowedCreators` | `followerId` | 数组 | 返回关注列表给客户端用：`[{ creator, nickname, last_modified }]`；`nickname` 优先取关注备注，其次 `users.username`；`last_modified` 为 `updated_at` 或 `created_at` 的 Unix 秒 |
| `getFollowerCount` | `userId` | 数字 | 返回粉丝数（`followed_id = userId`） |
| `countFollowed` | `followerId` | 数字 | 返回该用户关注了多少人 |
| `isFollowing` | `followerId, followedId` | `boolean` | 是否已关注 |
| `setFollowNickname` | `followerId, followedId, nickname` | 行或 `null` | 修改关注备注并刷新 `updated_at`；记录不存在返回 `null` |

## 说明

- ID 里的 `:` 后缀（如 `uuid:hash`）会被截掉，只保留前面的 UUID 部分；所有方法的比较都使用归一化后的 ID。
- 旧文档缺少 `countFollowed`、`getFollowedCreators`、`setFollowNickname`，这里已补齐。

## 示例

```js
const follower = api.db.followerRepository;
await follower.addFollower(userId, creatorId, '最爱作者');
const creators = await follower.getFollowedCreators(userId);
const n = await follower.countFollowed(userId);
```
