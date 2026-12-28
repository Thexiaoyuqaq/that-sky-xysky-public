# buffRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家 Buff。通过 `api.db.buffRepository` 访问。数据在 `player_buffs` 表，身份是 `(user_id, buff_id)`，每个 Buff 只保留一条。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `removePlayerBuff` | `userId, buffId, giverUserId` | 无 | 删除指定玩家、Buff 和来源的记录 |
| `getActiveBuffsWithGiver` | `userId` | 数组 | 返回 `active_until > 当前秒` 的 Buff，字段 `{ buff_id, giver_user_id, active_until, cooldown_until }` |
| `getBuffByUserAndBuffId` | `userId, buffId` | 行或 `null` | 按 `cooldown_until` 倒序取第一条；字段同上 |
| `upsertPlayerBuff` | `userId, buffId, giverUserId, activeUntil, cooldownUntil` | 无 | 同一 Buff 只保留一条：有则更新最早一条并删除其余重复行，没有则插入；`created_at` 重置为当前时间 |

- `activeUntil` / `cooldownUntil` 是 Unix 秒。
- 已过期但 `cooldown_until` 仍在的行会保留，用于承载冷却；`getBuffByUserAndBuffId` 可以取到它。
- 旧文档里的 `getPlayerBuffs` 已删除（表里没有 `expires_at` 列）；取活跃 Buff 请用 `getActiveBuffsWithGiver`。
