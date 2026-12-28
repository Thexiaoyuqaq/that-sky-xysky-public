# infractionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

违规记录。通过 `api.db.infractionRepository` 访问。数据在 `infractions` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getActiveInfractions` | `userId` | 数组 | 返回该用户 `status = 'active'` 且未过期（`expires_at` 为空或大于当前秒）的违规 |
| `getAllActiveInfractions` | — | 数组 | 返回全部 active 且未过期的违规 |
| `getActiveInfractionsMany` | `userIds` | 对象 | 批量返回 `{ [userId]: 行数组 }`；每个传入的 ID 都有一项（没有则为空数组） |
| `getAllInfractions` | — | 数组 | 返回全部违规，按 `created_at` 倒序 |
| `getInfractionById` | `id` | 行或 `null` | 按 ID 查询（不看状态与过期） |
| `createInfraction` | `userId, infractionType, reason, createdAt, expiresAt, extra = {}` | 无 | 写入一条 `status = 'active'` 的违规；`extra` 支持 `access_type / client_reason / total_points / reference_id` |
| `updateInfraction` | `id, fields = {}` | 无 | 只更新白名单字段：`infraction_type, reason, expires_at, access_type, client_reason, total_points, reference_id`；没有可更新字段时直接返回 |
| `revokeInfraction` | `id` | `boolean` | 把 active 违规置为 `revoked`；返回是否真的更新 |
| `getActiveInfractionById` | `id` | 行或 `null` | 按 ID 查询 active 违规（不看过期时间），只返回 `{ user_id }` |

## 字段说明

`infractions` 整行列：`id, user_id, infraction_type, reason, status, access_type, client_reason, total_points, reference_id, created_at, expires_at`。

- `status`：`active` / `revoked`。
- `expires_at` 为 Unix 秒，`NULL` 表示永久；`created_at` / `expires_at` 由调用方传入。
- 客户端只认 feature-level 的 `access_type`（`login / multiplayer / chat / ...`），`infraction_type` 是管理端类型。

## 示例

```js
const inf = api.db.infractionRepository;
await inf.createInfraction(userId, 'mute', 'ingame_abuse', Math.floor(Date.now() / 1000), 0, { access_type: 'chat' });
const active = await inf.getActiveInfractions(userId);
```
