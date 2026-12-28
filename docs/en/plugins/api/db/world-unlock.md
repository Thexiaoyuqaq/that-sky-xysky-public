# worldUnlockRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

World unlocks. Access with `api.db.worldUnlockRepository`. Data in `world_unlocks`, one row per player and `unlock_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getWorldUnlocks` | `userId` | Array | All world unlocks, newest first by `unlocked_at`; fields `unlock_id, unlock_type, source, ack, unlocked_at` |
| `getWorldUnlockCount` | `userId` | Number | Count |
| `getWorldUnlock` | `userId, unlockId` | Row or `null` | One full row |
| `deleteWorldUnlock` | `userId, unlockId` | Number | Delete; returns deleted rows |
| `ensureWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | `{ ...row, created }` or `null` | Insert only when missing (`ack` becomes 0/1); returns the row with `created: true/false`; `null` if the insert failed and no row exists |

## Fields

Full `world_unlocks` columns: `id, user_id, unlock_id, unlock_type, source, ack, unlocked_at`.

`addWorldUnlock`, `hasWorldUnlock`, `getWorldUnlockIds` and `addWorldUnlockFull` from older docs were removed. To check whether something is unlocked, test `getWorldUnlock` for `null` or `getWorldUnlocks(userId).some(r => r.unlock_id === id)`.

## Example

```js
const world = api.db.worldUnlockRepository;
const { created } = await world.ensureWorldUnlockFull(userId, 'world_isle_of_dawn', 'world', 'quest', 0);
const all = await world.getWorldUnlocks(userId);
```
