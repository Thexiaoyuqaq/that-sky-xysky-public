# lootboxRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Lootboxes. Access with `api.db.lootboxRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getLootboxes` | `userId` | Array | Lootbox rows for the player |
| `addLootbox` | `userId, lootboxType, amount = 1, executor?` | Nothing | Add lootboxes; `executor` accepts a transaction executor |
