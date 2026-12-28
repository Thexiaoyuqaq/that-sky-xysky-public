# pickupStateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家拾取状态（周期内是否已拾取）。通过 `api.db.pickupStateRepository` 访问。数据在 `pickup_states` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | `Set<string>` | 批量写入状态，只返回本次新插入的键；不发放奖励；`items` 为空返回空集合 |
| `getCollectedKeys` | `userId, levelId, periodKeys` | `Set<string>` | 读取指定周期内的已拾取键；`periodKeys` 接受单个键或数组，空数组返回空集合 |
| `getEmitterStats` | `userId, levelId, periodKeys` | `Map` | 统计 `pickup_key` 以 `emitter:` 开头的发射器记录；只接受数组，空数组或非数组返回空 `Map` |

## 数据格式

- `insertStates` 的 `items` 元素为 `{ levelId, key, periodKey, currencyKey, amount }`；`levelId` 转成数字，缺省 0；`key` 存为 `pickup_key`；已存在（同 user/level/key/period）则跳过；并发唯一键冲突也忽略。返回集合的键格式为 `levelId|key|periodKey`。
- `getCollectedKeys` 的集合元素格式为 `periodKey|pickupKey`。
- `getEmitterStats` 的键格式为 `periodKey|emitterName|eventName`，值 `{ collected, lastChunkSeq }`：`collected` 是 `amount` 合计，`lastChunkSeq` 取 `emitter:<emitterName>:<eventName>:<seq>:...` 第 4 段的最大整数（无有效序号为 `-1`）；只有分段数 ≥ 5 的键才计入。
- 内置逻辑使用 `levelId = 0` 保存全局拾取物的共享状态。仓库使用传入的周期键，不自动计算日界。
- `pickup_states` 整行列：`id, user_id, level_id, pickup_key, period_key, currency_key, amount, collected_at`。
- 旧文档里的 `isCollected`、`deletePeriodsNotIn` 已删除。

## 示例

```js
const pickup = api.db.pickupStateRepository;
const inserted = await pickup.insertStates(userId, [
  { levelId: 0, key: 'candle_1', periodKey: '2026-12-28', currencyKey: 'candles', amount: 1 },
]);
const keys = await pickup.getCollectedKeys(userId, 0, ['2026-12-28']);
if (!keys.has('2026-12-28|candle_1')) { /* 未拾取 */ }
```
