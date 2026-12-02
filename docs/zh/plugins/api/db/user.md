# userRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

用户资料、登录信息和客户端版本。通过 `api.db.userRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getUser` | `userId` | 行或 `null` | 返回用户整行 |
| `createUser` | `userId, username?` | 无 | 创建用户；已存在时忽略 |
| `updateLastLogin` | `userId` | 无 | 更新最后登录时间 |
| `getUserGroup` | `userId` | 字符串 | 返回用户组，默认 `player` |
| `getUserBySteamId` | `steamId` | 行或 `null` | 按 Steam ID 查询 |
| `updateUserTosVersion` | `userId, tosVersion` | 无 | 更新服务条款版本和最后登录时间 |
| `updateUserSteamId` | `userId, steamId` | 无 | 更新 Steam ID |
| `updateUserAuthMetaIfChanged` | `userId, { steam_name, login_type, device_name } = {}` | `{ updated, fields }` | 只有字段变化时才更新 |
| `getUserPublicInfo` | `userId` | 行或 `null` | 返回公开资料（ID、用户名、创建时间、徽章） |
| `getUsersByIds` | `userIds` | 数组 | 按 ID 批量查询（ID、用户名） |
| `updateClientBuildInfo` | `userId, clientChangelist, clientVersion` | 无 | 更新客户端版本信息 |
| `updateUsername` | `userId, username` | 无 | 更新用户名 |
| `getAllWithCurrency` | `currencyFields` | 数组 | 返回用户和指定货币字段 |
