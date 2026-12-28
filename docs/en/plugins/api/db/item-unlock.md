# itemUnlockRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Item unlocks (including dye and upgrades). Access with `api.db.itemUnlockRepository`. Data in `item_unlocks`, one row per player and `unlock_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getItemUnlocks` | `userId` | Array | All unlocks, newest first by `unlocked_at`; fields `unlock_id, unlock_type, source, ack, dyes, dye_slot_count, upgrade_count, unlocked_at` |
| `getItemUnlockCount` | `userId` | Number | Unlock count |
| `addItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Result | Insert-ignore; returns the insert result (undefined / 0 rows on duplicate) |
| `ensureItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | Row or `null` | Ensure the unlock exists (insert when missing) and return the latest full row |
| `incrementItemUnlockUpgradeCount` | `userId, unlockId, amount = 1` | Row or `null` | Add to `upgrade_count`, set `ack = 0` and refresh `unlocked_at`; returns the latest row |
| `hasItemUnlock` | `userId, unlockId` | `boolean` | Whether unlocked |
| `getItemUnlockIds` | `userId` | Array | Unlock id strings |
| `getItemUnlock` | `userId, unlockId` | Row or `null` | One full row |
| `updateItemUnlockDyes` | `userId, unlockId, dyes` | Nothing | Store the array as JSON in `dyes` and set `ack = 1` |
| `updateItemUnlockDyeSlotCount` | `userId, unlockId, dyeSlotCount` | Nothing | Set the dye slot count (min 1; below 1 / invalid becomes 1) and set `ack = 1` |
| `ackItemUnlock` | `userId, unlockId` | Nothing | Set `ack = 1` and refresh `unlocked_at` |
| `deleteItemUnlock` | `userId, unlockId` | Number | Delete and return deleted rows |
| `updateItemUnlockFields` | `userId, unlockId, updates` | Number | Update any given columns; returns updated rows |
| `getItemUnlocksPaginated` | `userId, limit, offset` | Array | Paged by `unlocked_at` desc; fields `unlock_id, unlock_type, source, ack, unlocked_at`; `limit` default 20, `offset` default 0 |
| `getAllUnlockIds` | `userId` | Array | `[{ unlock_id }]` |

## Fields

Full `item_unlocks` columns: `id, user_id, unlock_id, unlock_type, source, ack, dyes, dye_slot_count, upgrade_count, unlocked_at`.

- `dyes` is a JSON array string (e.g. `["(yellow_none,none)"]`).
- `dye_slot_count` is the number of slots (default 2), not `dyes.length`.
- `ack = 0` makes the client show the "new unlock" badge.
- `syncEmoteUnlockLevels` and the `getUnlocks / getUnlockCount / addUnlock / hasUnlock / getUnlockIds` aliases from older docs were removed; use the `ItemUnlock` names above.

## Example

```js
const unlocks = api.db.itemUnlockRepository;
const row = await unlocks.ensureItemUnlock(userId, 'CharSkyKid_Wing_ClassicOne', 'wing', 'dye', 0);
await unlocks.updateItemUnlockDyes(userId, row.unlock_id, ['(yellow_none,none)']);
await unlocks.updateItemUnlockDyeSlotCount(userId, row.unlock_id, 2);
```
