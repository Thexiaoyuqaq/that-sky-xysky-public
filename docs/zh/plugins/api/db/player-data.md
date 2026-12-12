# playerDataRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家存档、外观和检查点。通过 `api.db.playerDataRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getUserdata` | `userId` | 行或 `null` | 返回玩家存档 |
| `upsertUserdata` | `userId, time, version, data` | 无 | 插入或更新存档 |
| `saveUserdataIfNewer` | `userId, time, version, data` | 布尔或结果 | 只有时间更新时才写入 |
| `getOutfit` | `userId` | 行或 `null` | 返回外观 |
| `getOutfitsByUserIds` | `userIds` | `Map` | 批量查询外观，键为 `user_id`，值为 `outfit_data`（好友雕像等一次要查多人的场景用） |
| `upsertOutfit` | `userId, outfitData` | 无 | 插入或更新外观 |
| `getCheckpoints` | `userId` | 数组 | 返回全部检查点 |
| `upsertCheckpoint` | `userId, levelId, levelHash, bstId, states, isFurthest, arcOrder` | 无 | 插入或更新检查点 |
| `getCheckpointCount` | `userId` | 数字 | 返回检查点数量 |
