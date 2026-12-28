# authRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Authentication info. Access with `api.db.authRepository`. Data in `auth_info`, one row per user.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getAuthInfo` | `userId` | Row or `null` | Full auth row: `user_id, device_id, auth_key, recovery_token` |
| `upsertAuthInfo` | `userId, deviceId, authKey, recoveryToken` | Nothing | Insert or update device, auth key and recovery token by `user_id` |

`getActiveInfractions` from older docs was removed; use [infractionRepository](infraction.md) for infractions.
