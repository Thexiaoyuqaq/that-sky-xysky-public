# deviceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

设备记录与设备令牌。通过 `api.db.deviceRepository` 访问。数据在 `devices` 表，`device_id` 为主键。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource, deviceToken = null` | 无 | 按设备 ID 插入或更新设备信息；`deviceToken` 非空时才写入（已存在设备不传令牌时保留旧令牌） |
| `updateDeviceToken` | `deviceId, deviceToken` | `boolean` | 更新现有设备的令牌；任一参数为空或设备不存在返回 `false` |
| `getUserByDeviceToken` | `deviceToken` | `{ user_id, device_id }` 或 `null` | 按令牌找最近创建的设备记录；令牌去空白后为空返回 `null` |
| `getDevice` | `deviceId, userId?` | 行或 `null` | 按设备 ID 查询；传 `userId` 时限定归属 |

`devices` 整行列：`id, device_id, user_id, device_key, device_name, platform, os_version, install_source, device_token, created_at`。

旧文档里的 `getUserDevices` 已删除。
