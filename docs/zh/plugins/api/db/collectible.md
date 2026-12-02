# collectibleRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

收集品。通过 `api.db.collectibleRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCollectibles` | `userId` | 数组 | 返回收集品列表（`collectible_id`、`used`、`carrying`、`level`、`permanent_level`） |
| `addCollectible` | `userId, collectibleId, level = 2, permanentLevel = 1` | 无 | 不存在才插入 |
| `upsertCollectible` | `userId, collectibleId, used, carrying, level, permanentLevel` | 无 | 插入或更新收集品状态 |
| `getCollectible` | `userId, collectibleId` | 行或 `null` | 返回整行 |
| `collectibleExists` | `userId, collectibleId` | `boolean` | 是否存在 |
| `incrementCollectibleLevel` | `userId, collectibleId` | 无 | `permanent_level` 加 1 |
| `updateCollectibleStatus` | `userId, collectibleId, updates` | 无 | 更新传入字段并刷新 `updated_at` |
| `setCollectibleAckUsed` | `userId, collectibleName, used` | 无 | 设置 `used` 并刷新时间 |
| `deleteCollectible` | `userId, collectibleId` | 数字 | 删除并返回删除行数 |
| `getCollectiblesPaginated` | `userId, collectibleIds, limit, offset` | 数组 | 按收集时间倒序分页；`collectibleIds` 可过滤，空数组直接返回 `[]` |
| `countCollectibles` | `userId, collectibleIds` | 数字 | 返回数量 |
| `getAllCollectibleIds` | `userId` | 数组 | 返回 `[{ collectible_id }]` |
| `setPermanentLevel` | `userId, collectibleId, permanentLevel, updatedAt` | 执行结果 | 设置永久等级和更新时间 |
