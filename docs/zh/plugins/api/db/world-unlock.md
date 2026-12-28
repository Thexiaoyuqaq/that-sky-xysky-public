# worldUnlockRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

世界解锁。通过 `api.db.worldUnlockRepository` 访问。数据在 `world_unlocks` 表，每个玩家的每个 `unlock_id` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getWorldUnlocks` | `userId` | 数组 | 返回全部世界解锁，按 `unlocked_at` 倒序；字段 `unlock_id, unlock_type, source, ack, unlocked_at` |
| `getWorldUnlockCount` | `userId` | 数字 | 返回数量 |
| `getWorldUnlock` | `userId, unlockId` | 行或 `null` | 返回单条记录整行 |
| `deleteWorldUnlock` | `userId, unlockId` | 数字 | 删除解锁，返回删除行数 |
| `ensureWorldUnlockFull` | `userId, unlockId, unlockType, source, ack` | `{ ...行, created }` 或 `null` | 不存在才插入（`ack` 转 0/1）；返回 `created: true/false` 标记的记录；插入失败且查不到时返回 `null` |

## 字段说明

`world_unlocks` 整行列：`id, user_id, unlock_id, unlock_type, source, ack, unlocked_at`。

旧文档里的 `addWorldUnlock`、`hasWorldUnlock`、`getWorldUnlockIds`、`addWorldUnlockFull` 已删除。判断是否已解锁可以用 `getWorldUnlock` 是否为 `null`，或从 `getWorldUnlocks(userId).some(r => r.unlock_id === id)` 判断。

## 示例

```js
const world = api.db.worldUnlockRepository;
const { created } = await world.ensureWorldUnlockFull(userId, 'world_isle_of_dawn', 'world', 'quest', 0);
const all = await world.getWorldUnlocks(userId);
```
