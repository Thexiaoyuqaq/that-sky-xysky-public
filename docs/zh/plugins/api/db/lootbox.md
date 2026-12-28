# lootboxRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

宝箱库存。通过 `api.db.lootboxRepository` 访问。数据在 `lootboxes` 表，每个玩家的每种宝箱一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getLootboxes` | `userId` | 数组 | 返回 `quantity > 0` 的宝箱：`[{ lootbox_type, quantity }]` |
| `addLootbox` | `userId, lootboxType, amount = 1` | 数组 | 增加宝箱数量；`amount` 转成非负整数，0 或非法值直接返回当前列表；返回最新 `getLootboxes(userId)` |

- `amount` 是「增量」：先读当前数量再加，再写回。
- 旧文档里的 `executor` 参数不存在，写操作放进 `api.database.transaction` 即可。
