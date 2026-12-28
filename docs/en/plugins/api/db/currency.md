# currencyRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Player currency. Access with `api.db.currencyRepository`. Data in `currency`, one row per user, one numeric column per currency.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCurrency` | `userId` | Row or `null` | Full currency row |
| `initCurrency` | `userId, initial = {}` | Row or `null` | Create the row with initial values (insert-ignore); only whitelisted currency fields with finite numbers are accepted; returns the current row |
| `addCurrency` | `userId, field, amount` | Row or `null` | Add to a field (negative subtracts without a floor check); returns the latest row |
| `deductCurrency` | `userId, field, amount` | `boolean` | Conditional deduct: only when the balance suffices; `amount <= 0` or invalid returns `false`; insufficient balance returns `false` |
| `setCurrency` | `userId, field, value` | Row or `null` | Set a field; returns the latest row |
| `updateCurrencyMulti` | `userId, updates` | Row or `null` | Add several fields at once, `updates` is `{ field: delta }`; an empty object returns the current row without writing |

## Fields and validation

- `field` must be a currency field defined in `currency_defs.json` (`dbField` of `CURRENCY_DEFINITIONS`), e.g. `candles`, `hearts`, `season_candle`, `prestige`. An unknown field throws `[Currency] Invalid currency field: xxx`.
- Any invalid key in `updates` throws and nothing is written.
- The `currency` table holds `user_id`, `updated_at` and the currency columns driven by `data/server/currency_defs.json`.
- Prefer `deductCurrency` for spending so the balance never goes negative.

## Example

```js
const currency = api.db.currencyRepository;
const row = await currency.addCurrency(userId, 'candles', 5);
const ok = await currency.deductCurrency(userId, 'hearts', 3);
if (!ok) api.logger.warn('not enough hearts');
await currency.updateCurrencyMulti(userId, { candles: -2, hearts: 1 });
```
