# consumableRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

消耗品。通过 `api.db.consumableRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getConsumables` | `userId` | 数组 | 返回全部消耗品（ID、数量、冷却） |
| `getConsumablesWithQuantity` | `userId` | 数组 | 只返回数量大于 0 的 |
| `getConsumable` | `userId, consumableId` | 行或 `null` | 返回整行 |
| `addConsumable` | `userId, consumableId, amount` | 无 | 数量累加；不存在则插入 |
| `setConsumable` | `userId, consumableId, quantity` | 行 | 直接设置数量，返回最新记录 |
| `removeConsumable` | `userId, consumableId, amount` | 无 | 数量减去指定值 |
| `upsertConsumable` | `userId, consumableId, quantity, cooldownUntil` | 无 | 插入或更新数量和冷却 |
| `useConsumable` | `userId, consumableId, cooldownUntil` | 无 | 数量减 1 并设置冷却 |
| `deleteZeroQuantityConsumables` | `userId, consumableId` | 无 | 删除数量小于等于 0 的记录 |
| `deleteConsumable` | `userId, consumableId` | 数字 | 删除记录，返回删除行数 |
| `setConsumableQuantity` | `userId, consumableId, quantity, updatedAt` | 数字 | 设置数量和更新时间，返回更新行数 |
| `getConsumablesPaginated` | `userId, limit, offset` | 数组 | 按 ID 升序分页；`limit` 默认 20，`offset` 默认 0 |
| `countConsumables` | `userId` | 数字 | 返回数量 |
| `getAllConsumableIds` | `userId` | 数组 | 返回 `[{ consumable_id }]` |
