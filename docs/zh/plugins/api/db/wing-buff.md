# wingBuffRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

光翼 Buff（收集 / 存放 / 转换）。通过 `api.db.wingBuffRepository` 访问。数据在 `wing_buffs` 表，每个玩家的每个 `name` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getWingBuffs` | `userId` | 数组 | 返回全部光翼 Buff：`{ name, collected, deposited, deposit_id, last_conversion }` |
| `collectWingBuff` | `userId, name, inv = 1` | 无 | 收集光翼 Buff：按 `(user_id, name)` 插入或更新；新行 `deposited = 0`、`deposit_id = 0`、`last_conversion = 当前秒`；更新时只改 `collected` 和 `collected_at` |
| `dropWingBuff` | `userId, name` | 无 | 丢弃：`collected = 0, deposited = 0, deposit_id = 0` |
| `depositWingBuff` | `userId, name, depositId` | 无 | 存放：`deposited = 1`，写入 `deposit_id`（合法非负整数，否则写 0）并刷新 `last_conversion` |
| `convertWingBuffs` | `userId` | 数字 | 先统计 `deposited = 1` 的行数，再把该用户所有行 `deposited = 0, collected = 0`，然后把 `name` 以 `s_` 开头的行置为 `collected = 1, deposited = 0, last_conversion = 当前秒`；返回转换前已存放的数量 |
| `addWingBuff` | `userId, name, collectedAt` | 结果 | 插入忽略（`collected = 1, deposit_id = 0, collected_at = collectedAt`） |
| `deleteWingBuff` | `userId, name` | 数字 | 删除记录，返回删除行数 |
| `updateWingBuffFields` | `userId, name, updates` | 数字 | 更新指定字段，返回更新行数 |
| `getWingBuffsPaginated` | `userId, limit, offset` | 数组 | 按 `collected_at` 倒序分页，返回 `{ name, deposit_id, collected_at, collected, deposited }`；`limit` 默认 20，`offset` 默认 0 |
| `countWingBuffs` | `userId` | 数字 | 返回数量 |
| `getAllWingBuffNames` | `userId` | 数组 | 返回 `[{ name }]` |

## 字段说明

- `wing_buffs` 整行列：`id, user_id, name, collected, deposited, deposit_id, last_conversion, collected_at`。
- `collected_at` 是 Unix 秒；`deposit_id` 在 SQLite 下限制为 `0..INT64_MAX`，其他方言为 `0..UINT64_MAX`，越界或非法值写 0。
- 旧文档里的 `getWingBuff`、`batchUpdateWingBuffs` 已删除；取单条用 `getWingBuffs` 过滤，批量改用逐条 `updateWingBuffFields`。

## 示例

```js
const wings = api.db.wingBuffRepository;
await wings.collectWingBuff(userId, 's_wing_base', 1);
await wings.depositWingBuff(userId, 's_wing_base', 100);
const converted = await wings.convertWingBuffs(userId);
```
