# voteRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

投票数据与队伍。通过 `api.db.voteRepository` 访问。数据在 `vote_data` 与 `vote_teams` 两张表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | 无 | 按 `(user_id, group_id, vote_id, period_key, day_key)` 累加票数；`teamNumber` 只在新建记录时写入 |
| `setTeam` | `userId, groupId, teamNumber` | `{ group_id, team_number, updated_at }` | 设置玩家所属队伍（插入或更新），不修改历史投票 |
| `getUserVoteTotals` | `userId` | 数组 | 按投票组、选项汇总，元素 `{ group_id, vote_id, amount, updated_at }`；`updated_at` 取最后更新时间 |
| `getUserUsage` | `userId, groupId` | 数组 | 返回未聚合的记录，元素 `{ vote_id, day_key, period_key, count }` |
| `getGroupTotals` | `groupIds` | 对象 | 分组汇总全部周期的票数，格式为 `groupId → voteId → 票数` |
| `getGroupTotalsForDay` | `groupIds, dayKey` | 对象 | 同上，只统计指定日键，不按投票周期筛选 |
| `getUserTeams` | `userId, groupIds = null` | 数组 | 返回玩家的队伍行 `{ group_id, team_number, updated_at }`；省略 `groupIds` 或传空数组时不按组筛选 |
| `getTeam` | `userId, groupId` | 行或 `undefined` | 查找玩家在指定投票组的队伍行 |
| `getTeamSizes` | `groupIds` | 对象 | 从 `vote_teams` 统计各队人数，格式为 `groupId → 字符串队伍号 → 人数` |

## 说明

- 队伍行字段为 `{ group_id, team_number, updated_at }`，时间为 Unix 秒。
- `getGroupTotals`、`getGroupTotalsForDay` 和 `getTeamSizes` 在 `groupIds` 为空数组或非数组时返回 `{}`。
- 仓库不校验活动是否开启、投票额度或队伍资格，也不计算 `dayKey` / `periodKey`。这些规则由内置投票服务处理，插件直接写库时不能假定仓库会代为校验。
- `vote_data` 整行列：`id, user_id, group_id, vote_id, team_number, count, day_key, period_key, created_at, updated_at`。
- `vote_teams` 整行列：`id, user_id, group_id, team_number, updated_at`。
