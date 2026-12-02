# buffRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家 Buff。通过 `api.db.buffRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPlayerBuffs` | `userId` | 数组 | 返回未过期的 Buff（`buff_id`、`expires_at`、`created_at`） |
| `removePlayerBuff` | `userId, buffId, giverUserId` | 无 | 删除指定玩家、Buff 和来源的记录 |
| `getActiveBuffsWithGiver` | `userId` | 数组 | 返回 `active_until` 未过期的 Buff 和来源 |
| `getBuffByUserAndBuffId` | `userId, buffId` | 行或 `null` | 按 `cooldown_until` 倒序取一条 |
| `upsertPlayerBuff` | `userId, buffId, giverUserId, activeUntil, cooldownUntil` | 无 | 同一 Buff 只保留一条：有则更新第一条并删除重复，没有则插入 |
