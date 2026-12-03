# questRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

任务实例、进度和完成记录。通过 `api.db.questRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPlayerQuests` | `userId, limit = 100` | 数组 | 返回玩家任务实例 |
| `getQuest` | `questId, userId` | 行或 `null` | 返回单个任务实例 |
| `getQuestStatus` | `questId, userId` | 状态或 `null` | 返回任务状态 |
| `getQuestsByName` | `userId, questNames` | 数组 | 按任务名批量查询 |
| `createQuest` | `userId, questId, questName, questType, expiryTime, stats` | 无 | 创建任务实例 |
| `isQuestCompleted` | `userId, questName, sinceDate?` | `boolean` | 某个时间之后是否完成过 |
| `updateQuestStatus` | `questId, userId, status, completedAt?` | 无 | 更新任务状态 |
| `updateQuestState` | `questId, userId, status, userData?` | 无 | 更新状态和玩家数据 |
| `markQuestCollected` | `questId, userId, userData?` | 无 | 标记奖励已领取 |
| `updateQuestProgress` | `questId, userId, progress, stats, userData` | 无 | 更新进度、统计和玩家数据 |
| `recordQuestCompletion` | `userId, questName` | 无 | 记录一次完成 |
| `getQuestCompletions` | `userId, questName` | 数组 | 返回某个任务的完成记录 |
| `getQuestCompletionsByNames` | `userId, questNames` | 数组 | 批量返回完成记录 |
| `getQuestCompletionSummaries` | `userId, questNames, todayDate` | 数组 | 返回完成摘要，含今日完成情况 |
| `getQuestPreviousCompletion` | `userId, questName, sinceDate?` | 行或 `null` | 返回最近一次完成 |
| `hasPreviousCompletionBefore` | `userId, questName, beforeTimestamp, sinceDate?` | `boolean` | 指定时间之前是否完成过 |
| `getQuestCompletionsOrdered` | `userId, questName` | 数组 | 按时间返回完成记录 |
| `updateQuestCollected` | `questId, userId, userData` | 无 | 更新领取状态和玩家数据 |
| `updateQuestProgressFull` | `questId, userId, progress, status, userData` | 无 | 同时更新进度、状态和玩家数据 |
| `insertQuestCompletion` | `userId, questName, completedDate?` | 无 | 插入完成记录 |
| `failDailyQuestsBeforeDay` | `userId, dayStartEpoch` | 无 | 把当天之前的每日任务标记失败 |
| `failOtherQuestInstances` | `userId, questName, keepQuestId` | 无 | 同名任务只保留指定实例，其余失败 |
| `failDailiesNotInLineup` | `userId, lineupNames` | 无 | 把不在当日阵容里的每日任务标记失败 |
| `expireActiveQuests` | `userId, nowSec?` | 无 | 把玩家的所有有效期限任务标记为失败 |
