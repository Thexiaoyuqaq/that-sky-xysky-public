# consumableRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Consumables. Access with `api.db.consumableRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getConsumables` | `userId` | Array | All consumables (ID, quantity, cooldown) |
| `getConsumablesWithQuantity` | `userId` | Array | Only entries with quantity above 0 |
| `getConsumable` | `userId, consumableId` | Row or `null` | Full row |
| `addConsumable` | `userId, consumableId, amount` | Nothing | Add to quantity; insert if missing |
| `setConsumable` | `userId, consumableId, quantity` | Row | Set quantity and return the current row |
| `removeConsumable` | `userId, consumableId, amount` | Nothing | Subtract from quantity |
| `upsertConsumable` | `userId, consumableId, quantity, cooldownUntil` | Nothing | Insert or update quantity and cooldown |
| `useConsumable` | `userId, consumableId, cooldownUntil` | Nothing | Subtract 1 and set the cooldown |
| `deleteZeroQuantityConsumables` | `userId, consumableId` | Nothing | Delete rows with quantity at or below 0 |
| `deleteConsumable` | `userId, consumableId` | Number | Delete and return the affected row count |
| `setConsumableQuantity` | `userId, consumableId, quantity, updatedAt` | Number | Set quantity and update time; returns affected rows |
| `getConsumablesPaginated` | `userId, limit, offset` | Array | Page by ID ascending; `limit` defaults to 20, `offset` to 0 |
| `countConsumables` | `userId` | Number | Count |
| `getAllConsumableIds` | `userId` | Array | Returns `[{ consumable_id }]` |
