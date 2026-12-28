# playerVarRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Player custom variables (key/value). Access with `api.db.playerVarRepository`. Data in `player_vars`, keyed by `(user_id, var_key)`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPlayerVar` | `userId, varKey` | Row or `null` | Returns `{ var_value }`; `null` when missing |
| `setPlayerVar` | `userId, varKey, varValue` | Nothing | Insert or update by `(user_id, var_key)` and refresh `updated_at` |
| `deletePlayerVar` | `userId, varKey` | Nothing | Delete the variable |

## Notes

- `getPlayerVar` returns a **row object** `{ var_value }`, not the raw string; read it as `(await repo.getPlayerVar(u, k))?.var_value`.
- `var_value` is a text column; `String(...)` / `JSON.stringify` before storing numbers or objects and parse on read.
- Built-in keys (such as `invite_nickname_<token>`) also live in `player_vars`; prefix your own keys to avoid collisions.
- The `executor` parameter from older docs does not exist.

## Example

```js
const vars = api.db.playerVarRepository;
await vars.setPlayerVar(userId, 'my_plugin_count', '3');
const row = await vars.getPlayerVar(userId, 'my_plugin_count');
const count = Number(row?.var_value ?? 0);
await vars.deletePlayerVar(userId, 'my_plugin_count');
```
