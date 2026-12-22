# 数据库仓库

[插件文档](../../README.md) › [API](../README.md) › 数据库仓库

`api.db` 是 Repository 集合。本页索引列出了 39 个仓库、402 个方法。每个仓库都是单例，方法都是 `async`，返回 Promise。

## 约定

- 参数里的 `?` 表示可选。
- 需要把多次写入放在同一事务时，在 `api.database.transaction(async () => { ... })` 内调用仓库方法；仓库自动使用当前事务，无须传入 `executor`。
- “行”指单个对象；查不到时的返回值以各方法为准（例如 `null` 或 `undefined`）。
- “数组”指列表，元素以各方法为准。
- 调用时都要 `await`。

## 用法

```js
const user = await api.db.userRepository.getUser(userId);
const currency = await api.db.currencyRepository.addCurrency(userId, 'candles', 5);
```

## 按需求找仓库

| 想做什么 | 用哪个仓库 |
| --- | --- |
| 读用户资料、改用户名 | `userRepository` |
| 读写第三方账号绑定 | `userBindRepository` |
| 加蜡烛、扣爱心 | `currencyRepository` |
| 查好友、加好友、改好友备注 | `friendshipRepository` |
| 查关注列表 | `followerRepository` |
| 发站内消息、查未读 | `messageRepository` |
| 查任务、推进任务进度 | `questRepository` |
| 发社交动态、点赞、评论 | `socialFeedRepository` |
| 查 Buff、加 Buff | `buffRepository` |
| 查违规、封禁 | `infractionRepository` |
| 查订单、完成内购 | `commerceRepository` |

## 分类

- [用户与账号](#用户与账号)
- [玩家数据](#玩家数据)
- [经济与商店](#经济与商店)
- [社交](#社交)
- [任务与活动](#任务与活动)
- [内容与记录](#内容与记录)
- [安全与违规](#安全与违规)

### 用户与账号

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `userRepository` | 用户资料、登录信息、客户端版本 | 13 | [user.md](user.md) |
| `userBindRepository` | 第三方账号绑定（Steam / Huawei） | 4 | [user-bind.md](user-bind.md) |
| `authRepository` | 认证信息、登录处罚 | 3 | [auth.md](auth.md) |
| `sessionRepository` | 登录会话 | 5 | [session.md](session.md) |
| `deviceRepository` | 设备记录与令牌 | 5 | [device.md](device.md) |
| `inviteRepository` | 邀请码 | 5 | [invite.md](invite.md) |

### 玩家数据

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `playerDataRepository` | 存档、外观、检查点 | 9 | [player-data.md](player-data.md) |
| `playerStatusRepository` | 在线状态、所在地图 | 8 | [player-status.md](player-status.md) |
| `playerVarRepository` | 玩家变量 | 3 | [player-var.md](player-var.md) |
| `achievementRepository` | 成就统计 | 3 | [achievement.md](achievement.md) |
| `collectibleRepository` | 收集品 | 13 | [collectible.md](collectible.md) |
| `itemUnlockRepository` | 物品解锁 | 21 | [item-unlock.md](item-unlock.md) |
| `worldUnlockRepository` | 世界解锁 | 9 | [world-unlock.md](world-unlock.md) |
| `wingBuffRepository` | 光翼 Buff | 13 | [wing-buff.md](wing-buff.md) |
| `pickupStateRepository` | 拾取状态 | 5 | [pickup-state.md](pickup-state.md) |
| `stageRepository` | 场景、小屋 | 5 | [stage.md](stage.md) |
| `buffRepository` | 玩家 Buff | 5 | [buff.md](buff.md) |

### 经济与商店

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `currencyRepository` | 货币 | 6 | [currency.md](currency.md) |
| `commerceRepository` | 订单、内购 | 14 | [commerce.md](commerce.md) |
| `consumableRepository` | 消耗品 | 14 | [consumable.md](consumable.md) |
| `forgeRateRepository` | 锻造速率 | 3 | [forge-rate.md](forge-rate.md) |
| `freeGiftRepository` | 免费礼物 | 8 | [free-gift.md](free-gift.md) |
| `redemptionRepository` | 兑换码 | 4 | [redemption.md](redemption.md) |
| `lootboxRepository` | 宝箱 | 2 | [lootbox.md](lootbox.md) |

### 社交

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `friendshipRepository` | 好友、能力、星座页、双向拉黑状态 | 58 | [friendship.md](friendship.md) |
| `followerRepository` | 关注关系 | 6 | [follower.md](follower.md) |
| `chatRepository` | 聊天记录、聊天违规 | 3 | [chat.md](chat.md) |
| `messageRepository` | 站内消息 | 18 | [message.md](message.md) |
| `penpalRepository` | 笔友 | 23 | [penpal.md](penpal.md) |
| `socialFeedRepository` | 社交动态、点赞、评论、笔友动态 | 51 | [social-feed.md](social-feed.md) |
| `serendipityRepository` | 奇遇 | 2 | [serendipity.md](serendipity.md) |

### 任务与活动

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `questRepository` | 任务与完成记录 | 24 | [quest.md](quest.md) |
| `seasonRepository` | 季节进度 | 1 | [season.md](season.md) |
| `voteRepository` | 投票 | 9 | [vote.md](vote.md) |
| `dailyResetStateRepository` | 每日重置任务的完成日键 | 2 | [daily-reset-state.md](daily-reset-state.md) |

### 内容与记录

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `recordingRepository` | 录制 | 6 | [recording.md](recording.md) |
| `translationCacheRepository` | 翻译缓存 | 3 | [translation-cache.md](translation-cache.md) |

### 安全与违规

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `infractionRepository` | 违规记录 | 9 | [infraction.md](infraction.md) |
| `reportRepository` | 举报 | 7 | [report.md](report.md) |
