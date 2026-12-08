# dailyQuest

[插件](../README.md) › [API](README.md) › dailyQuest

| 方法 | 说明 |
| --- | --- |
| `refreshDailyQuestConfig()` | 刷新每日任务配置 |
| `materializeLineup(dateStr)` | 读取或生成指定日期的任务列表，日期格式为 `YYYY-MM-DD`；需要 `await` |
| `getBeijingDateStrings()` | 返回重置时区的 `{ todayStr, tomorrowStr }` |
| `getBeijingDayStartEpoch(dateStr)` | 指定日期 00:00 的 Unix 秒 |
| `getBeijingNextDayStartEpoch(dateStr)` | 指定日期的次日 00:00 的 Unix 秒 |
| `getSchedule()` | 当前每日任务安排 |
| `getConfig()` | 读取配置 |
| `setConfig(cfg)` | 修改配置 |

`getBeijing*` 保留历史命名，实际按 [`game.dailyResetTimeZone`](../../configuration/config.md#游戏参数) 计算日界，默认 `Asia/Shanghai`。这些方法属于 `api.dailyQuest`，插件没有单独的 `api.time` 入口。

示例：

```js
const schedule = api.dailyQuest.getSchedule();
const cfg = api.dailyQuest.getConfig();
const { todayStr } = api.dailyQuest.getBeijingDateStrings();
const nextReset = api.dailyQuest.getBeijingNextDayStartEpoch(todayStr);
```
