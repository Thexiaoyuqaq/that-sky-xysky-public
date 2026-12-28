# forgeRateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Forge rate sources (daily caps / resets). Access with `api.db.forgeRateRepository`. Data in `forge_rate_sources`, one row per player and `source_type`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getAll` | `userId` | Array | All source rows (full rows) for the player |
| `ensureSources` | `userId, sourceTypes, now = Time.now()` | Nothing | Insert missing sources with `daily_collected = 0`, `reset_acknowledged = 1`, `last_reset = day start`; existing rows are ignored |
| `rolloverSources` | `userId, sourceTypes, now = Time.now()` | Nothing | Day rollover: first mark "not today" rows `reset_acknowledged = 0` (only when `daily_collected > 0`), then zero their `daily_collected` and set `last_reset` to today's start |
| `applyCollections` | `userId, amounts, now = Time.now()` | Nothing | `amounts` is `{ sourceType: amount }`; for `amount > 0` accumulate today's total: add to a row from today, otherwise overwrite with `amount` and write today's `last_reset`; sets `reset_acknowledged = 1` |
| `acknowledgeResets` | `userId, sourceTypes, now = Time.now()` | Nothing | Zero `daily_collected` of stale sources (without changing `last_reset`), then mark all given sources `reset_acknowledged = 1` |

## Notes

- `sourceTypes` may be a single string or an array; duplicates and empty values are dropped.
- `now` is **Unix seconds** (same as `Time.now()`), defaulting to `Time.now()`. The repository exports no date helper; pass Unix seconds for custom times.
- A source is stale / "not today" when `last_reset` is `NULL`, before today's start, or at/after the next day's start; the day range comes from `Time.getDayStart(now)` / `Time.getNextDayStart(now)` using `game.dailyResetTimeZone`.
- `forge_rate_sources` columns: `id, user_id, source_type, daily_collected, reset_acknowledged, last_reset`.
- `getForgeRates`, `initForgeRates` and `resetForgeRates` from older docs were all removed.

## Example

```js
const forge = api.db.forgeRateRepository;
const sourceTypes = ['example_source'];
await forge.ensureSources(userId, sourceTypes);
await forge.rolloverSources(userId, sourceTypes);
await forge.applyCollections(userId, { example_source: 5 });
const rows = await forge.getAll(userId);
```
