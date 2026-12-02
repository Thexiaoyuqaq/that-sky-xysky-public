# worldUnlockRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

世界解锁。通过 `api.db.worldUnlockRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getWorldUnlocks` | `userId` | 数组 | 返回全部世界解锁 |
| `getWorldUnlockCount` | `userId` | 数字 | 返回数量 |
| `addWorldUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 无 | 添加解锁；已存在时忽略 |
| `hasWorldUnlock` | `userId, unlockId` | `boolean` | 是否已解锁 |
| `getWorldUnlockIds` | `userId` | 数组 | 返回解锁 ID |
| `getWorldUnlock` | `userId, unlockId` | 行或 `null` | 返回单条记录 |
| `deleteWorldUnlock` | `userId, unlockId` | 无 | 删除解锁 |
| `addWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | 无 | 添加完整解锁记录 |
| `ensureWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | 无 | 确保解锁存在，不存在才插入 |
