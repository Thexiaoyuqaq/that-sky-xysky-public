# stageRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Stage / apartment documents and status (`/service/stage/*`). Access with `api.db.stageRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getStageDocument` | `userId, stageId, levelId = null` | Row or `null` | Full stage document row; exact `levelId` match when given, otherwise the newest row (`updated_at` desc) |
| `setStageDocument` | `userId, stageId, levelId, revision` | `{ row, accepted }` | Save the document; `revision` is `{ sequence, version, propsCount, stageJson }`; when the stored `sequence` is greater it does not overwrite (still returns `{ row: current, accepted: true }`); new rows use insert-ignore; runs in a transaction |
| `updateApartmentStatus` | `userId, ownerId, welcomeLevel` | Nothing | Player enters `ownerId`'s apartment: `in_apartment = 1`, records the welcome level |
| `leaveApartment` | `userId` | Nothing | Leave: `owner_id` / `welcome_level` null, `in_apartment = 0` |
| `getFriendsInApartments` | `userId, updatedAfter` | Array | Friends still in an apartment with `updated_at >= updatedAfter` (Unix seconds), up to 150 items `{ friend_id, nickname }` |

## Fields

- Full `stage_documents` columns: `id, user_id, stage_id, level_id, sequence, version, props_count, stage_json, updated_at`.
- Full `apartment_status` columns: `user_id, owner_id, welcome_level, in_apartment, updated_at`.
- `getFriendsInApartments` only joins friends with `soft_deleted = 0`; `nickname` prefers the friend nickname, then `users.username`, then `'新朋友'`.

## Example

```js
const stage = api.db.stageRepository;
const doc = await stage.getStageDocument(ownerId, stageId, levelId);
await stage.updateApartmentStatus(userId, ownerId, 'friends_only');
const inApartments = await stage.getFriendsInApartments(userId, Math.floor(Date.now() / 1000) - 600);
```
