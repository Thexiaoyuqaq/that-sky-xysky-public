# playerStatusRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

在线状态和所在地图。通过 `api.db.playerStatusRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `upsertPlayerStatus` | `userId, isOnline, joinable` | 无 | 插入或更新在线状态 |
| `resetOnlineAlert` | `userId` | 无 | 重置上线提醒 |
| `claimOnlineAlert` | `userId` | 无 | 领取上线提醒 |
| `initPlayerStatus` | `userId` | 无 | 初始化状态记录 |
| `markAllPlayersOffline` | — | 无 | 把所有玩家标记为离线 |
| `updatePlayerLevel` | `userId, levelId` | 无 | 更新玩家所在地图 |
| `getPlayerLevel` | `userId` | 地图 ID 或 `null` | 返回玩家所在地图 |
| `getPlayerStatus` | `userId` | 行或 `null` | 返回状态整行 |
