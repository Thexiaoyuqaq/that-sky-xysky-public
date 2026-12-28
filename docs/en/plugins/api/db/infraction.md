# infractionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Infraction records. Access with `api.db.infractionRepository`. Data in `infractions`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getActiveInfractions` | `userId` | Array | The user's `status = 'active'` rows that are not expired (`expires_at` null or greater than now) |
| `getAllActiveInfractions` | — | Array | All active, unexpired infractions |
| `getActiveInfractionsMany` | `userIds` | Object | `{ [userId]: rows }`; every requested id has an entry (empty array when none) |
| `getAllInfractions` | — | Array | All infractions, newest first by `created_at` |
| `getInfractionById` | `id` | Row or `null` | By id (ignores state and expiry) |
| `createInfraction` | `userId, infractionType, reason, createdAt, expiresAt, extra = {}` | Nothing | Insert an `active` infraction; `extra` supports `access_type / client_reason / total_points / reference_id` |
| `updateInfraction` | `id, fields = {}` | Nothing | Update whitelisted fields only: `infraction_type, reason, expires_at, access_type, client_reason, total_points, reference_id`; returns immediately when nothing to update |
| `revokeInfraction` | `id` | `boolean` | Set an active infraction to `revoked`; whether a row changed |
| `getActiveInfractionById` | `id` | Row or `null` | Active infraction by id (no expiry check), returns only `{ user_id }` |

## Fields

Full `infractions` columns: `id, user_id, infraction_type, reason, status, access_type, client_reason, total_points, reference_id, created_at, expires_at`.

- `status`: `active` / `revoked`.
- `expires_at` is Unix seconds, `NULL` means permanent; `created_at` / `expires_at` are passed by the caller.
- The client only understands feature-level `access_type` (`login / multiplayer / chat / ...`); `infraction_type` is the admin-side category.

## Example

```js
const inf = api.db.infractionRepository;
await inf.createInfraction(userId, 'mute', 'ingame_abuse', Math.floor(Date.now() / 1000), 0, { access_type: 'chat' });
const active = await inf.getActiveInfractions(userId);
```
