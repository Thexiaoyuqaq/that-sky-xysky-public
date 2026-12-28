# dailyResetStateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

每日重置任务的完成记录。通过 `api.db.dailyResetStateRepository` 访问。数据在 `daily_reset_state` 表：每个任务名一行，保存最后完成的日键。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getDayKey` | `name` | 数字或 `null` | 读取指定任务最后完成的日键；没有记录时返回 `null` |
| `setDayKey` | `name, dayKey` | 无 | 按任务名新增或更新完成日键，同时刷新 `updated_at`（Unix 秒） |

## 说明

- `dayKey` 是服务器日界对应的日序号，不是 Unix 时间戳。内置任务用统一的 `Time.getDayKey()` 计算，时区取自 `game.dailyResetTimeZone`。
- `friendship_player_heart_gift` 是内置好友送心任务的记录名。`setDayKey` 只写记录，不会执行重置。插件自行记录任务时使用自己的名称，不要覆盖内置记录。
- `daily_reset_state` 由 `001_initial_schema` 为新库创建，已初始化的库由 `023_daily_reset_state` 补建。关闭启动迁移时，部署前需要先执行相应迁移。

## 示例

```js
const dayKey = await api.db.dailyResetStateRepository.getDayKey('friendship_player_heart_gift');
```
