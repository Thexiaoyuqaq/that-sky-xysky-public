# pickupStateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Pickup state (whether a pickup was already collected in a period). Access with `api.db.pickupStateRepository`. Data in `pickup_states`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | `Set<string>` | Insert states in bulk and return only the keys newly inserted; grants no rewards; empty `items` returns an empty set |
| `getCollectedKeys` | `userId, levelId, periodKeys` | `Set<string>` | Collected keys in the given periods; `periodKeys` accepts one key or an array; empty array returns an empty set |
| `getEmitterStats` | `userId, levelId, periodKeys` | `Map` | Stats for emitter rows (`pickup_key` starting with `emitter:`); array only; empty / non-array returns an empty `Map` |

## Data format

- `insertStates` items are `{ levelId, key, periodKey, currencyKey, amount }`; `levelId` becomes a number (default 0); `key` is stored as `pickup_key`; an existing `(user, level, key, period)` is skipped; unique-constraint races are ignored. Returned set keys are `levelId|key|periodKey`.
- `getCollectedKeys` set elements are `periodKey|pickupKey`.
- `getEmitterStats` keys are `periodKey|emitterName|eventName`, values `{ collected, lastChunkSeq }`: `collected` is the sum of `amount`; `lastChunkSeq` is the largest integer in the 4th segment of `emitter:<emitterName>:<eventName>:<seq>:...` (`-1` when none); only keys with at least 5 segments count.
- Built-in logic uses `levelId = 0` for shared global pickups. The repository uses the given period keys and never computes day boundaries.
- Full `pickup_states` columns: `id, user_id, level_id, pickup_key, period_key, currency_key, amount, collected_at`.
- `isCollected` and `deletePeriodsNotIn` from older docs were removed.

## Example

```js
const pickup = api.db.pickupStateRepository;
const inserted = await pickup.insertStates(userId, [
  { levelId: 0, key: 'candle_1', periodKey: '2026-12-28', currencyKey: 'candles', amount: 1 },
]);
const keys = await pickup.getCollectedKeys(userId, 0, ['2026-12-28']);
if (!keys.has('2026-12-28|candle_1')) { /* not collected */ }
```
