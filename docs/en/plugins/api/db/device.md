# deviceRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Device records and device tokens. Access with `api.db.deviceRepository`. Data in `devices`, keyed by `device_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource, deviceToken = null` | Nothing | Insert or update by device id; `deviceToken` is written only when non-empty (an existing token is kept otherwise) |
| `updateDeviceToken` | `deviceId, deviceToken` | `boolean` | Update the token of an existing device; `false` when either is empty or the device is missing |
| `getUserByDeviceToken` | `deviceToken` | `{ user_id, device_id }` or `null` | Most recently created device row for the token; `null` when empty after trimming |
| `getDevice` | `deviceId, userId?` | Row or `null` | Query by device id; pass `userId` to require ownership |

Full `devices` columns: `id, device_id, user_id, device_key, device_name, platform, os_version, install_source, device_token, created_at`.

`getUserDevices` from older docs was removed.
