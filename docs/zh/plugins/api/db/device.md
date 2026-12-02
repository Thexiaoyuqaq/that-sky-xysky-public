# deviceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

设备记录。通过 `api.db.deviceRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `upsertDevice` | `deviceId, userId, deviceKey, deviceName, platform, osVersion, installSource` | 无 | 按设备 ID 插入或更新设备信息 |
| `getDevice` | `deviceId, userId?` | 行或 `null` | 按设备 ID 查询；传 `userId` 时限定归属 |
| `getUserDevices` | `userId` | 数组 | 返回该玩家的全部设备 |
