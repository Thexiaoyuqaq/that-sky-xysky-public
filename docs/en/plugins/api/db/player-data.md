# playerDataRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Cloud save data, outfits and checkpoints. Access with `api.db.playerDataRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getUserdata` | `userId` | Row or `null` | Full save row: `user_id, time, version, data, updated_at` |
| `saveUserdataIfNewer` | `userId, time, version, data` | Nothing | Compare-and-write: insert when missing, otherwise overwrite only when `time` is `NULL` or less than the given `time` |
| `getOutfit` | `userId` | Row or `null` | `{ outfit_data }`, or `null` when missing |
| `getOutfitsByUserIds` | `userIds` | `Map` | Batch outfits: key `user_id` string, value `outfit_data`; empty array returns an empty `Map` |
| `upsertOutfit` | `userId, outfitData` | Nothing | Insert or update the outfit |
| `getCheckpoints` | `userId` | Array | All checkpoint rows, newest first by `updated_at` |
| `upsertCheckpoint` | `userId, levelId, levelHash, bstId, states, isFurthest, arcOrder` | Nothing | Insert or update by `(user_id, level_id)` |
| `getCheckpointCount` | `userId` | Number | Checkpoint count |

## Fields

- `userdata`: `time` is the client's logical clock (uint32 seconds), not server time; the client only adopts the server save when `server.time > local.time`. The server overwrites only when strictly greater; `time = 0` marks a new client (do not replace it with now).
- `outfits` columns: `user_id, outfit_data, updated_at`; `outfit_data` is a JSON string.
- `checkpoints` columns: `id, user_id, level_id, level_hash, bst_id, states, is_furthest, arc_order, updated_at`.
- `upsertUserdata` from older docs was removed (cloud saves must follow the CAS rule); use `saveUserdataIfNewer`.

## Example

```js
const playerData = api.db.playerDataRepository;
const row = await playerData.getUserdata(userId);
if (!row || row.time < clientTime) {
  await playerData.saveUserdataIfNewer(userId, clientTime, version, data);
}
const outfits = await playerData.getOutfitsByUserIds([a, b, c]); // Map<userId, outfit_data>
```
