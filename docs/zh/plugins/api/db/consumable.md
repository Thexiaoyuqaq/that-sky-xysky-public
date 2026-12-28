# consumableRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

消耗品库存。通过 `api.db.consumableRepository` 访问。数据在 `consumables` 表，每个玩家的每个 `consumable_id` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getConsumables` | `userId` | 数组 | 全部消耗品（含数量 0），字段 `{ consumable_id, quantity, cooldown_until }`，按 ID 升序 |
| `getConsumablesWithQuantity` | `userId` | 数组 | 只返回 `quantity > 0` 的，字段同上 |
| `getConsumable` | `userId, consumableId` | 行或 `null` | 返回整行 |
| `addConsumable` | `userId, consumableId, amount` | 无 | 数量累加；不存在则插入 |
| `setConsumable` | `userId, consumableId, quantity` | 行 | 直接设置数量，插入或更新后返回最新记录 |
| `removeConsumable` | `userId, consumableId, amount` | 无 | 数量减去指定值（可为负值反向增加；不会自动删除行） |
| `useConsumable` | `userId, consumableId, cooldownUntil` | 无 | 数量减 1 并把 `cooldown_until` 设为给定 Unix 秒 |
| `deleteConsumable` | `userId, consumableId` | 数字 | 删除记录，返回删除行数 |
| `setConsumableQuantity` | `userId, consumableId, quantity, updatedAt` | 数字 | 设置数量和更新时间，返回更新行数 |
| `getConsumablesPaginated` | `userId, limit, offset` | 数组 | 按 ID 升序分页，返回 `{ consumable_id, quantity, cooldown_until, updated_at }`；`limit` 默认 20，`offset` 默认 0 |
| `countConsumables` | `userId` | 数字 | 返回记录数（含数量 0 的行） |
| `getAllConsumableIds` | `userId` | 数组 | 返回 `[{ consumable_id }]` |

数量为 0 的行不会自动删除：`get_consumables1` 过滤 `quantity > 0`，而 `consume_item1` 的响应会带上该行。`consumables` 整行列：`id, user_id, consumable_id, quantity, cooldown_until, created_at, updated_at`。

旧文档里的 `upsertConsumable`、`deleteZeroQuantityConsumables` 已删除；设置数量用 `setConsumable`，删除用 `deleteConsumable`。
