# dailyQuest

[Plugins](../README.md) › [API](README.md) › dailyQuest

| Method | Description |
| --- | --- |
| `refreshDailyQuestConfig()` | Refresh the daily quest config |
| `materializeLineup()` | Generate the current lineup |
| `getBeijingDateStrings()` | Date strings in Beijing time |
| `getBeijingDayStartEpoch()` | Start of the current day |
| `getBeijingNextDayStartEpoch()` | Start of the next day |
| `getSchedule()` | Current daily quest schedule |
| `getConfig()` | Read the config |
| `setConfig(cfg)` | Replace the config |

Example:

```js
const schedule = api.dailyQuest.getSchedule();
const cfg = api.dailyQuest.getConfig();
```
