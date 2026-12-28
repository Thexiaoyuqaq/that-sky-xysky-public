# authRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

认证信息。通过 `api.db.authRepository` 访问。数据在 `auth_info` 表，每个用户一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getAuthInfo` | `userId` | 行或 `null` | 返回认证信息整行：`user_id, device_id, auth_key, recovery_token` |
| `upsertAuthInfo` | `userId, deviceId, authKey, recoveryToken` | 无 | 按 `user_id` 插入或更新设备、认证密钥、恢复令牌 |

旧文档里的 `getActiveInfractions` 已删除；违规记录请用 [infractionRepository](infraction.md)。
