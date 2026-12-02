# userRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Profiles, login info and client version. Access with `api.db.userRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getUser` | `userId` | Row or `null` | Full user row |
| `createUser` | `userId, username?` | Nothing | Create a user; ignored if present |
| `updateLastLogin` | `userId` | Nothing | Update the last login time |
| `getUserGroup` | `userId` | String | User group, default `player` |
| `getUserBySteamId` | `steamId` | Row or `null` | Lookup by Steam ID |
| `updateUserTosVersion` | `userId, tosVersion` | Nothing | Update TOS version and last login |
| `updateUserSteamId` | `userId, steamId` | Nothing | Update the Steam ID |
| `updateUserAuthMetaIfChanged` | `userId, { steam_name, login_type, device_name } = {}` | `{ updated, fields }` | Update only when values change |
| `getUserPublicInfo` | `userId` | Row or `null` | Public profile (ID, username, created time, badge) |
| `getUsersByIds` | `userIds` | Array | Batch lookup (ID, username) |
| `updateClientBuildInfo` | `userId, clientChangelist, clientVersion` | Nothing | Update client build info |
| `updateUsername` | `userId, username` | Nothing | Update the username |
| `getAllWithCurrency` | `currencyFields` | Array | Users plus the requested currency fields |
