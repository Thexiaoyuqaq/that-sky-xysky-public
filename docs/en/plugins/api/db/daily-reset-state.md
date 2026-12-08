# dailyResetStateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Completion records for daily reset tasks. Access with `api.db.dailyResetStateRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getDayKey` | `name` | Number or `null` | Read the last completed day key for a task, or `null` if there is no record |
| `setDayKey` | `name, dayKey` | Nothing | Insert or update the completion day key by task name and refresh `updated_at` (Unix seconds) |

## Notes

- `dayKey` is a day number based on the server's day boundary, not a Unix timestamp. Built-in tasks calculate it with `Time.getDayKey()` using `game.dailyResetTimeZone`.
- `friendship_player_heart_gift` is the built-in heart-gift task's record name. `setDayKey` only writes the record; it does not run a reset. Use a separate name for your plugin's tasks and leave built-in records alone.
- `001_initial_schema` creates `daily_reset_state` for new databases; `023_daily_reset_state` adds it to existing ones. If startup migrations are disabled, apply the required migration before deploying.

## Example

```js
const dayKey = await api.db.dailyResetStateRepository.getDayKey('friendship_player_heart_gift');
```
