# deviceRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Device records. Access with `api.db.deviceRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource, deviceToken = null` | Nothing | Insert or update by device ID; also save the token when a non-empty value is supplied |
| `updateDeviceToken` | `deviceId, deviceToken` | `boolean` | Update the token for an existing device; returns whether a row was updated |
| `getUserByDeviceToken` | `deviceToken` | `{ user_id, device_id }` or `null` | Find the most recent device record matching the token |
| `getDevice` | `deviceId, userId?` | Row or `null` | Query by device ID; pass `userId` to scope ownership |
| `getUserDevices` | `userId` | Array | All devices for the player |
