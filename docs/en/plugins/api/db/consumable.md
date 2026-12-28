# consumableRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Consumable inventory. Access with `api.db.consumableRepository`. Data in `consumables`, one row per player and `consumable_id`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getConsumables` | `userId` | Array | All consumables (including quantity 0): `{ consumable_id, quantity, cooldown_until }`, ordered by id |
| `getConsumablesWithQuantity` | `userId` | Array | Only `quantity > 0`, same fields |
| `getConsumable` | `userId, consumableId` | Row or `null` | Full row |
| `addConsumable` | `userId, consumableId, amount` | Nothing | Add to quantity; inserts when missing |
| `setConsumable` | `userId, consumableId, quantity` | Row | Set quantity (upsert) and return the latest row |
| `removeConsumable` | `userId, consumableId, amount` | Nothing | Subtract from quantity (negative adds; rows are not auto-deleted) |
| `useConsumable` | `userId, consumableId, cooldownUntil` | Nothing | Quantity - 1 and set `cooldown_until` (Unix seconds) |
| `deleteConsumable` | `userId, consumableId` | Number | Delete the row; returns deleted rows |
| `setConsumableQuantity` | `userId, consumableId, quantity, updatedAt` | Number | Set quantity and updated time; returns updated rows |
| `getConsumablesPaginated` | `userId, limit, offset` | Array | Paged by id asc, fields `{ consumable_id, quantity, cooldown_until, updated_at }`; `limit` default 20, `offset` default 0 |
| `countConsumables` | `userId` | Number | Row count (including quantity-0 rows) |
| `getAllConsumableIds` | `userId` | Array | `[{ consumable_id }]` |

Quantity-0 rows are kept on purpose: `get_consumables1` filters `quantity > 0`, while `consume_item1` echoes the row. Full `consumables` columns: `id, user_id, consumable_id, quantity, cooldown_until, created_at, updated_at`.

`upsertConsumable` and `deleteZeroQuantityConsumables` from older docs were removed; use `setConsumable` and `deleteConsumable`.
