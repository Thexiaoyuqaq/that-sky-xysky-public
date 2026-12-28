# userBindRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Third-party account bindings (Steam / Huawei). One row per user; the `binds` column is a JSON array. Access with `api.db.userBindRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getBindRow` | `userId` | Row or `null` | Raw row (`user_id`, `binds`, `created_at`, `updated_at`); `binds` is the raw string |
| `getUserBinds` | `userId` | Array | Parsed list `[{ type, external_id, alias, bound_at }]`; `[]` when missing |
| `getAllUserBinds` | None | Array | All users' bindings `[{ user_id, binds: [...] }]` (parsed) |
| `saveUserBinds` | `userId, binds` | Nothing | Overwrite the user's bindings; creates the row when missing |

## Notes

- `type` is `Steam` or `Huawei`; `external_id` is the platform's `player_id`.
- `binds` is parsed safely; invalid entries (missing `type` or `external_id`) are dropped; empty `alias` / `bound_at` become `null`.
- `saveUserBinds` overwrites the whole row without merging; read with `getUserBinds`, then write back.
- An external account can belong to only one user; check `getAllUserBinds` for conflicts before binding.

## Example

```js
const binds = api.db.userBindRepository;
const list = await binds.getUserBinds(userId);
await binds.saveUserBinds(userId, [...list, { type: 'Steam', external_id: steamId, alias: 'name', bound_at: Math.floor(Date.now() / 1000) }]);
```
