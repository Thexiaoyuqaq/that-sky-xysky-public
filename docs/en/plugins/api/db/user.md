# userRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

User profiles, login info and client version. Access with `api.db.userRepository`. Data in `users`, keyed by `user_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getUser` | `userId` | Row or `null` | Full user row |
| `createUser` | `userId, username = null` | Nothing | Create the user (insert-ignore) with `created_at` |
| `updateLastLogin` | `userId` | Nothing | Set `last_login` to the current Unix second |
| `updateUserTosVersion` | `userId, tosVersion` | Nothing | Update `tos_version` and `last_login` |
| `updateUserSteamId` | `userId, steamId` | Nothing | Update `steam_id` |
| `updateUserAuthMetaIfChanged` | `userId, { steam_name, login_type, device_name } = {}` | `{ updated, fields }` | Update only changed fields; `updated: false, fields: []` when the user is missing or nothing changed; empty strings count as absent; `fields` lists the updated column names |
| `getUserPublicInfo` | `userId` | Row or `null` | Public info: `user_id, username, created_at, player_badge_type` |
| `getUsersByIds` | `userIds` | Array | Batch lookup, items `{ user_id, username }`; deduplicated, empty values dropped; `[]` when empty |
| `updateClientBuildInfo` | `userId, clientChangelist, clientVersion` | Nothing | Update client build info (stored as strings) |
| `updateUsername` | `userId, username` | Nothing | Update the username |
| `getAllWithCurrency` | `currencyFields` | Array | Every user with the given currency totals: `{ user_id, username, steam_id, created_at, <currencyField>... }`; missing currency row yields 0 |

## Fields

Full `users` columns: `user_id, username, created_at, last_login, tos_version, steam_id, steam_name, login_type, device_name, player_badge_type, client_changelist, client_version`.

- `getUserGroup` and `getUserBySteamId` from older docs were removed; use [userBindRepository](user-bind.md) for third-party bindings.
- `getAllWithCurrency` does not validate `currencyFields` and interpolates `c.<field>` directly; pass real currency field names.

## Example

```js
const users = api.db.userRepository;
const user = await users.getUser(userId);
await users.updateLastLogin(userId);
const { updated, fields } = await users.updateUserAuthMetaIfChanged(userId, { login_type: 'steam', device_name: 'PC' });
const all = await users.getAllWithCurrency(['candles', 'hearts']);
```
