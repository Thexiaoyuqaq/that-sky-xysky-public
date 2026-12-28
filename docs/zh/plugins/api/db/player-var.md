# playerVarRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家自定义变量（键值对）。通过 `api.db.playerVarRepository` 访问。数据在 `player_vars` 表，`(user_id, var_key)` 为主键。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPlayerVar` | `userId, varKey` | 行或 `null` | 返回 `{ var_value }`；没有记录返回 `null` |
| `setPlayerVar` | `userId, varKey, varValue` | 无 | 按 `(user_id, var_key)` 插入或更新，刷新 `updated_at` |
| `deletePlayerVar` | `userId, varKey` | 无 | 删除变量 |

## 说明

- `getPlayerVar` 返回的是**行对象** `{ var_value }`，不是直接返回值字符串；取用请写 `(await repo.getPlayerVar(u, k))?.var_value`。
- `var_value` 是文本列，存数字/对象时请自行 `String(...)` / `JSON.stringify`，读取时自行解析。
- 邀请昵称（`invite_nickname_<token>`）等内置键也在 `player_vars` 中，自定义键请使用自己的前缀避免冲突。
- 旧文档里的 `executor` 参数不存在。

## 示例

```js
const vars = api.db.playerVarRepository;
await vars.setPlayerVar(userId, 'my_plugin_count', '3');
const row = await vars.getPlayerVar(userId, 'my_plugin_count');
const count = Number(row?.var_value ?? 0);
await vars.deletePlayerVar(userId, 'my_plugin_count');
```
