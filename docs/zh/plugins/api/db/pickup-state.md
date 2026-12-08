# pickupStateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

拾取状态。通过 `api.db.pickupStateRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | `Set<string>` | 批量插入状态，只返回本次新插入的键；不发放奖励 |
| `getCollectedKeys` | `userId, levelId, periodKeys` | `Set<string>` | 读取指定周期内的收集状态；接受单个周期键或数组，空数组返回空集合 |
| `isCollected` | `userId, levelId, key, periodKey` | `boolean` | 某个拾取物在指定周期内是否已拾取 |
| `getEmitterStats` | `userId, levelId, periodKeys` | `Map` | 返回各发射器的收集量与最大 chunk 序号；需要传入周期键数组 |
| `deletePeriodsNotIn` | `userId, keepPeriodKeys` | 无 | 删除该用户不在保留列表里的状态；空数组或非数组会尝试删除该用户全部拾取状态 |

## 数据格式

- `insertStates` 的 `items` 元素为 `{ levelId, key, periodKey, currencyKey, amount }`。返回集合的键格式为 `levelId|key|periodKey`。
- `getCollectedKeys` 的集合元素格式为 `periodKey|pickupKey`。
- `getEmitterStats` 的键格式为 `periodKey|emitterName|eventName`；值为 `{ collected, lastChunkSeq }`，分别表示 `amount` 合计和最大 chunk 序号。传空数组或非数组返回空 `Map`。
- 内置逻辑使用 `levelId = 0` 保存全局拾取物的共享状态。仓库使用传入的周期键，不自动计算日界。
- `deletePeriodsNotIn` 不会向调用方抛出删除异常；没有返回值不代表删除成功。
