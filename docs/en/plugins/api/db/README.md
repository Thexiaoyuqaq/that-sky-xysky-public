# Database repositories

[Plugins](../../README.md) › [API](../README.md) › Database repositories

`api.db` is the repository collection. This index lists 39 repositories and 402 methods. Every repository is a singleton, and every method is `async` and returns a Promise.

## Conventions

- A `?` in a parameter list means optional.
- To group writes in one transaction, call the repository methods inside `api.database.transaction(async () => { ... })`. They automatically use the current transaction; do not pass an `executor`.
- “Row” means a single object. See the method's return type for a missing row (for example, `null` or `undefined`).
- “Array” means a list; its element type depends on the method.
- Always `await` these calls.

## Usage

```js
const user = await api.db.userRepository.getUser(userId);
const currency = await api.db.currencyRepository.addCurrency(userId, 'candles', 5);
```

## Find a repository

| I want to... | Use |
| --- | --- |
| Read a profile or change a username | `userRepository` |
| Read or write third-party account bindings | `userBindRepository` |
| Add candles or deduct hearts | `currencyRepository` |
| List friends, add a friend, set a nickname | `friendshipRepository` |
| List followed users | `followerRepository` |
| Send mail or count unread | `messageRepository` |
| Read quests or advance progress | `questRepository` |
| Post to the social feed, like, comment | `socialFeedRepository` |
| Read or grant buffs | `buffRepository` |
| Check infractions or bans | `infractionRepository` |
| Read orders or complete a purchase | `commerceRepository` |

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
| `userRepository` | Profiles, login info, client version | 13 | [user.md](user.md) |
| `userBindRepository` | Third-party account bindings (Steam / Huawei) | 4 | [user-bind.md](user-bind.md) |
| `authRepository` | Auth info, login infractions | 3 | [auth.md](auth.md) |
| `sessionRepository` | Login sessions | 5 | [session.md](session.md) |
| `deviceRepository` | Device records and tokens | 5 | [device.md](device.md) |
| `inviteRepository` | Invite codes | 5 | [invite.md](invite.md) |

### Player data

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `playerDataRepository` | Save data, outfit, checkpoints | 9 | [player-data.md](player-data.md) |
| `playerStatusRepository` | Online status, current level | 8 | [player-status.md](player-status.md) |
| `playerVarRepository` | Player variables | 3 | [player-var.md](player-var.md) |
| `achievementRepository` | Achievement stats | 3 | [achievement.md](achievement.md) |
| `collectibleRepository` | Collectibles | 13 | [collectible.md](collectible.md) |
| `itemUnlockRepository` | Item unlocks | 21 | [item-unlock.md](item-unlock.md) |
| `worldUnlockRepository` | World unlocks | 9 | [world-unlock.md](world-unlock.md) |
| `wingBuffRepository` | Wing buffs | 13 | [wing-buff.md](wing-buff.md) |
| `pickupStateRepository` | Pickup state | 5 | [pickup-state.md](pickup-state.md) |
| `stageRepository` | Stages and apartments | 5 | [stage.md](stage.md) |
| `buffRepository` | Player buffs | 5 | [buff.md](buff.md) |

### Economy and shops

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `currencyRepository` | Currency | 6 | [currency.md](currency.md) |
| `commerceRepository` | Orders and purchases | 14 | [commerce.md](commerce.md) |
| `consumableRepository` | Consumables | 14 | [consumable.md](consumable.md) |
| `forgeRateRepository` | Forge rates | 3 | [forge-rate.md](forge-rate.md) |
| `freeGiftRepository` | Free gifts | 8 | [free-gift.md](free-gift.md) |
| `redemptionRepository` | Redemption codes | 4 | [redemption.md](redemption.md) |
| `lootboxRepository` | Lootboxes | 2 | [lootbox.md](lootbox.md) |

### Social

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `friendshipRepository` | Friends, abilities, constellation, block status in both directions | 58 | [friendship.md](friendship.md) |
| `followerRepository` | Follow relationships | 6 | [follower.md](follower.md) |
| `chatRepository` | Chat messages and violations | 3 | [chat.md](chat.md) |
| `messageRepository` | In-game mail | 18 | [message.md](message.md) |
| `penpalRepository` | Pen pals | 23 | [penpal.md](penpal.md) |
| `socialFeedRepository` | Social feed, likes, comments, pen pal posts | 51 | [social-feed.md](social-feed.md) |
| `serendipityRepository` | Serendipity | 2 | [serendipity.md](serendipity.md) |

### Quests and events

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `questRepository` | Quests and completions | 24 | [quest.md](quest.md) |
| `seasonRepository` | Season progress | 1 | [season.md](season.md) |
| `voteRepository` | Voting | 9 | [vote.md](vote.md) |
| `dailyResetStateRepository` | Completion day keys for daily reset tasks | 2 | [daily-reset-state.md](daily-reset-state.md) |

### Content and records

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `recordingRepository` | Recordings | 6 | [recording.md](recording.md) |
| `translationCacheRepository` | Translation cache | 3 | [translation-cache.md](translation-cache.md) |

### Safety and reports

| Repository | Purpose | Methods | Doc |
| --- | --- | --- | --- |
| `infractionRepository` | Infractions | 9 | [infraction.md](infraction.md) |
| `reportRepository` | Reports | 7 | [report.md](report.md) |
