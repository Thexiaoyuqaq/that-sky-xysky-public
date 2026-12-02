# lootboxRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

宝箱。通过 `api.db.lootboxRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getLootboxes` | `userId` | 数组 | 返回玩家的宝箱记录 |
| `addLootbox` | `userId, lootboxType, amount = 1, executor?` | 无 | 增加宝箱数量；`executor` 可传事务执行器 |
