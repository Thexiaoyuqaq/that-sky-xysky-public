# itemUnlockRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

物品解锁（含染色与升级）。通过 `api.db.itemUnlockRepository` 访问。数据在 `item_unlocks` 表，每个玩家的每个 `unlock_id` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getItemUnlocks` | `userId` | 数组 | 返回全部解锁，按 `unlocked_at` 倒序；字段 `unlock_id, unlock_type, source, ack, dyes, dye_slot_count, upgrade_count, unlocked_at` |
| `getItemUnlockCount` | `userId` | 数字 | 返回解锁数量 |
| `addItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 结果 | 插入忽略；返回插入结果对象（重复时为 `undefined` 或 0 行） |
| `ensureItemUnlock` | `userId, unlockId, unlockType, source, ack = 0` | 行或 `null` | 确保解锁存在（不存在才插入），返回最新整行 |
| `incrementItemUnlockUpgradeCount` | `userId, unlockId, amount = 1` | 行或 `null` | `upgrade_count` 累加，同时 `ack = 0`、刷新 `unlocked_at`；返回最新整行 |
| `hasItemUnlock` | `userId, unlockId` | `boolean` | 是否已解锁 |
| `getItemUnlockIds` | `userId` | 数组 | 返回解锁 ID 字符串数组 |
| `getItemUnlock` | `userId, unlockId` | 行或 `null` | 返回单条解锁整行 |
| `updateItemUnlockDyes` | `userId, unlockId, dyes` | 无 | 把 `dyes` 数组存为 JSON 字符串，并置 `ack = 1` |
| `updateItemUnlockDyeSlotCount` | `userId, unlockId, dyeSlotCount` | 无 | 设置染色槽位数（最小 1，小于 1 或非法值按 1），并置 `ack = 1` |
| `ackItemUnlock` | `userId, unlockId` | 无 | 标记 `ack = 1` 并刷新 `unlocked_at` |
| `deleteItemUnlock` | `userId, unlockId` | 数字 | 删除解锁，返回删除行数 |
| `updateItemUnlockFields` | `userId, unlockId, updates` | 数字 | 更新传入的任意列，返回更新行数 |
| `getItemUnlocksPaginated` | `userId, limit, offset` | 数组 | 按 `unlocked_at` 倒序分页；字段 `unlock_id, unlock_type, source, ack, unlocked_at`；`limit` 默认 20，`offset` 默认 0 |
| `getAllUnlockIds` | `userId` | 数组 | 返回 `[{ unlock_id }]` |

## 字段说明

`item_unlocks` 整行列：`id, user_id, unlock_id, unlock_type, source, ack, dyes, dye_slot_count, upgrade_count, unlocked_at`。

- `dyes` 是 JSON 数组字符串（如 `["(yellow_none,none)"]`）。
- `dye_slot_count` 是槽位数（默认 2），不是 `dyes.length`。
- `ack` 为 0 时客户端会提示「新解锁」。
- 旧文档里的 `syncEmoteUnlockLevels` 与 `getUnlocks / getUnlockCount / addUnlock / hasUnlock / getUnlockIds` 别名已删除，请使用上表中的 `ItemUnlock` 方法名。

## 示例

```js
const unlocks = api.db.itemUnlockRepository;
const row = await unlocks.ensureItemUnlock(userId, 'CharSkyKid_Wing_ClassicOne', 'wing', 'dye', 0);
await unlocks.updateItemUnlockDyes(userId, row.unlock_id, ['(yellow_none,none)']);
await unlocks.updateItemUnlockDyeSlotCount(userId, row.unlock_id, 2);
```
