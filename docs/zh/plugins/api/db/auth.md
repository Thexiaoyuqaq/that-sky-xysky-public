# authRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

认证信息和登录处罚。通过 `api.db.authRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getAuthInfo` | `userId` | 行或 `null` | 返回认证信息整行 |
| `upsertAuthInfo` | `userId, deviceId, authKey, recoveryToken` | 无 | 按 `user_id` 插入或更新设备、认证密钥、恢复令牌 |
| `getActiveInfractions` | `userId` | 数组 | 返回状态为 `active` 且未过期的违规记录 |
