# sessionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

登录会话。通过 `api.db.sessionRepository` 访问。数据在 `sessions` 表。

> 数据库里 `session_token` 只存 **SHA-256 摘要**；调用方传原始 token，仓库内部自动 hash。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getSession` | `sessionToken, userId` | 行或 `null` | 按令牌和用户查询；跳过已过期（`expires_at` 为空或大于当前秒） |
| `getSessionByToken` | `sessionToken` | 行或 `null` | 只按令牌查询（同样跳过过期） |
| `createSession` | `sessionToken, userId, deviceId, sessionId, expiresAt` | 无 | 创建会话（插入忽略）；`session_token` 自动存摘要 |
| `deleteUserSessions` | `userId` | 无 | 删除该用户全部会话 |
| `deleteUserSessionsExcept` | `userId, keepSessionToken` | 无 | 删除除指定令牌外的会话 |

## 字段说明

`sessions` 整行列：`id, session_token, user_id, device_id, session_id, created_at, expires_at`。`expires_at` 为 Unix 秒，`NULL` 表示不过期。

## 示例

```js
const session = await api.db.sessionRepository.getSessionByToken(rawToken);
if (session) {
  await api.db.sessionRepository.deleteUserSessionsExcept(session.user_id, rawToken);
}
```
