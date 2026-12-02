# infractionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

违规记录。通过 `api.db.infractionRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getActiveInfractions` | `userId` | 数组 | 返回该用户 active 且未过期的违规 |
| `getAllActiveInfractions` | — | 数组 | 返回所有 active 且未过期的违规 |
| `getActiveInfractionsMany` | `userIds` | 数组 | 批量返回多个用户的 active 违规 |
| `getAllInfractions` | — | 数组 | 返回全部违规记录 |
| `getInfractionById` | `id` | 行或 `null` | 按 ID 查询 |
| `createInfraction` | `userId, infractionType, reason, createdAt, expiresAt, extra = {}` | 无 | 创建违规记录，`extra` 合并额外字段 |
| `updateInfraction` | `id, fields = {}` | 无 | 更新指定字段 |
| `revokeInfraction` | `id` | 无 | 标记违规为已撤销 |
| `getActiveInfractionById` | `id` | 行或 `null` | 按 ID 查询 active 违规 |
