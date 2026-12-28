# questRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

任务实例、任务状态与完成记录。通过 `api.db.questRepository` 访问。

- `quests`：任务实例表（每个玩家的每个任务一行）。
- `quest_completions`：完成记录表，同一天同一任务只有一行（按 `user_id, quest_name, completed_date` 唯一）。

## 查询方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getPlayerQuests` | `userId, limit = 100` | 数组 | 返回玩家任务实例整行，按 `created_at, id` 倒序 |
| `getQuest` | `questId, userId` | 行或 `null` | 返回单个任务实例整行 |
| `getQuestsByName` | `userId, questNames` | 数组 | 按任务名批量查询，按 `created_at, id` 倒序；空数组返回 `[]` |
| `isQuestCompleted` | `userId, questName, sinceDate = null` | `boolean` | 是否有完成记录；传 `sinceDate`（如 `'2026-12-28'`）时只看该日期 |
| `getQuestCompletionsByNames` | `userId, questNames` | 数组 | 每个任务名返回一行 `{ quest_name, completed_at }`（最近一次完成时间） |
| `getQuestCompletionSummaries` | `userId, questNames, todayDate` | 数组 | 返回 `{ quest_name, most_recent_completion_date, today_completion_date, completed_today }`；`completed_today` 为 0/1 |
| `getQuestPreviousCompletion` | `userId, questName, sinceDate = null` | 行或 `null` | 返回最近一次完成的 `{ completed_at }` |
| `hasPreviousCompletionBefore` | `userId, questName, beforeTimestamp, sinceDate = null` | `boolean` | `beforeTimestamp`（Unix 秒）之前是否完成过 |

## 写入方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `createQuest` | `userId, questId, questName, questType, expiryTime, stats` | 无 | 创建任务实例：`status = 'active'`、`progress = 0` |
| `updateQuestState` | `questId, userId, status, userData = null` | 数字 | 更新任务状态；`status = 'succeeded'` 时允许从 `active` 或 `succeeded` 进入并补写 `completed_at`，其他状态只允许从 `active` 进入；`userData` 非空时写 JSON；返回更新行数 |
| `markQuestCollected` | `questId, userId, userData = null` | 数字 | 只把 `succeeded` 的任务置为 `collected`，补写 `completed_at`；返回更新行数 |
| `recordQuestCompletion` | `userId, questName` | 无 | 按当天日期插入或更新完成记录（`completed_date` 为服务器日界日期字符串） |
| `insertQuestCompletion` | `userId, questName, completedDate = null` | 无 | 插入完成记录（插入忽略）；`completedDate` 为空时用今天 |
| `expireActiveQuests` | `userId, nowSec = 当前秒` | 数字 | 把 `status = 'active'`、`expiry_time > 0` 且已过期的任务标记为 `failed`，返回更新行数 |
| `failDailyQuestsBeforeDay` | `userId, dayStartEpoch` | 数字 | 把 `created_at < dayStartEpoch` 的每日任务（`quest_type = 'daily'`，或 `quest_type = 'ng'` 且 `expiry_time > 0`）且状态为 `active / succeeded / collected` 的标记为 `failed` |
| `failOtherQuestInstances` | `userId, questName, keepQuestId` | 数字 | 同名任务只保留 `keepQuestId`，其余 `active / succeeded / collected` 的标记为 `failed` |
| `failDailiesNotInLineup` | `userId, lineupNames` | 数字 | 把不在当日阵容（`quest_type = 'daily'` 且任务名不在 `lineupNames`）的 `active / succeeded / collected` 任务标记为 `failed`；`lineupNames` 为空直接返回 0 |

## 字段说明

- `quests` 整行列：`id, user_id, quest_id, quest_name, quest_type, status, progress, expiry_time, stats, user_data, created_at, completed_at`。`status` 取值：`active / succeeded / collected / failed`。
- `quest_completions` 行列：`id, user_id, quest_name, completed_date, completed_at`；`completed_date` 是 `YYYY-MM-DD` 字符串，`completed_at` 是 Unix 秒。
- 旧文档里的 `getQuestStatus`、`updateQuestStatus`、`updateQuestProgress`、`getQuestCompletions`、`getQuestCompletionsOrdered`、`updateQuestCollected`、`updateQuestProgressFull` 均已删除。

## 示例

```js
const quests = api.db.questRepository;
const active = await quests.getPlayerQuests(userId, 50);
await quests.updateQuestState(questId, userId, 'succeeded', { count: 3 });
await quests.markQuestCollected(questId, userId);
await quests.recordQuestCompletion(userId, 'daily_gift');
```
