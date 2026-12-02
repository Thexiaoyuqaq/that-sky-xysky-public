# pickupStateRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Pickup state. Access with `api.db.pickupStateRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `insertStates` | `userId, items` | Nothing | Batch insert pickup state |
| `getCollectedKeys` | `userId, levelId, periodKeys` | Array | Collected keys for the given periods |
| `isCollected` | `userId, levelId, key, periodKey` | `boolean` | Whether one pickup was collected |
| `getEmitterStats` | `userId, levelId, periodKeys` | Array | Pickup stats for emitters |
| `deletePeriodsNotIn` | `userId, keepPeriodKeys` | Nothing | Delete periods outside the keep list |
