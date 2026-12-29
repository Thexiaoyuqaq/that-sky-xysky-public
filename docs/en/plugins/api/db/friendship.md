# friendshipRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Both-direction friendship rows: blocking, muting, soft delete, abilities and hint dots. Access with `api.db.friendshipRepository`.

Constellation page (star chart) operations moved to [friendConstellationRepository](friend-constellation.md).

## Relationship model

The `friendships` table stores **one row per (owner, friend)**: `(user_id, friend_id)` is the key, `user_id` owns the row and `friend_id` is the other player. Every setter changes only the `userId → friendId` direction unless the method name contains `Bidirectional`.

Row columns (`selectAll` / query results):

| Column | Meaning |
| --- | --- |
| `user_id, friend_id` | Relationship key |
| `custom_name` | Nickname this user set for the friend |
| `relationship_level` | Relationship level, integer, min 0 |
| `created_at` | Created time (Unix seconds) |
| `abilities` | JSON array string of unlocked ability IDs; falls back to `[1, 2, 9, 10, 19]` when unparsable |
| `hints` | JSON array string of unacknowledged hint IDs |
| `given / recvd` | Whether heart light was given / received |
| `soft_deleted` | Soft deleted (0/1) |
| `blocked` | Blocked by me (0/1) |
| `mute` | Muted by me (0/1) |

Queries with reverse state (`getFriends`, `getFriendsByIds`, `getFriendStatuesData`, `getFriendStatueRow`) add:

| Column | Meaning |
| --- | --- |
| `they_soft_deleted` | Whether they soft-deleted me (`null` when there is no reverse row) |
| `they_blocked` | Whether they blocked me (`null` when there is no reverse row) |
| `username` | Their username from `users` |
| `player_badge_type` | Their badge type |

## Query methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getFriends` | `userId` | Array | All rows in my direction (including deleted and blocked) with reverse state and username; ordered by `created_at, friend_id`, deduplicated by `friend_id` |
| `getFriendsByIds` | `userId, playerIds` | Array | Limited to the given IDs; excludes soft-deleted friendships in either direction. Blocked rows can still be returned, with direction shown by `blocked` / `they_blocked`; `[]` when empty |
| `getFriendStatuesData` | `userId, maxFriends` | Array | For statues: only my rows with `blocked = 0 AND soft_deleted = 0` (blocked or self-deleted friends are omitted); friends who deleted / blocked me are still returned (`they_*` visible); default limit 150 (max 150); no outfit lookup |
| `getFriendStatueRow` | `userId, friendId` | Row or `null` | One friend row with reverse state. Returns `null` for my own block or soft delete; their block or soft delete does not hide the row |
| `getFriendship` | `userId, friendId` | Row or `null` | Raw row in my direction; `abilities` / `hints` parsed to arrays |
| `getReverseFriendship` | `userId, friendId` | Row or `null` | The other side's row, i.e. `getFriendship(friendId, userId)` |
| `getFriendshipWithUsername` | `userId, friendId` | Row or `null` | My non-soft-deleted row plus `username` (joined `users` row of `user_id`) |
| `getMutualFriends` | `userId` | Array | Active mutual friends: neither side soft-deleted, my side unblocked; fields `user_id, username, steam_id, custom_name, created_at` |
| `getFriendGistRows` | `userId` | Array | Friend gist: excludes only "blocked by me", **includes deleted**; fields `friend_id, custom_name, mute, blocked, soft_deleted` |
| `getFriendDisplayCount` | `userId` | Number | Friend count shown by the client: my rows with `blocked = 0 AND soft_deleted = 0` |
| `getFriendedBy` | `userId` | Array | Users who added me as a friend, neither side blocked, they did not soft-delete me; fields `user_id, custom_name, username` |
| `getBlockedFriends` | `userId` | Array | Users I blocked, `{ blocked_user_id, created_at }`, ordered by `created_at` asc |
| `getAllFriendships` | `userId` | Array | My non-soft-deleted rows, fields `user_id, friend_id, custom_name, soft_deleted, blocked` |

Older docs listed `getFriendCount`, `getActiveFriendCount`, `getOnlineFriends`, `getFriendIds`, `getActiveFriendIds`, `getActiveFriendIdsAmong`, `addFriend`, `softDeleteFriend`, `restoreFriend`, `getBlockedRelationIds`, `checkExistingFriendship`, `getAllFriendships2`, `isUserBlocked`, `setAbilities` and `addAbility`; they have all been removed. For online friends, intersect your friend list with `api.ws.getOnlineUserIds()`; for the friend count, use `getFriendDisplayCount`.

## Predicates

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `areFriends` | `userId1, userId2` | `boolean` | Both rows exist and both have `soft_deleted = 0, blocked = 0` |
| `hasMutualFriendship` | `userId1, userId2` | `boolean` | Whether both rows exist, regardless of block or delete |
| `isOnline` | `userId` | `boolean` | `player_status.is_online = 1` and `last_seen` within 5 minutes |
| `getMutualActiveFriendIdsAmong` | `userId, playerIds` | `Set` | Among the given IDs, friends active and unblocked in both directions (original-case strings) |
| `getChatSuppressedRelationIds` | `userId, candidateIds` | `Set` | Among the candidates, users who cannot see each other's chat with `userId`: any `blocked / soft_deleted / mute` in either direction; excludes `userId` itself; returned IDs are lowercased without the `:hash` suffix |
| `isChatSuppressed` | `userId, otherId` | `boolean` | Single-pair version: whether either direction has block / soft-delete / mute between the two users |
| `checkAbilityUnlock` | `userId, friendId, ability` | `boolean` | Whether I have the ability on this friend; `ability` must match the stored number type (pass a number) |
| `getAbilities` | `userId, friendId` | Array | My unlocked ability ID array; `[]` when missing or unparsable |
| `getHints` | `userId, friendId` | Array | My unacknowledged ability hint ID array (distinct from unlocked abilities) |

## Write methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `setFriendName` | `userId, friendId, customName` | Nothing | Set the nickname; creates the row when missing |
| `setFriendBlocked` | `userId, friendId, blocked` | `boolean` | Set the block flag in my direction only; `false` when the row does not exist |
| `setFriendMute` | `userId, friendId, muted` | `boolean` | Set the mute flag in my direction only; `false` when the row does not exist |
| `setFriendSoftDeleted` | `userId, friendId, deleted` | `boolean` | Set the soft-delete flag in my direction only; `false` when the row does not exist |
| `setRelationshipLevel` | `userId, friendId, level` | Nothing | Set the relationship level; negative or invalid becomes 0; creates the row when missing |
| `deleteRelationshipHint` | `userId, friendId, hintType` | Nothing | Remove one ID from `hints` |
| `addAbilities` | `userId, friendId, abilities` | Nothing | Append ability IDs (as integers, deduplicated, ascending); new abilities are also added to `hints`; existing abilities do not restore hints; creates the row when missing |
| `setAbilitiesAndHints` | `userId, friendId, abilities, hints` | Nothing | Overwrite both arrays (`JSON.stringify` as given, no sort / dedupe) |
| `setHints` | `userId, friendId, hints` | Nothing | Overwrite the hint array |
| `removeAbilitiesEverywhere` | `abilityIds` | Number | Remove the given IDs from `abilities` and `hints` in **all** friendship rows; returns changed rows (each direction counts); `0` when no valid IDs |
| `createFriendshipBidirectional` | `userId, friendId, nickname1, nickname2` | Nothing | Create both directions with `given = recvd = 1`, `relationship_level = 1`, `soft_deleted = 0`; new rows get `blocked = 0`. Existing rows only update `custom_name` and `soft_deleted` (abilities, hints, block etc. are kept). `nickname1` is `userId`'s nickname for `friendId`, `nickname2` the reverse; an existing `custom_name` is kept. If the previous row was "only soft-deleted" (`soft_deleted = 1` and `blocked != 1`), the other side is added back to the constellation page |
| `softDeleteFriendBidirectional` | `userId, friendId` | Nothing | Soft-delete both directions; creates rows when missing |
| `restoreFriendBidirectional` | `userId, friendId` | Nothing | Clear `soft_deleted` in both directions and add both back to their constellation pages |
| `clearFriendshipBlockAndDeleteBidirectional` | `userId, friendId` | Nothing | Clear `blocked` and `soft_deleted` in both directions (existing rows only, no insert) |

`addAbility` / `setAbilities` were removed: use `addAbilities(userId, friendId, [ability])` for a single ability, and `setAbilitiesAndHints` (or read-then-write) to overwrite.

## Creating friendships and granting abilities

`createFriendshipBidirectional` no longer accepts an ability argument and does not write the reverse side automatically. To grant abilities too, call `addAbilities` explicitly per direction in the same transaction:

```js
const friendships = api.db.friendshipRepository;
const abilityIds = [1, 2, 9, 10, 19];

await api.database.transaction(async () => {
  await friendships.createFriendshipBidirectional(userId, friendId, nicknameForFriend, nicknameForUser);
  await friendships.addAbilities(userId, friendId, abilityIds);
  await friendships.addAbilities(friendId, userId, abilityIds);
});
```

`addAbilities` neither reads `give_also` nor expands related abilities; to apply the same rules, read definitions with `api.staticData.getRelationshipAbilityById(id)` and expand / deduplicate yourself. Regranting an ability does not restore an acknowledged hint.

## Block direction and delete semantics

- `blocked` in query rows is always "I blocked them", `they_blocked` is "they blocked me"; `soft_deleted` / `they_soft_deleted` likewise, `they_*` is `null` without a reverse row.
- `local_blocked` / `local_soft_deleted` are client response field names, not repository fields.
- Friend list scope: `getFriendGistRows` excludes only "blocked by me" and includes deleted; `getFriendStatuesData` excludes "blocked by me" and "deleted by me"; `getFriendDisplayCount` excludes both.
- Soft delete keeps the star slot on the star chart; `createFriendshipBidirectional` / `restoreFriendBidirectional` add the friend back when appropriate, see [friendConstellationRepository](friend-constellation.md).

## Example

```js
const friends = api.db.friendshipRepository;
const list = await friends.getFriendStatuesData(userId, 150);
const blocked = await friends.getBlockedFriends(userId);
const ok = await friends.setFriendMute(userId, friendId, true);
const abilities = await friends.getAbilities(userId, friendId);
```
