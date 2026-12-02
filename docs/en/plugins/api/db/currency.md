# currencyRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Currency. Access with `api.db.currencyRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCurrency` | `userId` | Row or `null` | Full currency row |
| `initCurrency` | `userId, initial = {}` | Row | Create with initial values, ignore if present; returns current currency |
| `addCurrency` | `userId, field, amount` | Row | Add to a field and return current currency |
| `deductCurrency` | `userId, field, amount` | `boolean` | Deduct only when the balance is sufficient |
| `setCurrency` | `userId, field, value` | Row | Set a field and return current currency |
| `updateCurrencyMulti` | `userId, updates` | Row | Add several fields at once and return current currency |

`field` must be a configured currency field such as `candles`, `hearts`, `season_candle` or `prestige`. An unknown field throws.
