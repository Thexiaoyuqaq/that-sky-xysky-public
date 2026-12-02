# buffRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Player buffs. Access with `api.db.buffRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPlayerBuffs` | `userId` | Array | Unexpired buffs (`buff_id`, `expires_at`, `created_at`) |
| `removePlayerBuff` | `userId, buffId, giverUserId` | Nothing | Delete a buff for a specific giver |
| `getActiveBuffsWithGiver` | `userId` | Array | Buffs whose `active_until` has not passed, with giver |
| `getBuffByUserAndBuffId` | `userId, buffId` | Row or `null` | One buff, ordered by `cooldown_until` descending |
| `upsertPlayerBuff` | `userId, buffId, giverUserId, activeUntil, cooldownUntil` | Nothing | Keeps one row per buff: update the first and delete duplicates, or insert |
