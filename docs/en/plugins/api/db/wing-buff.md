# wingBuffRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Wing buffs (collect / deposit / convert). Access with `api.db.wingBuffRepository`. Data in `wing_buffs`, one row per player and `name`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getWingBuffs` | `userId` | Array | All wing buffs: `{ name, collected, deposited, deposit_id, last_conversion }` |
| `collectWingBuff` | `userId, name, inv = 1` | Nothing | Collect by `(user_id, name)` (upsert); a new row gets `deposited = 0`, `deposit_id = 0`, `last_conversion = now`; an update only changes `collected` and `collected_at` |
| `dropWingBuff` | `userId, name` | Nothing | Drop: `collected = 0, deposited = 0, deposit_id = 0` |
| `depositWingBuff` | `userId, name, depositId` | Nothing | Deposit: `deposited = 1`, store `deposit_id` (valid non-negative integer, otherwise 0) and refresh `last_conversion` |
| `convertWingBuffs` | `userId` | Number | Counts `deposited = 1` rows, resets all rows to `deposited = 0, collected = 0`, then sets rows whose `name` starts with `s_` to `collected = 1, deposited = 0, last_conversion = now`; returns the pre-conversion deposited count |
| `addWingBuff` | `userId, name, collectedAt` | Result | Insert-ignore (`collected = 1, deposit_id = 0, collected_at = collectedAt`) |
| `deleteWingBuff` | `userId, name` | Number | Delete; returns deleted rows |
| `updateWingBuffFields` | `userId, name, updates` | Number | Update the given fields; returns updated rows |
| `getWingBuffsPaginated` | `userId, limit, offset` | Array | Paged by `collected_at` desc; fields `{ name, deposit_id, collected_at, collected, deposited }`; `limit` default 20, `offset` default 0 |
| `countWingBuffs` | `userId` | Number | Count |
| `getAllWingBuffNames` | `userId` | Array | `[{ name }]` |

## Fields

- Full `wing_buffs` columns: `id, user_id, name, collected, deposited, deposit_id, last_conversion, collected_at`.
- `collected_at` is Unix seconds; `deposit_id` is clamped to `0..INT64_MAX` on SQLite and `0..UINT64_MAX` elsewhere; out-of-range or invalid values become 0.
- `getWingBuff` and `batchUpdateWingBuffs` from older docs were removed; filter `getWingBuffs` for one row and call `updateWingBuffFields` per row for bulk updates.

## Example

```js
const wings = api.db.wingBuffRepository;
await wings.collectWingBuff(userId, 's_wing_base', 1);
await wings.depositWingBuff(userId, 's_wing_base', 100);
const converted = await wings.convertWingBuffs(userId);
```
