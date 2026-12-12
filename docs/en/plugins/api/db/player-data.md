# playerDataRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Save data, outfit and checkpoints. Access with `api.db.playerDataRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getUserdata` | `userId` | Row or `null` | Player save data |
| `upsertUserdata` | `userId, time, version, data` | Nothing | Insert or update save data |
| `saveUserdataIfNewer` | `userId, time, version, data` | Boolean or result | Write only when `time` is newer |
| `getOutfit` | `userId` | Row or `null` | Outfit |
| `getOutfitsByUserIds` | `userIds` | `Map` | Batch outfit lookup keyed by `user_id` (for friend statues and other multi-player reads) |
| `upsertOutfit` | `userId, outfitData` | Nothing | Insert or update outfit |
| `getCheckpoints` | `userId` | Array | All checkpoints |
| `upsertCheckpoint` | `userId, levelId, levelHash, bstId, states, isFurthest, arcOrder` | Nothing | Insert or update a checkpoint |
| `getCheckpointCount` | `userId` | Number | Checkpoint count |
