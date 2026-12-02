# wingBuffRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Wing buffs. Access with `api.db.wingBuffRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getWingBuffs` | `userId` | Array | All wing buffs |
| `getWingBuff` | `userId, name` | Row or `null` | Lookup by name |
| `collectWingBuff` | `userId, name, inv = 1` | Nothing | Collect a wing buff |
| `dropWingBuff` | `userId, name` | Nothing | Drop one |
| `depositWingBuff` | `userId, name, depositId` | Nothing | Deposit one |
| `batchUpdateWingBuffs` | `userId, names, updates` | Nothing | Batch update |
| `convertWingBuffs` | `userId` | Nothing | Convert wing buffs |
| `addWingBuff` | `userId, name, collectedAt` | Nothing | Add a record |
| `deleteWingBuff` | `userId, name` | Nothing | Delete a record |
| `updateWingBuffFields` | `userId, name, updates` | Nothing | Update the given fields |
| `getWingBuffsPaginated` | `userId, limit, offset` | Array | Page through records |
| `countWingBuffs` | `userId` | Number | Count |
| `getAllWingBuffNames` | `userId` | Array | All names |
