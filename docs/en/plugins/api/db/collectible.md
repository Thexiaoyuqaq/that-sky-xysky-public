# collectibleRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Collectibles. Access with `api.db.collectibleRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCollectibles` | `userId` | Array | Collectible list (`collectible_id`, `used`, `carrying`, `level`, `permanent_level`) |
| `addCollectible` | `userId, collectibleId, level = 2, permanentLevel = 1` | Nothing | Insert only if missing |
| `upsertCollectible` | `userId, collectibleId, used, carrying, level, permanentLevel` | Nothing | Insert or update state |
| `getCollectible` | `userId, collectibleId` | Row or `null` | Full row |
| `collectibleExists` | `userId, collectibleId` | `boolean` | Whether it exists |
| `incrementCollectibleLevel` | `userId, collectibleId` | Nothing | Add 1 to `permanent_level` |
| `updateCollectibleStatus` | `userId, collectibleId, updates` | Nothing | Update fields and refresh `updated_at` |
| `setCollectibleAckUsed` | `userId, collectibleName, used` | Nothing | Set `used` and refresh the timestamp |
| `deleteCollectible` | `userId, collectibleId` | Number | Delete and return the affected row count |
| `getCollectiblesPaginated` | `userId, collectibleIds, limit, offset` | Array | Page by collection time, newest first; an empty ID array returns `[]` |
| `countCollectibles` | `userId, collectibleIds` | Number | Count |
| `getAllCollectibleIds` | `userId` | Array | Returns `[{ collectible_id }]` |
| `setPermanentLevel` | `userId, collectibleId, permanentLevel, updatedAt` | Result | Set permanent level and update time |
