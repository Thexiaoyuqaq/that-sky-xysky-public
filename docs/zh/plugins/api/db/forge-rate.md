# forgeRateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

锻造速率来源（每日上限 / 重置）的状态。通过 `api.db.forgeRateRepository` 访问。数据在 `forge_rate_sources` 表，每个玩家的每个 `source_type` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getAll` | `userId` | 数组 | 返回该玩家全部来源行（整行） |
| `ensureSources` | `userId, sourceTypes, now = 当前时间（TimeHelper）` | 无 | 为缺少的来源插入初始行：`daily_collected = 0`、`reset_acknowledged = 1`、`last_reset = 当天起点`；已存在则忽略 |
| `rolloverSources` | `userId, sourceTypes, now = 当前时间` | 无 | 跨日重置：先把「不是今天」的行 `reset_acknowledged` 置 0（仅当 `daily_collected > 0`），再把它们 `daily_collected` 清零、`last_reset` 设为当天起点 |
| `applyCollections` | `userId, amounts, now = 当前时间` | 无 | `amounts` 是 `{ sourceType: amount }`；`amount > 0` 时累加当天收集量：当天已有行累加，跨天或不存在则覆盖为 `amount` 并写当天 `last_reset`；`reset_acknowledged` 置 1 |
| `acknowledgeResets` | `userId, sourceTypes, now = 当前时间` | 无 | 把过期来源的 `daily_collected` 清零（不重置 `last_reset`），并把给定来源全部标记 `reset_acknowledged = 1` |

## 说明

- `sourceTypes` 可为单个字符串或数组，方法内部会去重、过滤空值。
- `ensureSources`、`rolloverSources`、`applyCollections`、`acknowledgeResets` 的 `now` 都是 **Unix 秒**（与 `Time.now()` 一致）；省略时取 `Time.now()`。仓库里没有按日期取「当前秒」的导出，需要自定义时间就传 Unix 秒。
- 「过期 / 不是今天」的判定：`last_reset` 为 `NULL`、早于当天起点或晚于等于次日起点；当天区间由 `Time.getDayStart(now)` / `Time.getNextDayStart(now)` 按 `game.dailyResetTimeZone` 计算。
- `forge_rate_sources` 行列：`id, user_id, source_type, daily_collected, reset_acknowledged, last_reset`。
- 旧文档里的 `getForgeRates`、`initForgeRates`、`resetForgeRates` 全部已删除。

## 示例

```js
const forge = api.db.forgeRateRepository;
const sourceTypes = ['example_source'];
await forge.ensureSources(userId, sourceTypes);
await forge.rolloverSources(userId, sourceTypes);
await forge.applyCollections(userId, { example_source: 5 });
const rows = await forge.getAll(userId);
```
