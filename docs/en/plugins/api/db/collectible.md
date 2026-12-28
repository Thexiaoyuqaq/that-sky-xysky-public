# collectibleRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Collectibles. Access with `api.db.collectibleRepository`. Data in `collectibles`, one row per player and collectible.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCollectibles` | `userId` | Array | All collectibles: `{ collectible_id, used, carrying, level, permanent_level }` |
| `addCollectible` | `userId, collectibleId, level = 2, permanentLevel = 1` | Nothing | Insert only when missing (`used = carrying = 0`) |
| `upsertCollectible` | `userId, collectibleId, used, carrying, level, permanentLevel` | Nothing | Insert or update by `(user_id, collectible_id)` |
| `getCollectible` | `userId, collectibleId` | Row or `null` | Full row |
| `collectibleExists` | `userId, collectibleId` | `boolean` | Whether it exists |
| `incrementCollectibleLevel` | `userId, collectibleId` | Nothing | `permanent_level` + 1 and refresh `updated_at` |
| `updateCollectibleStatus` | `userId, collectibleId, updates` | Nothing | Update any given columns and refresh `updated_at` |
| `setCollectibleAckUsed` | `userId, collectibleName, used` | Nothing | Set `used` and refresh `updated_at` (`collectibleName` is the `collectible_id`) |
| `deleteCollectible` | `userId, collectibleId` | Number | Delete and return deleted rows |
| `getCollectiblesPaginated` | `userId, collectibleIds, limit, offset` | Array | Paged by `collected_at` desc; returns `{ collectible_id, used, level, permanent_level }`; empty `collectibleIds` returns `[]`, `null` means no filter |
| `countCollectibles` | `userId, collectibleIds` | Number | Count; empty `collectibleIds` returns `0` |
| `getAllCollectibleIds` | `userId` | Array | `[{ collectible_id }]` |
| `setPermanentLevel` | `userId, collectibleId, permanentLevel, updatedAt` | Execution result | Set permanent level and `updatedAt` (pass Unix seconds yourself) |

Full `collectibles` columns: `id, user_id, collectible_id, collected_at, used, carrying, level, permanent_level, updated_at`.
