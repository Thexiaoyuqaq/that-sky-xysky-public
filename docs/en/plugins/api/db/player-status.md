# playerStatusRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Online status and current level. Access with `api.db.playerStatusRepository`. Data in `player_status`, one row per user.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `upsertPlayerStatus` | `userId, isOnline, joinable` | Nothing | Insert or update: `is_online` and `joinable` become 0/1, `last_seen` is now (Unix seconds) |
| `resetOnlineAlert` | `userId` | Nothing | Ensure the row exists, then set `online_alert_sent = 0` |
| `claimOnlineAlert` | `userId` | `boolean` | Ensure the row exists, then move `online_alert_sent` from 0 to 1; `false` if already 1 |
| `initPlayerStatus` | `userId` | Nothing | Insert an empty status row when missing (only `user_id`) |
| `markAllPlayersOffline` | — | Nothing | Mark every player offline (`is_online = 0`, `joinable = 1`, refresh `last_seen`) |
| `updatePlayerLevel` | `userId, levelId` | Nothing | Ensure the row exists, then update `level_id` and `last_seen` |
| `getPlayerLevel` | `userId` | Level ID or `null` | Ensure the row exists, then read `level_id` |
| `getPlayerStatus` | `userId` | Row or `null` | Full row (does not create a row) |

## Fields

Full `player_status` columns: `user_id, is_online, last_seen, joinable, level_id, online_alert_sent`.

- `last_seen` is Unix seconds; the friend repository's `isOnline` requires `is_online = 1` and `last_seen` within 5 minutes.
- `online_alert_sent` prevents duplicate friend-online popups.

## Example

```js
const status = api.db.playerStatusRepository;
await status.upsertPlayerStatus(userId, true, true);
await status.updatePlayerLevel(userId, 7);
const level = await status.getPlayerLevel(userId);
```
