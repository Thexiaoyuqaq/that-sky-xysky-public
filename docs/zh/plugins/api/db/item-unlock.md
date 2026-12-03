# itemUnlockRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

物品解锁。通过 `api.db.itemUnlockRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getItemUnlocks` | `userId` | 数组 | 返回全部物品解锁记录 |
| `getItemUnlockCount` | `userId` | 数字 | 返回解锁数量 |
| `addItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 无 | 添加解锁；已存在时忽略 |
| `ensureItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 无 | 确保解锁存在，不存在才插入 |
| `incrementItemUnlockUpgradeCount` | `userId, unlockId, amount = 1` | 无 | 升级次数累加 |
| `hasItemUnlock` | `userId, unlockId` | `boolean` | 是否已解锁 |
| `getItemUnlockIds` | `userId` | 数组 | 返回解锁 ID 列表 |
| `getItemUnlock` | `userId, unlockId` | 行或 `null` | 返回单条解锁记录 |
| `updateItemUnlockDyes` | `userId, unlockId, dyes` | 无 | 更新染色数据 |
| `updateItemUnlockDyeSlotCount` | `userId, unlockId, dyeSlotCount` | 无 | 更新该物品的染色槽位数（默认 2，升到 3/4） |
| `ackItemUnlock` | `userId, unlockId` | 无 | 标记已确认 |
| `deleteItemUnlock` | `userId, unlockId` | 无 | 删除解锁 |
| `updateItemUnlockFields` | `userId, unlockId, updates` | 无 | 更新指定字段 |
| `getItemUnlocksPaginated` | `userId, limit, offset` | 数组 | 分页返回解锁记录 |
| `getAllUnlockIds` | `userId` | 数组 | 返回全部解锁 ID |
| `syncEmoteUnlockLevels` | `userId, emoteName, oldLevel, newLevel, timestamp` | 无 | 同步表情解锁等级 |
| `getUnlocks` | `userId` | 数组 | `getItemUnlocks` 的别名 |
| `getUnlockCount` | `userId` | 数字 | `getItemUnlockCount` 的别名 |
| `addUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 无 | `addItemUnlock` 的别名 |
| `hasUnlock` | `userId, unlockId` | `boolean` | `hasItemUnlock` 的别名 |
| `getUnlockIds` | `userId` | 数组 | `getItemUnlockIds` 的别名 |
