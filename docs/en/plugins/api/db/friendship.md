# friendshipRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Friendships, abilities, constellation pages and blocking. Access with `api.db.friendshipRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getFriends` | `userId` | Array | Friends with usernames; `abilities` / `hints` are parsed into arrays |
| `getFriendship` | `userId, friendId` | Row or `null` | One direction of a friendship |
| `getFriendCount` | `userId` | Number | Total friends, including soft-deleted |
| `getActiveFriendCount` | `userId` | Number | Friends not soft-deleted |
| `getOnlineFriends` | `userId` | Array | Friends online in the last 5 minutes and their level |
| `isOnline` | `userId` | `boolean` | Online within the last 5 minutes |
| `addFriend` | `userId, friendId, customName?` | Nothing | Insert or update a friendship and nickname |
| `setFriendName` | `userId, friendId, customName` | Nothing | Set the friend nickname |
| `softDeleteFriend` | `userId, friendId` | Nothing | Soft-delete (keeps the constellation star; the statue carries `local_soft_deleted`) |
| `restoreFriend` | `userId, friendId` | Nothing | Restore and add back to the constellation |
| `areFriends` | `userId1, userId2` | `boolean` | Both directions must be active and unblocked |
| `hasMutualFriendship` | `userId1, userId2` | `boolean` | Checks that both rows exist, regardless of soft-delete or block flags |
| `getBlockedFriends` | `userId` | Array | Only users blocked by `userId`, as `{ blocked_user_id, created_at }` entries |
| `getBlockedRelationIds` | `userId` | Array | IDs of users with a block in either direction; an ID may appear twice if both users blocked each other |
| `getReverseFriendship` | `userId, friendId` | Row or `null` | The other side's friendship row |
| `getFriendedBy` | `userId` | Array | Users who added this player |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | Friends present in both constellation pages |
| `setAbilities` | `userId, friendId, abilities = [1, 2, 9, 10, 19]` | Nothing | Set abilities, sorted and stored as JSON |
| `setRelationshipLevel` | `userId, friendId, level` | Nothing | Set relationship level, minimum 0 |
| `getAbilities` | `userId, friendId` | Array | Ability list |
| `getHints` | `userId, friendId` | Array | Unacknowledged ability indicators for this direction, distinct from the unlocked ability list |
| `addAbility` | `userId, friendId, ability` | Nothing | Add one specified ability to `userId → friendId`; add a hint only if the ability is new |
| `addAbilities` | `userId, friendId, abilities` | Nothing | Add the specified abilities to `userId → friendId`; add hints only for new abilities |
| `checkAbilityUnlock` | `userId, friendId, ability` | `boolean` | Whether the ability is unlocked |
| `removeAbilitiesEverywhere` | `abilityIds` (array of IDs) | Number | Remove the given IDs from `abilities` and `hints` across all friendships. Returns the number of changed rows, counting each direction separately, or `0` if no valid IDs were supplied |
| `deleteRelationshipHint` | `userId, friendId, hintType` | Nothing | Remove one hint |
| `getFriendIds` | `userId` | Array | Friend IDs |
| `getFriendsByIds` | `userId, playerIds` | Array | Batch lookup with block and soft-delete flags for both directions and each friend's username |
| `getActiveFriendIdsAmong` | `userId, playerIds` | `Set` | Filter to friends not soft-deleted or blocked by `userId`; IDs are lowercase |
| `getMutualActiveFriendIdsAmong` | `userId, playerIds` | `Set` | Filter the given IDs to friendships that are active and unblocked in both directions |
| `getFriendStatuesData` | `userId, maxFriends` | Array | Return relationship data for statues, excluding users blocked by `userId` but keeping users who blocked `userId`; does not fetch outfits |
| `getFriendStatueRow` | `userId, friendId` | Row or `null` | Get relationship details for one friend, with flags for both directions; does not filter by block or soft-delete status or fetch an outfit |
| `checkExistingFriendship` | `userId, friendId` | Row or `null` | Look up the `userId → friendId` row only |
| `createFriendshipBidirectional` | `userId, friendId, nickname1, nickname2` | Nothing | Create both directions without granting default abilities or hints; preserves existing abilities and hints |
| `softDeleteFriendBidirectional` | `userId, friendId` | Nothing | Soft-delete both directions |
| `restoreFriendBidirectional` | `userId, friendId` | Nothing | Restore both directions |
| `getAllFriendships` | `userId` | Array | Active rows where the player is either side |
| `getAllFriendships2` | `userId` | Array | Active rows owned by the player (ID and nickname) |
| `getFriendConstellationPage` | `userId` | Row or `null` | The friend constellation page |
| `upsertFriendConstellationPage` | `userId, pageData` | Nothing | Insert or update the constellation page |
| `replaceFriendConstellationPages` | `userId, pages` | Nothing | Replace all constellation pages |
| `addFriendToConstellation` | `userId, friendId, options?` | Nothing | Add a friend to the constellation |
| `removeFriendFromConstellation` | `userId, friendId, options?` | Nothing | Remove a friend from the constellation |
| `setHints` | `userId, friendId, hints` | Nothing | Set the hint list |
| `setAbilitiesAndHints` | `userId, friendId, abilities, hints` | Nothing | Set abilities and hints together |
| `getMutualFriends` | `userId` | Array | Mutual friends |
| `getFriendshipWithUsername` | `userId, friendId` | Row or `null` | Friendship row plus username |
| `setFriendBlocked` | `userId, friendId, blocked` | `boolean` | Update only the `userId → friendId` block flag; returns `false` if that row does not exist |
| `isUserBlocked` | `userId, targetId` | `boolean` | Whether `userId` blocked `targetId` |
| `getActiveFriendIds` | `userId` | Array | Friend IDs not soft-deleted and not blocked |
| `getConstellationFriendIds` | `userId` | Array | Friend IDs displayable in the constellation / statues: only "blocked by me" is excluded; deleted and blocked-by-them relations stay |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | Filter the given IDs to displayable friends (lowercase match) |
| `getFriendDisplayCount` | `userId` | Number | The friend total shown to the client: excludes "blocked by me", includes deleted |
| `getFriendGistRows` | `userId` | Array | Rows for the friend gist (excludes "blocked by me", includes deleted), used by `get_all_friend_gist` |
| `getChatSuppressedRelationIds` | `userId, candidateIds` | `Set` | Users who cannot see each other's chat: any block / delete / mute in either direction matches |
| `setFriendMute` | `userId, friendId, muted` | `boolean` | Set the friend mute switch; returns `false` when the friendship does not exist |
| `clearFriendshipBlockAndDeleteBidirectional` | `userId, friendId` | Nothing | Clear block and soft-delete flags in both directions (used when re-adding via invite) |
| `reconcileFriendConstellationPages` | `userId, options?` | Array | Clean the constellation pages: remove entries for unfriended / blocked friends, repair broken nodes, never auto-fills |

## Creating friendships and granting abilities

`createFriendshipBidirectional` no longer accepts a fifth argument for abilities. If a plugin only needs to create the friendship, this call is enough. To grant abilities as well, call `addAbilities` explicitly for each direction in the same transaction:

```js
const friendships = api.db.friendshipRepository;
const abilityIds = [1, 2, 9, 10, 19];

await api.database.transaction(async () => {
  await friendships.createFriendshipBidirectional(userId, friendId, nicknameForFriend, nicknameForUser);
  await friendships.addAbilities(userId, friendId, abilityIds);
  await friendships.addAbilities(friendId, userId, abilityIds);
});
```

`api.db.friendshipRepository.addAbility` and `addAbilities` neither expand `give_also` nor write the reverse row automatically. Recursive expansion belongs to the game's internal `Friend.addAbilities` helper, not the plugin repository API. To apply the same rules, read the definitions with `api.staticData.getRelationshipAbilityById(id)`, expand and deduplicate the IDs, then pass the final list to the repository. Regranting an ability does not restore an acknowledged hint.

## Block direction and online status

- `getFriendsByIds`, `getFriendStatuesData`, and `getFriendStatueRow` expose `blocked` for an outgoing block and `they_blocked` for an incoming block. `they_blocked` is `null` if there is no reverse row. `local_blocked` is the client response field for an incoming block, not a repository field.
- `getOnlineFriends` is a database query based on recent activity, not the WebSocket presence list returned by `/account/get_online_friends`. To exclude blocks in either direction, build a `Set` from the result of `getBlockedRelationIds` and filter the query results.
