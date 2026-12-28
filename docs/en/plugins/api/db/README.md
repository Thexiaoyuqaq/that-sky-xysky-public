# Database repositories

[Plugins](../../README.md) › [API](../README.md) › Database repositories

`api.db` is the repository collection. This index lists **42 repositories and 350 methods**. Every repository is a singleton, and every public method is `async` and returns a Promise (methods starting with `_` are internal and not listed).

All methods live in `src/modules/database/repositories/*.js`; the "Methods" table in each repository page lists every public method of that repository.

## Conventions

- `?` in a parameter list means optional; `x = default` shows the behavior when omitted.
- To group writes in one transaction, call the repository methods inside `api.database.transaction(async () => { ... })`. They automatically use the current transaction; **do not** pass an `executor` argument (no repository has one).
- "Row" means a single object; see each method's return type for a missing row (for example `null`).
- "Array" means a list; see each method for its element fields.
- Always `await` these calls.
- Time fields are Unix seconds unless a method says milliseconds.
- User IDs may carry a `:hash` suffix; prefix-matching methods automatically match `LIKE 'uuid%'`.

## Usage

```js
const user = await api.db.userRepository.getUser(userId);
const currency = await api.db.currencyRepository.addCurrency(userId, 'candles', 5);

// group writes across repositories in one transaction
await api.database.transaction(async () => {
  await api.db.currencyRepository.deductCurrency(userId, 'hearts', 3);
  await api.db.friendshipRepository.createFriendshipBidirectional(userId, friendId, 'new friend', 'new friend');
});
```

## Find a repository

| I want to... | Use |
| --- | --- |
| Read profiles, change a username, list all players | `userRepository` |
| Read or write third-party account bindings | `userBindRepository` |
| Add candles, deduct hearts, set currency | `currencyRepository` |
| List friends, nicknames, block, mute, soft delete | `friendshipRepository` |
| Read or write star-chart / constellation pages | `friendConstellationRepository` |
| Followers / followed lists | `followerRepository` |
| Send mail, count unread, admin messages | `messageRepository` |
| Read quests, change state, completion history | `questRepository` |
| Post to the social feed, curated feeds, comments | `socialFeedRepository` |
| Like, hide, report posts, super likes | `socialFeedInteractionRepository` |
| Pen pal messages (SocialFeedPenpal) | `socialFeedPenpalRepository` |
| Legacy pen pal tables | `penpalRepository` |
| Read or grant buffs | `buffRepository` |
| Check infractions, create / revoke bans | `infractionRepository` |
| Read orders, complete purchases, purchase history | `commerceRepository` |
| Consumable inventory | `consumableRepository` |
| Item unlocks, dye | `itemUnlockRepository` |
| World unlocks | `worldUnlockRepository` |
| Collectibles | `collectibleRepository` |
| Wing buffs | `wingBuffRepository` |
| Forge caps / daily collections | `forgeRateRepository` |
| Free gifts | `freeGiftRepository` |
| Redemption codes | `redemptionRepository` |
| Lootboxes | `lootboxRepository` |
| Cloud save, outfits, checkpoints | `playerDataRepository` |
| Online status, current level | `playerStatusRepository` |
| Login sessions (pass the raw token) | `sessionRepository` |
| Invite codes | `inviteRepository` |
| Devices and device tokens | `deviceRepository` |
| Stages / apartments | `stageRepository` |
| Player custom variables | `playerVarRepository` |
| Achievement stats | `achievementRepository` |
| Report lists and stats | `reportRepository` |
| Votes and teams | `voteRepository` |
| Recordings | `recordingRepository` |
| Translation cache | `translationCacheRepository` |

## Categories

- [Users and accounts](#users-and-accounts)
- [Player data](#player-data)
- [Economy and shops](#economy-and-shops)
- [Social](#social)
- [Quests and events](#quests-and-events)
- [Content and records](#content-and-records)
- [Safety and reports](#safety-and-reports)

### Users and accounts

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `userRepository` | Profiles, login info, client version | 11 | [user.md](user.md) |
| `userBindRepository` | Third-party account bindings (Steam / Huawei) | 4 | [user-bind.md](user-bind.md) |
| `authRepository` | Auth info | 2 | [auth.md](auth.md) |
| `sessionRepository` | Login sessions (tokens stored as SHA-256 digest) | 5 | [session.md](session.md) |
| `deviceRepository` | Device records and tokens | 4 | [device.md](device.md) |
| `inviteRepository` | Invite codes | 5 | [invite.md](invite.md) |

### Player data

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `playerDataRepository` | Cloud save, outfit, checkpoints | 8 | [player-data.md](player-data.md) |
| `playerStatusRepository` | Online status, current level | 8 | [player-status.md](player-status.md) |
| `playerVarRepository` | Player variables | 3 | [player-var.md](player-var.md) |
| `achievementRepository` | Achievement stats | 3 | [achievement.md](achievement.md) |
| `collectibleRepository` | Collectibles | 13 | [collectible.md](collectible.md) |
| `itemUnlockRepository` | Item unlocks, dye | 15 | [item-unlock.md](item-unlock.md) |
| `worldUnlockRepository` | World unlocks | 5 | [world-unlock.md](world-unlock.md) |
| `wingBuffRepository` | Wing buffs | 11 | [wing-buff.md](wing-buff.md) |
| `pickupStateRepository` | Pickup state | 3 | [pickup-state.md](pickup-state.md) |
| `stageRepository` | Stages, apartments | 5 | [stage.md](stage.md) |
| `buffRepository` | Player buffs | 4 | [buff.md](buff.md) |

### Economy and shops

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `currencyRepository` | Currency | 6 | [currency.md](currency.md) |
| `commerceRepository` | Orders, in-app purchases, purchase history | 13 | [commerce.md](commerce.md) |
| `consumableRepository` | Consumables | 12 | [consumable.md](consumable.md) |
| `forgeRateRepository` | Forge rate sources and daily caps | 5 | [forge-rate.md](forge-rate.md) |
| `freeGiftRepository` | Free gifts | 8 | [free-gift.md](free-gift.md) |
| `redemptionRepository` | Redemption codes | 4 | [redemption.md](redemption.md) |
| `lootboxRepository` | Lootboxes | 2 | [lootbox.md](lootbox.md) |

### Social

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `friendshipRepository` | Friends, abilities, hints, block / delete state in both directions | 35 | [friendship.md](friendship.md) |
| `friendConstellationRepository` | Friend constellation pages (star chart) | 7 | [friend-constellation.md](friend-constellation.md) |
| `followerRepository` | Follow relationships | 9 | [follower.md](follower.md) |
| `chatRepository` | Chat messages and violations | 3 | [chat.md](chat.md) |
| `messageRepository` | In-game mail | 18 | [message.md](message.md) |
| `penpalRepository` | Legacy pen pal tables | 19 | [penpal.md](penpal.md) |
| `socialFeedRepository` | Feed posts, queries, comments | 18 | [social-feed.md](social-feed.md) |
| `socialFeedInteractionRepository` | Likes, hides, reports, super likes | 20 | [social-feed-interaction.md](social-feed-interaction.md) |
| `socialFeedPenpalRepository` | Pen pal feed messages | 7 | [social-feed-penpal.md](social-feed-penpal.md) |
| `serendipityRepository` | Serendipity matches | 2 | [serendipity.md](serendipity.md) |

### Quests and events

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `questRepository` | Quests and completions | 17 | [quest.md](quest.md) |
| `seasonRepository` | Season progress | 1 | [season.md](season.md) |
| `voteRepository` | Voting | 9 | [vote.md](vote.md) |
| `dailyResetStateRepository` | Completion day keys for daily reset tasks | 2 | [daily-reset-state.md](daily-reset-state.md) |

### Content and records

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `recordingRepository` | Recordings | 5 | [recording.md](recording.md) |
| `translationCacheRepository` | Translation cache | 3 | [translation-cache.md](translation-cache.md) |

### Safety and reports

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `infractionRepository` | Infractions | 9 | [infraction.md](infraction.md) |
| `reportRepository` | Reports | 7 | [report.md](report.md) |
