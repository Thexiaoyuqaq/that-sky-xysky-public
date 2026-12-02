# wingBuffRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

光翼 Buff。通过 `api.db.wingBuffRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getWingBuffs` | `userId` | 数组 | 返回全部光翼 Buff |
| `getWingBuff` | `userId, name` | 行或 `null` | 按名字查询 |
| `collectWingBuff` | `userId, name, inv = 1` | 无 | 收集光翼 Buff |
| `dropWingBuff` | `userId, name` | 无 | 丢弃 |
| `depositWingBuff` | `userId, name, depositId` | 无 | 存放 |
| `batchUpdateWingBuffs` | `userId, names, updates` | 无 | 批量更新 |
| `convertWingBuffs` | `userId` | 无 | 转换光翼 Buff |
| `addWingBuff` | `userId, name, collectedAt` | 无 | 添加记录 |
| `deleteWingBuff` | `userId, name` | 无 | 删除记录 |
| `updateWingBuffFields` | `userId, name, updates` | 无 | 更新指定字段 |
| `getWingBuffsPaginated` | `userId, limit, offset` | 数组 | 分页返回 |
| `countWingBuffs` | `userId` | 数字 | 返回数量 |
| `getAllWingBuffNames` | `userId` | 数组 | 返回全部名字 |
