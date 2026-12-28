# userBindRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

第三方账号绑定（Steam / Huawei）。每个用户一行，`binds` 列是 JSON 数组。通过 `api.db.userBindRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getBindRow` | `userId` | 行或 `null` | 返回原始绑定行（`user_id`、`binds`、`created_at`、`updated_at`）；`binds` 为原始字符串 |
| `getUserBinds` | `userId` | 数组 | 解析后的绑定列表 `[{ type, external_id, alias, bound_at }]`；没有行返回 `[]` |
| `getAllUserBinds` | 无 | 数组 | 返回所有用户的绑定 `[{ user_id, binds: [...] }]`（已解析） |
| `saveUserBinds` | `userId, binds` | 无 | 覆盖写入该用户的绑定；用户没有行时创建 |

## 说明

- `type` 为 `Steam` 或 `Huawei`，`external_id` 是第三方平台的 `player_id`。
- `binds` 不是字符串时会安全解析；无效条目（缺少 `type` 或 `external_id`）会被丢弃；`alias`、`bound_at` 为空的条目会归一化为 `null`。
- `saveUserBinds` 直接覆盖整行，不会合并；需要追加时先 `getUserBinds` 再写回。
- 同一个外部账号只能属于一个用户；需要校验时先用 `getAllUserBinds` 扫描冲突。

## 示例

```js
const binds = api.db.userBindRepository;
const list = await binds.getUserBinds(userId);
await binds.saveUserBinds(userId, [...list, { type: 'Steam', external_id: steamId, alias: 'name', bound_at: Math.floor(Date.now() / 1000) }]);
```
