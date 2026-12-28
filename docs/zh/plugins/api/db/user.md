# userRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

用户资料、登录信息和客户端版本。通过 `api.db.userRepository` 访问。数据在 `users` 表，`user_id` 为主键。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getUser` | `userId` | 行或 `null` | 返回用户整行 |
| `createUser` | `userId, username = null` | 无 | 创建用户（插入忽略），写 `created_at` |
| `updateLastLogin` | `userId` | 无 | 更新 `last_login` 为当前 Unix 秒 |
| `updateUserTosVersion` | `userId, tosVersion` | 无 | 更新 `tos_version` 和 `last_login` |
| `updateUserSteamId` | `userId, steamId` | 无 | 更新 `steam_id` |
| `updateUserAuthMetaIfChanged` | `userId, { steam_name, login_type, device_name } = {}` | `{ updated, fields }` | 只有字段变化时才更新；用户不存在或没有变化时 `updated: false, fields: []`；空字符串视为未传；`fields` 为实际更新的字段名数组 |
| `getUserPublicInfo` | `userId` | 行或 `null` | 返回公开资料：`user_id, username, created_at, player_badge_type` |
| `getUsersByIds` | `userIds` | 数组 | 按 ID 批量查询，元素 `{ user_id, username }`；自动去重、过滤空值，空数组返回 `[]` |
| `updateClientBuildInfo` | `userId, clientChangelist, clientVersion` | 无 | 更新客户端版本信息（转成字符串存储） |
| `updateUsername` | `userId, username` | 无 | 更新用户名 |
| `getAllWithCurrency` | `currencyFields` | 数组 | 返回全部用户与指定货币字段之和：`{ user_id, username, steam_id, created_at, <currencyField>... }`；没有货币行时字段值为 0 |

## 字段说明

`users` 整行列：`user_id, username, created_at, last_login, tos_version, steam_id, steam_name, login_type, device_name, player_badge_type, client_changelist, client_version`。

- 旧文档里的 `getUserGroup`、`getUserBySteamId` 已删除；第三方绑定请用 [userBindRepository](user-bind.md)。
- `getAllWithCurrency` 的 `currencyFields` 不做白名单校验，直接拼成 `c.<field>` 列，请传入合法的货币字段名。

## 示例

```js
const users = api.db.userRepository;
const user = await users.getUser(userId);
await users.updateLastLogin(userId);
const { updated, fields } = await users.updateUserAuthMetaIfChanged(userId, { login_type: 'steam', device_name: 'PC' });
const all = await users.getAllWithCurrency(['candles', 'hearts']);
```
