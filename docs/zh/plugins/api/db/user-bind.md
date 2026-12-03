# userBindRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

第三方账号绑定。每个用户一行，`binds` 列是 JSON 数组。通过 `api.db.userBindRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getBindRow` | `userId` | 行或 `null` | 返回原始绑定行（`user_id`、`binds`、`created_at`、`updated_at`） |
| `getUserBinds` | `userId` | 数组 | 解析后的绑定列表 `[{ type, external_id, alias, bound_at }]` |
| `getAllUserBinds` | 无 | 数组 | 返回所有用户的绑定 `[{ user_id, binds }]` |
| `saveUserBinds` | `userId, binds` | 无 | 覆盖写入该用户的绑定；用户没有行时创建 |

## 说明

- `type` 为 `Steam` 或 `Huawei`，`external_id` 是第三方平台的 `player_id`。
- `binds` 不是字符串时会被安全解析；无效条目会被丢弃。
- `saveUserBinds` 直接覆盖整行，不会合并；需要追加时先 `getUserBinds` 再写回。
