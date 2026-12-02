# playerStatusRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Online status and current level. Access with `api.db.playerStatusRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `upsertPlayerStatus` | `userId, isOnline, joinable` | Nothing | Insert or update status |
| `resetOnlineAlert` | `userId` | Nothing | Reset the online alert |
| `claimOnlineAlert` | `userId` | Nothing | Claim the online alert |
| `initPlayerStatus` | `userId` | Nothing | Initialize the status row |
| `markAllPlayersOffline` | — | Nothing | Mark every player offline |
| `updatePlayerLevel` | `userId, levelId` | Nothing | Update the current level |
| `getPlayerLevel` | `userId` | Level ID or `null` | Current level |
| `getPlayerStatus` | `userId` | Row or `null` | Full status row |
