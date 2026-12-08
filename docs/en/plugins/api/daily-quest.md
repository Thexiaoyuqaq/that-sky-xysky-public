# dailyQuest

[Plugins](../README.md) › [API](README.md) › dailyQuest

| Method | Description |
| --- | --- |
| `refreshDailyQuestConfig()` | Refresh the daily quest config |
| `materializeLineup(dateStr)` | Read or generate the lineup for a `YYYY-MM-DD` date; use `await` |
| `getBeijingDateStrings()` | Return `{ todayStr, tomorrowStr }` in the reset time zone |
| `getBeijingDayStartEpoch(dateStr)` | Midnight at the start of the given date, in Unix seconds |
| `getBeijingNextDayStartEpoch(dateStr)` | Midnight at the start of the following date, in Unix seconds |
| `getSchedule()` | Current daily quest schedule |
| `getConfig()` | Read the config |
| `setConfig(cfg)` | Replace the config |

The `getBeijing*` names are kept for compatibility. They use [`game.dailyResetTimeZone`](../../configuration/config.md#game-settings), which defaults to `Asia/Shanghai`. These methods are on `api.dailyQuest`; plugins do not have a separate `api.time` interface.

Example:

```js
const schedule = api.dailyQuest.getSchedule();
const cfg = api.dailyQuest.getConfig();
const { todayStr } = api.dailyQuest.getBeijingDateStrings();
const nextReset = api.dailyQuest.getBeijingNextDayStartEpoch(todayStr);
```
