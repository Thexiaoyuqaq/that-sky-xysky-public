# forgeRateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Forge rates. Access with `api.db.forgeRateRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getForgeRates` | `userId` | Row or `null` | Full forge rate row |
| `initForgeRates` | `userId` | Row | Create if missing and return the current row |
| `resetForgeRates` | `userId` | Row | Reset daily candles, daily wax, level and reset time |
