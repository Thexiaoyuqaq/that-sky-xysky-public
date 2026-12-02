# currencyRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

货币。通过 `api.db.currencyRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCurrency` | `userId` | 行或 `null` | 返回货币整行 |
| `initCurrency` | `userId, initial = {}` | 行 | 用初始值创建货币行，已存在则忽略；返回当前货币 |
| `addCurrency` | `userId, field, amount` | 行 | 给指定字段加值，返回最新货币 |
| `deductCurrency` | `userId, field, amount` | `boolean` | 余额足够才扣减 |
| `setCurrency` | `userId, field, value` | 行 | 直接设置字段值，返回最新货币 |
| `updateCurrencyMulti` | `userId, updates` | 行 | 批量加值，返回最新货币 |

`field` 必须是配置里定义的货币字段，比如 `candles`、`hearts`、`season_candle`、`prestige`。传错会抛异常。
