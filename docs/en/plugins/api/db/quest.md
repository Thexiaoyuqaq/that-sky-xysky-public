# questRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Quest instances, progress and completion records. Access with `api.db.questRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPlayerQuests` | `userId, limit = 100` | Array | Quest instances |
| `getQuest` | `questId, userId` | Row or `null` | One quest instance |
| `getQuestStatus` | `questId, userId` | Status or `null` | Quest status |
| `getQuestsByName` | `userId, questNames` | Array | Batch lookup by quest name |
| `createQuest` | `userId, questId, questName, questType, expiryTime, stats` | Nothing | Create an instance |
| `isQuestCompleted` | `userId, questName, sinceDate?` | `boolean` | Completed after the given date |
| `updateQuestStatus` | `questId, userId, status, completedAt?` | Nothing | Update status |
| `updateQuestState` | `questId, userId, status, userData?` | Nothing | Update status and player data |
| `markQuestCollected` | `questId, userId, userData?` | Nothing | Mark the reward as claimed |
| `updateQuestProgress` | `questId, userId, progress, stats, userData` | Nothing | Update progress, stats and player data |
| `recordQuestCompletion` | `userId, questName` | Nothing | Record one completion |
| `getQuestCompletions` | `userId, questName` | Array | Completion records |
| `getQuestCompletionsByNames` | `userId, questNames` | Array | Batch completion records |
| `getQuestCompletionSummaries` | `userId, questNames, todayDate` | Array | Summaries including today's completion |
| `getQuestPreviousCompletion` | `userId, questName, sinceDate?` | Row or `null` | Most recent completion |
| `hasPreviousCompletionBefore` | `userId, questName, beforeTimestamp, sinceDate?` | `boolean` | Completed before the timestamp |
| `getQuestCompletionsOrdered` | `userId, questName` | Array | Completions ordered by time |
| `updateQuestCollected` | `questId, userId, userData` | Nothing | Update claim state and player data |
| `updateQuestProgressFull` | `questId, userId, progress, status, userData` | Nothing | Update progress, status and player data together |
| `insertQuestCompletion` | `userId, questName, completedDate?` | Nothing | Insert a completion |
| `failDailyQuestsBeforeDay` | `userId, dayStartEpoch` | Nothing | Fail daily quests from before the day |
| `failOtherQuestInstances` | `userId, questName, keepQuestId` | Nothing | Keep one instance, fail the rest |
| `failDailiesNotInLineup` | `userId, lineupNames` | Nothing | Fail daily quests not in today's lineup |
| `expireActiveQuests` | `userId, nowSec?` | Nothing | Fail every active quest with an expiry for the player |
