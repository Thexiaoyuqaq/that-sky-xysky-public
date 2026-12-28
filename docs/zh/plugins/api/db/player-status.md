# playerStatusRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

在线状态与所在地图。通过 `api.db.playerStatusRepository` 访问。数据在 `player_status` 表，每个用户一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `upsertPlayerStatus` | `userId, isOnline, joinable` | 无 | 插入或更新状态：`is_online`、`joinable` 转成 0/1，`last_seen` 写当前 Unix 秒 |
| `resetOnlineAlert` | `userId` | 无 | 先确保行存在，再把 `online_alert_sent` 置 0 |
| `claimOnlineAlert` | `userId` | `boolean` | 先确保行存在，把 `online_alert_sent` 从 0 改为 1；返回是否抢到（已为 1 时返回 `false`） |
| `initPlayerStatus` | `userId` | 无 | 不存在才插入一行空状态（只写 `user_id`） |
| `markAllPlayersOffline` | — | 无 | 把所有玩家标记为离线（`is_online = 0`、`joinable = 1`、刷新 `last_seen`） |
| `updatePlayerLevel` | `userId, levelId` | 无 | 先确保行存在，再更新 `level_id` 和 `last_seen` |
| `getPlayerLevel` | `userId` | 地图 ID 或 `null` | 先确保行存在，再读取 `level_id`（没有则为 `null`） |
| `getPlayerStatus` | `userId` | 行或 `null` | 返回状态整行（不会自动建行） |

## 字段说明

`player_status` 整行列：`user_id, is_online, last_seen, joinable, level_id, online_alert_sent`。

- `last_seen` 是 Unix 秒；好友仓库的 `isOnline` 以「`is_online = 1` 且 `last_seen` 在 5 分钟内」为准。
- `online_alert_sent` 用于避免重复弹好友上线提醒。

## 示例

```js
const status = api.db.playerStatusRepository;
await status.upsertPlayerStatus(userId, true, true);
await status.updatePlayerLevel(userId, 7);
const level = await status.getPlayerLevel(userId);
```
