# itemUnlockRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Item unlocks. Access with `api.db.itemUnlockRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getItemUnlocks` | `userId` | Array | All item unlock rows |
| `getItemUnlockCount` | `userId` | Number | Unlock count |
| `addItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Nothing | Add an unlock; ignored if present |
| `ensureItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Nothing | Insert only if missing |
| `incrementItemUnlockUpgradeCount` | `userId, unlockId, amount = 1` | Nothing | Add to the upgrade count |
| `hasItemUnlock` | `userId, unlockId` | `boolean` | Whether unlocked |
| `getItemUnlockIds` | `userId` | Array | Unlocked IDs |
| `getItemUnlock` | `userId, unlockId` | Row or `null` | One unlock row |
| `updateItemUnlockDyes` | `userId, unlockId, dyes` | Nothing | Update dye data |
| `updateItemUnlockDyeSlotCount` | `userId, unlockId, dyeSlotCount` | Nothing | Update the item's dye slot count (default 2, upgradeable to 3/4) |
| `ackItemUnlock` | `userId, unlockId` | Nothing | Mark as acknowledged |
| `deleteItemUnlock` | `userId, unlockId` | Nothing | Delete the unlock |
| `updateItemUnlockFields` | `userId, unlockId, updates` | Nothing | Update the given fields |
| `getItemUnlocksPaginated` | `userId, limit, offset` | Array | Page through unlocks |
| `getAllUnlockIds` | `userId` | Array | All unlocked IDs |
| `syncEmoteUnlockLevels` | `userId, emoteName, oldLevel, newLevel, timestamp` | Nothing | Sync emote unlock levels |
| `getUnlocks` | `userId` | Array | Alias of `getItemUnlocks` |
| `getUnlockCount` | `userId` | Number | Alias of `getItemUnlockCount` |
| `addUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Nothing | Alias of `addItemUnlock` |
| `hasUnlock` | `userId, unlockId` | `boolean` | Alias of `hasItemUnlock` |
| `getUnlockIds` | `userId` | Array | Alias of `getItemUnlockIds` |
