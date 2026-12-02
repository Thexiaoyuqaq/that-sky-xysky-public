# worldUnlockRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

World unlocks. Access with `api.db.worldUnlockRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getWorldUnlocks` | `userId` | Array | All world unlocks |
| `getWorldUnlockCount` | `userId` | Number | Count |
| `addWorldUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Nothing | Add an unlock; ignored if present |
| `hasWorldUnlock` | `userId, unlockId` | `boolean` | Whether unlocked |
| `getWorldUnlockIds` | `userId` | Array | Unlocked IDs |
| `getWorldUnlock` | `userId, unlockId` | Row or `null` | One record |
| `deleteWorldUnlock` | `userId, unlockId` | Nothing | Delete the unlock |
| `addWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | Nothing | Add a full record |
| `ensureWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | Nothing | Insert only if missing |
