# collectibleRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

收集品。通过 `api.db.collectibleRepository` 访问。数据在 `collectibles` 表，每个玩家的每个收集品一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCollectibles` | `userId` | 数组 | 全部收集品：`{ collectible_id, used, carrying, level, permanent_level }` |
| `addCollectible` | `userId, collectibleId, level = 2, permanentLevel = 1` | 无 | 不存在才插入（`used = carrying = 0`） |
| `upsertCollectible` | `userId, collectibleId, used, carrying, level, permanentLevel` | 无 | 按 `(user_id, collectible_id)` 插入或更新 |
| `getCollectible` | `userId, collectibleId` | 行或 `null` | 返回整行 |
| `collectibleExists` | `userId, collectibleId` | `boolean` | 是否存在 |
| `incrementCollectibleLevel` | `userId, collectibleId` | 无 | `permanent_level` 加 1 并刷新 `updated_at` |
| `updateCollectibleStatus` | `userId, collectibleId, updates` | 无 | 更新传入的任意列并刷新 `updated_at` |
| `setCollectibleAckUsed` | `userId, collectibleName, used` | 无 | 设置 `used` 并刷新 `updated_at`（参数名 `collectibleName` 即 `collectible_id`） |
| `deleteCollectible` | `userId, collectibleId` | 数字 | 删除并返回删除行数 |
| `getCollectiblesPaginated` | `userId, collectibleIds, limit, offset` | 数组 | 按 `collected_at` 倒序分页；返回 `{ collectible_id, used, level, permanent_level }`；`collectibleIds` 为空数组返回 `[]`，传 `null` 不筛选 |
| `countCollectibles` | `userId, collectibleIds` | 数字 | 统计数量；`collectibleIds` 为空数组返回 `0` |
| `getAllCollectibleIds` | `userId` | 数组 | 返回 `[{ collectible_id }]` |
| `setPermanentLevel` | `userId, collectibleId, permanentLevel, updatedAt` | 执行结果 | 设置永久等级和更新时间；`updatedAt` 需自行传 Unix 秒 |

`collectibles` 整行列：`id, user_id, collectible_id, collected_at, used, carrying, level, permanent_level, updated_at`。
