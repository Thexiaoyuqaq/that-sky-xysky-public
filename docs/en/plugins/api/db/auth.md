# authRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Auth info and login infractions. Access with `api.db.authRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getAuthInfo` | `userId` | Row or `null` | The full auth info row |
| `upsertAuthInfo` | `userId, deviceId, authKey, recoveryToken` | Nothing | Insert or update device, auth key and recovery token by `user_id` |
| `getActiveInfractions` | `userId` | Array | Active, unexpired infractions for the user |
