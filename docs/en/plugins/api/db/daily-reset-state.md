# dailyResetStateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Completion records for daily reset tasks. Access with `api.db.dailyResetStateRepository`. Data in `daily_reset_state`: one row per task name storing the last completed day key.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getDayKey` | `name` | Number or `null` | Last completed day key for the task; `null` when missing |
| `setDayKey` | `name, dayKey` | Nothing | Insert or update the day key by task name and refresh `updated_at` (Unix seconds) |

## Notes

- `dayKey` is the server day index, not a Unix timestamp. Built-in tasks compute it with `Time.getDayKey()`; the time zone comes from `game.dailyResetTimeZone`.
- `friendship_player_heart_gift` is the record name of the built-in friend heart-light task. `setDayKey` only writes the record and does not run the reset. Use your own names for plugin tasks and do not overwrite built-in records.
- `daily_reset_state` is created by `001_initial_schema` for new databases and by `023_daily_reset_state` for existing ones. With startup migrations disabled, run the matching migration before deploying.

## Example

```js
const dayKey = await api.db.dailyResetStateRepository.getDayKey('friendship_player_heart_gift');
```
