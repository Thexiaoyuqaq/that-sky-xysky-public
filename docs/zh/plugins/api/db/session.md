# sessionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

登录会话。通过 `api.db.sessionRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getSession` | `sessionToken, userId` | 行或 `null` | 按令牌和用户查询会话 |
| `getSessionByToken` | `sessionToken` | 行或 `null` | 只按令牌查询 |
| `createSession` | `sessionToken, userId, deviceId, sessionId, expiresAt` | 无 | 创建会话 |
| `deleteUserSessions` | `userId` | 无 | 删除该用户全部会话 |
| `deleteUserSessionsExcept` | `userId, keepSessionToken` | 无 | 删除除指定令牌外的会话 |
