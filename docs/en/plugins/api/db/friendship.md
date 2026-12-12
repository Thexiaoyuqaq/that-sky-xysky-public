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
| `getBlockedFriends` | `userId` | Array | Blocked friends |
| `getBlockedRelationIds` | `userId` | Array | Users with a block relation in either direction |
| `getReverseFriendship` | `userId, friendId` | Row or `null` | The other side's friendship row |
| `getFriendedBy` | `userId` | Array | Users who added this player |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | Friends present in both constellation pages |
| `setAbilities` | `userId, friendId, abilities = [1, 2, 9, 10, 19]` | Nothing | Set abilities, sorted and stored as JSON |
| `setRelationshipLevel` | `userId, friendId, level` | Nothing | Set relationship level, minimum 0 |
| `getAbilities` | `userId, friendId` | Array | Ability list |
| `getHints` | `userId, friendId` | Array | Hint list |
| `addAbility` | `userId, friendId, ability` | Nothing | Add one ability and sync it to hints |
| `addAbilities` | `userId, friendId, abilities` | Nothing | Add several abilities and sync them to hints |
| `checkAbilityUnlock` | `userId, friendId, ability` | `boolean` | Whether the ability is unlocked |
| `removeAbilitiesEverywhere` | `abilityIds` (array of IDs) | Number | Remove the given IDs from `abilities` and `hints` across all friendships. Returns the number of changed rows, counting each direction separately, or `0` if no valid IDs were supplied |
| `deleteRelationshipHint` | `userId, friendId, hintType` | Nothing | Remove one hint |
| `getFriendIds` | `userId` | Array | Friend IDs |
| `getFriendsByIds` | `userId, playerIds` | Array | Batch lookup with the other side's soft-delete state and username |
| `getActiveFriendIdsAmong` | `userId, playerIds` | Array | Filter the given IDs to active friends |
| `getMutualActiveFriendIdsAmong` | `userId, playerIds` | Array | Filter to mutual active friends |
| `getFriendStatuesData` | `userId, maxFriends` | Array | Friend statue display data with level, abilities, username and badge |
| `checkExistingFriendship` | `userId, friendId` | Row or `null` | Returns the row if either direction exists |
| `createFriendshipBidirectional` | `userId, friendId, nickname1, nickname2, temp_abilities = [...]` | Nothing | Create both directions with default abilities and nicknames |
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
| `setFriendBlocked` | `userId, friendId, blocked` | Nothing | Set the blocked flag |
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
