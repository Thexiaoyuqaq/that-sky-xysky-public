# questRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Quest instances, quest states and completion history. Access with `api.db.questRepository`.

- `quests`: quest instances (one row per player and quest).
- `quest_completions`: completion history, one row per `(user_id, quest_name, completed_date)`.

## Queries

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPlayerQuests` | `userId, limit = 100` | Array | Full quest instance rows, newest first by `created_at, id` |
| `getQuest` | `questId, userId` | Row or `null` | One full quest instance row |
| `getQuestsByName` | `userId, questNames` | Array | Batch lookup by name, newest first by `created_at, id`; empty array returns `[]` |
| `isQuestCompleted` | `userId, questName, sinceDate = null` | `boolean` | Whether a completion row exists; with `sinceDate` (e.g. `'2026-12-28'`) only that date counts |
| `getQuestCompletionsByNames` | `userId, questNames` | Array | One row per name: `{ quest_name, completed_at }` (most recent completion time) |
| `getQuestCompletionSummaries` | `userId, questNames, todayDate` | Array | `{ quest_name, most_recent_completion_date, today_completion_date, completed_today }`; `completed_today` is 0/1 |
| `getQuestPreviousCompletion` | `userId, questName, sinceDate = null` | Row or `null` | Most recent completion `{ completed_at }` |
| `hasPreviousCompletionBefore` | `userId, questName, beforeTimestamp, sinceDate = null` | `boolean` | Whether completed before `beforeTimestamp` (Unix seconds) |

## Writes

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createQuest` | `userId, questId, questName, questType, expiryTime, stats` | Nothing | Create an instance: `status = 'active'`, `progress = 0` |
| `updateQuestState` | `questId, userId, status, userData = null` | Number | Update state; `status = 'succeeded'` is allowed from `active` or `succeeded` and fills `completed_at`; other states only from `active`; non-null `userData` is stored as JSON; returns updated rows |
| `markQuestCollected` | `questId, userId, userData = null` | Number | Move a `succeeded` quest to `collected` and fill `completed_at`; returns updated rows |
| `recordQuestCompletion` | `userId, questName` | Nothing | Upsert today's completion row (`completed_date` is the server day string) |
| `insertQuestCompletion` | `userId, questName, completedDate = null` | Nothing | Insert a completion row (insert-ignore); defaults to today |
| `expireActiveQuests` | `userId, nowSec = now (sec)` | Number | Mark `active` quests with `expiry_time > 0` already expired as `failed`; returns updated rows |
| `failDailyQuestsBeforeDay` | `userId, dayStartEpoch` | Number | Mark daily quests (`quest_type = 'daily'`, or `'ng'` with `expiry_time > 0`) created before `dayStartEpoch` and in `active / succeeded / collected` as `failed` |
| `failOtherQuestInstances` | `userId, questName, keepQuestId` | Number | Keep only `keepQuestId` among quests with the same name; mark other `active / succeeded / collected` ones `failed` |
| `failDailiesNotInLineup` | `userId, lineupNames` | Number | Mark `daily` quests not in today's lineup (`lineupNames`) that are `active / succeeded / collected` as `failed`; empty `lineupNames` returns 0 |

## Fields

- Full `quests` columns: `id, user_id, quest_id, quest_name, quest_type, status, progress, expiry_time, stats, user_data, created_at, completed_at`. `status`: `active / succeeded / collected / failed`.
- `quest_completions` columns: `id, user_id, quest_name, completed_date, completed_at`; `completed_date` is a `YYYY-MM-DD` string, `completed_at` is Unix seconds.
- `getQuestStatus`, `updateQuestStatus`, `updateQuestProgress`, `getQuestCompletions`, `getQuestCompletionsOrdered`, `updateQuestCollected` and `updateQuestProgressFull` from older docs were all removed.

## Example

```js
const quests = api.db.questRepository;
const active = await quests.getPlayerQuests(userId, 50);
await quests.updateQuestState(questId, userId, 'succeeded', { count: 3 });
await quests.markQuestCollected(questId, userId);
await quests.recordQuestCompletion(userId, 'daily_gift');
```
