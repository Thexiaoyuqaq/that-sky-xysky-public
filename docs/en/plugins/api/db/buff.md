# buffRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Player buffs. Access with `api.db.buffRepository`. Data in `player_buffs`; the identity is `(user_id, buff_id)`, one row per buff.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `removePlayerBuff` | `userId, buffId, giverUserId` | Nothing | Delete the row matching user, buff and giver |
| `getActiveBuffsWithGiver` | `userId` | Array | Buffs with `active_until > now`: `{ buff_id, giver_user_id, active_until, cooldown_until }` |
| `getBuffByUserAndBuffId` | `userId, buffId` | Row or `null` | First row ordered by `cooldown_until` desc; same fields |
| `upsertPlayerBuff` | `userId, buffId, giverUserId, activeUntil, cooldownUntil` | Nothing | Keep one row per buff: update the oldest row and delete duplicates, or insert; `created_at` is reset to now |

- `activeUntil` / `cooldownUntil` are Unix seconds.
- Expired rows with a running `cooldown_until` are kept to carry the cooldown; `getBuffByUserAndBuffId` returns them.
- `getPlayerBuffs` from older docs was removed (the table has no `expires_at` column); use `getActiveBuffsWithGiver` for active buffs.
