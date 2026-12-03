# userBindRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Third-party account bindings. One row per user; the `binds` column holds a JSON array. Access with `api.db.userBindRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getBindRow` | `userId` | Row or `null` | Raw binding row (`user_id`, `binds`, `created_at`, `updated_at`) |
| `getUserBinds` | `userId` | Array | Parsed bindings `[{ type, external_id, alias, bound_at }]` |
| `getAllUserBinds` | none | Array | All users' bindings `[{ user_id, binds }]` |
| `saveUserBinds` | `userId, binds` | Nothing | Replace the user's bindings; inserts the row when missing |

## Notes

- `type` is `Steam` or `Huawei`; `external_id` is the platform `player_id`.
- `binds` is parsed defensively when not a string; invalid entries are dropped.
- `saveUserBinds` replaces the whole row instead of merging. Read with `getUserBinds` first when appending.
