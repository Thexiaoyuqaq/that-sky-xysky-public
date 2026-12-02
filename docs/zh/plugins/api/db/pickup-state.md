# pickupStateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

拾取状态。通过 `api.db.pickupStateRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | 无 | 批量写入拾取状态 |
| `getCollectedKeys` | `userId, levelId, periodKeys` | 数组 | 返回指定周期内已拾取的键 |
| `isCollected` | `userId, levelId, key, periodKey` | `boolean` | 某个拾取物是否已拾取 |
| `getEmitterStats` | `userId, levelId, periodKeys` | 数组 | 返回生成点的拾取统计 |
| `deletePeriodsNotIn` | `userId, keepPeriodKeys` | 无 | 删除不在保留列表里的周期 |
