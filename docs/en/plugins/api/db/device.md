# deviceRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Device records. Access with `api.db.deviceRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource` | Nothing | Insert or update by device ID |
| `getDevice` | `deviceId, userId?` | Row or `null` | Query by device ID; pass `userId` to scope ownership |
| `getUserDevices` | `userId` | Array | All devices for the player |
