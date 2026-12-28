# lootboxRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Lootbox inventory. Access with `api.db.lootboxRepository`. Data in `lootboxes`, one row per player and lootbox type.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getLootboxes` | `userId` | Array | Lootboxes with `quantity > 0`: `[{ lootbox_type, quantity }]` |
| `addLootbox` | `userId, lootboxType, amount = 1` | Array | Add to the quantity; `amount` becomes a non-negative integer (0 / invalid returns the current list); returns the latest `getLootboxes(userId)` |

- `amount` is a delta: reads the current quantity, adds, then writes.
- The `executor` parameter from older docs does not exist; use `api.database.transaction` instead.
