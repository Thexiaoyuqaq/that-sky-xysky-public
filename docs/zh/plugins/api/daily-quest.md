# dailyQuest

[插件](../README.md) › [API](README.md) › dailyQuest

| 方法 | 说明 |
| --- | --- |
| `refreshDailyQuestConfig()` | 刷新每日任务配置 |
| `materializeLineup()` | 生成当天任务 |
| `getBeijingDateStrings()` | 北京时间的日期字符串 |
| `getBeijingDayStartEpoch()` | 当天起点时间戳 |
| `getBeijingNextDayStartEpoch()` | 次日起点时间戳 |
| `getSchedule()` | 当前每日任务安排 |
| `getConfig()` | 读取配置 |
| `setConfig(cfg)` | 修改配置 |

示例：

```js
const schedule = api.dailyQuest.getSchedule();
const cfg = api.dailyQuest.getConfig();
```
