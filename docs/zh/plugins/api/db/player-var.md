# playerVarRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家变量。通过 `api.db.playerVarRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPlayerVar` | `userId, varKey` | 值或 `null` | 返回变量值 |
| `setPlayerVar` | `userId, varKey, varValue, executor?` | 无 | 插入或更新变量；`executor` 可传事务执行器 |
| `deletePlayerVar` | `userId, varKey` | 无 | 删除变量 |
