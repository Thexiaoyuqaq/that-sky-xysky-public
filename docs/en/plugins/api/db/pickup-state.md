# pickupStateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Pickup state. Access with `api.db.pickupStateRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | `Set<string>` | Batch insert pickup states and return only newly inserted keys; does not grant rewards |
| `getCollectedKeys` | `userId, levelId, periodKeys` | `Set<string>` | Read collected states for one period key or an array of keys; an empty array returns an empty set |
| `isCollected` | `userId, levelId, key, periodKey` | `boolean` | Whether the pickup was collected in that period |
| `getEmitterStats` | `userId, levelId, periodKeys` | `Map` | Collected amount and largest chunk sequence for each emitter; takes an array of period keys |
| `deletePeriodsNotIn` | `userId, keepPeriodKeys` | Nothing | Delete the user's states outside the keep list; an empty array or a non-array attempts to delete all pickup states for that user |

## Data formats

- Each item passed to `insertStates` has `{ levelId, key, periodKey, currencyKey, amount }`. The returned set uses keys in the form `levelId|key|periodKey`.
- The `getCollectedKeys` set uses `periodKey|pickupKey`.
- `getEmitterStats` maps `periodKey|emitterName|eventName` to `{ collected, lastChunkSeq }`, the sum of `amount` and the largest chunk sequence. An empty array or a non-array returns an empty `Map`.
- The server stores shared global pickup states at `levelId = 0`. The repository uses the supplied period keys; it does not calculate day boundaries.
- `deletePeriodsNotIn` does not propagate deletion errors. No return value does not imply that the deletion succeeded.
