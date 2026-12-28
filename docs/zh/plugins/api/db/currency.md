# currencyRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

玩家货币。通过 `api.db.currencyRepository` 访问。数据在 `currency` 表，每个用户一行，每个货币是一个数值列。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCurrency` | `userId` | 行或 `null` | 返回货币整行 |
| `initCurrency` | `userId, initial = {}` | 行或 `null` | 用初始值创建货币行，已存在则忽略；只接受白名单内的货币字段和有限数字；返回当前货币行 |
| `addCurrency` | `userId, field, amount` | 行或 `null` | 给指定字段加值（`amount` 为负数时相当于减，不做余额下限保护），返回最新货币 |
| `deductCurrency` | `userId, field, amount` | `boolean` | 条件扣减：余额足够才扣；`amount <= 0` 或非法直接返回 `false`；余额不足也返回 `false` |
| `setCurrency` | `userId, field, value` | 行或 `null` | 直接设置字段值，返回最新货币 |
| `updateCurrencyMulti` | `userId, updates` | 行或 `null` | 批量加值，`updates` 是 `{ 字段: 增量 }`；空对象不写库，直接返回当前货币 |

## 字段与校验

- `field` 必须是 `currency_defs.json` 里定义的货币字段（`CURRENCY_DEFINITIONS` 的 `dbField`），比如 `candles`、`hearts`、`season_candle`、`prestige`。传错会抛 `[Currency] Invalid currency field: xxx`。
- `updates` 里任意一个字段不合法都会抛异常且不写入。
- `currency` 表除了 `user_id`、`updated_at` 外都是货币列，列由 `data/server/currency_defs.json` 驱动。
- 扣款优先用 `deductCurrency`，保证余额不会为负。

## 示例

```js
const currency = api.db.currencyRepository;
const row = await currency.addCurrency(userId, 'candles', 5);
const ok = await currency.deductCurrency(userId, 'hearts', 3);
if (!ok) api.logger.warn(' hearts 不足');
await currency.updateCurrencyMulti(userId, { candles: -2, hearts: 1 });
```
