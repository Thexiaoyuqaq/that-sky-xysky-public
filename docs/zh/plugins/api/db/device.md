# deviceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

设备记录。通过 `api.db.deviceRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource, deviceToken = null` | 无 | 按设备 ID 插入或更新设备信息；传入非空令牌时一并写入 |
| `updateDeviceToken` | `deviceId, deviceToken` | `boolean` | 更新现有设备的令牌，返回是否更新了记录 |
| `getUserByDeviceToken` | `deviceToken` | `{ user_id, device_id }` 或 `null` | 查找令牌对应的最新设备记录 |
| `getDevice` | `deviceId, userId?` | 行或 `null` | 按设备 ID 查询；传 `userId` 时限定归属 |
| `getUserDevices` | `userId` | 数组 | 返回该玩家的全部设备 |
