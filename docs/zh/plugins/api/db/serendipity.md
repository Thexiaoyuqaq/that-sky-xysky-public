# serendipityRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

奇遇匹配记录。通过 `api.db.serendipityRepository` 访问。数据在 `serendipity_matches` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getSerendipityTypes` | `userId` | 数组 | 返回与该玩家相关的奇遇类型（去重），元素 `{ serendipity_type }`；既匹配 `user_id` 也匹配 `matched_user_id` |
| `getSerendipityMatches` | `userId` | 数组 | 返回该玩家主动匹配到的奇遇，按 `matched_at` 倒序；元素 `{ matched_user_id, serendipity_type, matched_at }` |

## 字段说明

`serendipity_matches` 整行列：`id, user_id, matched_user_id, serendipity_type, matched_at`。`getSerendipityMatches` 只返回 `user_id = userId` 方向，反向记录用 `getSerendipityTypes` 查看。
