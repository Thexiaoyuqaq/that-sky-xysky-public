# 数据库仓库

[插件文档](../../README.md) › [API](../README.md) › 数据库仓库

`api.db` 是 Repository 集合。本页索引列出了 **42 个仓库、353 个方法**。每个仓库都是单例，公开方法都是 `async`，返回 Promise（以 `_` 开头的是内部方法，不在此列出）。

所有方法都在 `src/modules/database/repositories/*.js` 中实现，每个仓库文档的「方法」表列出的就是该仓库的全部公开方法。

## 约定

- 参数里的 `?` 表示可选；`x = 默认值` 表示省略时的默认行为。
- 需要把多次写入放在同一事务时，在 `api.database.transaction(async () => { ... })` 内调用仓库方法；仓库自动使用当前事务，**不要**传入 `executor` 参数（所有仓库都没有这个参数）。
- “行”指单个对象；查不到时的返回值以各方法为准（例如 `null`）。
- “数组”指列表，元素字段以各方法说明为准。
- 调用时都要 `await`。
- 时间字段一律是 Unix 秒，除非方法说明里特别标注为毫秒。
- 用户 ID 兼容带 `:hash` 后缀的写法，带前缀匹配的方法会自动按 `LIKE 'uuid%'` 匹配。

## 用法

```js
const user = await api.db.userRepository.getUser(userId);
const currency = await api.db.currencyRepository.addCurrency(userId, 'candles', 5);

// 跨仓库写入放同一事务
await api.database.transaction(async () => {
  await api.db.currencyRepository.deductCurrency(userId, 'hearts', 3);
  await api.db.friendshipRepository.createFriendshipBidirectional(userId, friendId, '新朋友', '新朋友');
});
```

## 按需求找仓库

| 想做什么 | 用哪个仓库 |
| --- | --- |
| 读用户资料、改用户名、查所有玩家 | `userRepository` |
| 读写第三方账号绑定 | `userBindRepository` |
| 加蜡烛、扣爱心、设置货币 | `currencyRepository` |
| 查好友、改备注、拉黑、禁聊、软删除 | `friendshipRepository` |
| 星盘 / 星座页读写 | `friendConstellationRepository` |
| 关注 / 粉丝列表 | `followerRepository` |
| 发站内消息、查未读、管理端消息 | `messageRepository` |
| 查任务、改任务状态、完成记录 | `questRepository` |
| 发社交动态、查推荐流、评论 | `socialFeedRepository` |
| 点赞、隐藏、举报动态、超级喜欢 | `socialFeedInteractionRepository` |
| 笔友留言（SocialFeedPenpal） | `socialFeedPenpalRepository` |
| 传统笔友关系表 | `penpalRepository` |
| 查 Buff、加 Buff | `buffRepository` |
| 查违规、创建/撤销封禁 | `infractionRepository` |
| 查订单、完成内购、购买记录 | `commerceRepository` |
| 消耗品库存 | `consumableRepository` |
| 物品解锁、染色 | `itemUnlockRepository` |
| 世界解锁 | `worldUnlockRepository` |
| 收集品 | `collectibleRepository` |
| 光翼 Buff | `wingBuffRepository` |
| 锻造上限 / 每日收集 | `forgeRateRepository` |
| 免费礼物 | `freeGiftRepository` |
| 兑换码 | `redemptionRepository` |
| 宝箱 | `lootboxRepository` |
| 云存档、外观、检查点 | `playerDataRepository` |
| 在线状态、所在地图 | `playerStatusRepository` |
| 登录会话（传原始 token 即可） | `sessionRepository` |
| 邀请码 | `inviteRepository` |
| 设备与设备令牌 | `deviceRepository` |
| 舞台 / 公寓 | `stageRepository` |
| 玩家自定义变量 | `playerVarRepository` |
| 成就统计 | `achievementRepository` |
| 举报列表与举报统计 | `reportRepository` |
| 投票与队伍 | `voteRepository` |
| 录制 | `recordingRepository` |
| 翻译缓存 | `translationCacheRepository` |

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
| `userRepository` | 用户资料、登录信息、客户端版本 | 11 | [user.md](user.md) |
| `userBindRepository` | 第三方账号绑定（Steam / Huawei） | 4 | [user-bind.md](user-bind.md) |
| `authRepository` | 认证信息 | 2 | [auth.md](auth.md) |
| `sessionRepository` | 登录会话（令牌只存 SHA-256 摘要） | 5 | [session.md](session.md) |
| `deviceRepository` | 设备记录与令牌 | 4 | [device.md](device.md) |
| `inviteRepository` | 邀请码 | 5 | [invite.md](invite.md) |

### 玩家数据

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `playerDataRepository` | 云存档、外观、检查点 | 8 | [player-data.md](player-data.md) |
| `playerStatusRepository` | 在线状态、所在地图 | 8 | [player-status.md](player-status.md) |
| `playerVarRepository` | 玩家变量 | 3 | [player-var.md](player-var.md) |
| `achievementRepository` | 成就统计 | 3 | [achievement.md](achievement.md) |
| `collectibleRepository` | 收集品 | 13 | [collectible.md](collectible.md) |
| `itemUnlockRepository` | 物品解锁、染色 | 15 | [item-unlock.md](item-unlock.md) |
| `worldUnlockRepository` | 世界解锁 | 5 | [world-unlock.md](world-unlock.md) |
| `wingBuffRepository` | 光翼 Buff | 11 | [wing-buff.md](wing-buff.md) |
| `pickupStateRepository` | 拾取状态 | 3 | [pickup-state.md](pickup-state.md) |
| `stageRepository` | 舞台、公寓 | 5 | [stage.md](stage.md) |
| `buffRepository` | 玩家 Buff | 4 | [buff.md](buff.md) |

### 经济与商店

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `currencyRepository` | 货币 | 6 | [currency.md](currency.md) |
| `commerceRepository` | 订单、内购、购买记录 | 13 | [commerce.md](commerce.md) |
| `consumableRepository` | 消耗品 | 12 | [consumable.md](consumable.md) |
| `forgeRateRepository` | 锻造速率来源与每日限制 | 5 | [forge-rate.md](forge-rate.md) |
| `freeGiftRepository` | 免费礼物 | 8 | [free-gift.md](free-gift.md) |
| `redemptionRepository` | 兑换码 | 4 | [redemption.md](redemption.md) |
| `lootboxRepository` | 宝箱 | 2 | [lootbox.md](lootbox.md) |

### 社交

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `friendshipRepository` | 好友、能力、红点、双向拉黑/删除状态 | 36 | [friendship.md](friendship.md) |
| `friendConstellationRepository` | 好友星座页（星盘） | 9 | [friend-constellation.md](friend-constellation.md) |
| `followerRepository` | 关注关系 | 9 | [follower.md](follower.md) |
| `chatRepository` | 聊天记录、聊天违规 | 3 | [chat.md](chat.md) |
| `messageRepository` | 站内消息 | 18 | [message.md](message.md) |
| `penpalRepository` | 传统笔友关系表 | 19 | [penpal.md](penpal.md) |
| `socialFeedRepository` | 社交动态本体、查询、评论 | 18 | [social-feed.md](social-feed.md) |
| `socialFeedInteractionRepository` | 动态点赞、隐藏、举报、超级喜欢 | 20 | [social-feed-interaction.md](social-feed-interaction.md) |
| `socialFeedPenpalRepository` | 笔友留言动态 | 7 | [social-feed-penpal.md](social-feed-penpal.md) |
| `serendipityRepository` | 奇遇匹配 | 2 | [serendipity.md](serendipity.md) |

### 任务与活动

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `questRepository` | 任务与完成记录 | 17 | [quest.md](quest.md) |
| `seasonRepository` | 季节进度 | 1 | [season.md](season.md) |
| `voteRepository` | 投票 | 9 | [vote.md](vote.md) |
| `dailyResetStateRepository` | 每日重置任务的完成日键 | 2 | [daily-reset-state.md](daily-reset-state.md) |

### 内容与记录

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `recordingRepository` | 录制 | 5 | [recording.md](recording.md) |
| `translationCacheRepository` | 翻译缓存 | 3 | [translation-cache.md](translation-cache.md) |

### 安全与违规

| 仓库 | 用途 | 方法数 | 文档 |
| --- | --- | --- | --- |
| `infractionRepository` | 违规记录 | 9 | [infraction.md](infraction.md) |
| `reportRepository` | 举报 | 7 | [report.md](report.md) |
