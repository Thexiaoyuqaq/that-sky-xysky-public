# voteRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

投票。通过 `api.db.voteRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | 无 | 按用户、组、选项、周期键和日键累加票数；`teamNumber` 只在新建记录时写入 |
| `setTeam` | `userId, groupId, teamNumber` | 队伍行 | 设置玩家所属队伍，不修改历史投票 |
| `getUserVoteTotals` | `userId` | 数组 | 按投票组、选项汇总，元素为 `{ group_id, vote_id, amount, updated_at }`；`updated_at` 取最后更新时间 |
| `getUserUsage` | `userId, groupId` | 数组 | 返回未聚合的记录，元素为 `{ vote_id, day_key, period_key, count }` |
| `getGroupTotals` | `groupIds` | 对象 | 分组汇总全部周期的票数，格式为 `groupId → voteId → 票数` |
| `getGroupTotalsForDay` | `groupIds, dayKey` | 对象 | 同上，只统计指定日键，不按投票周期筛选 |
| `getUserTeams` | `userId, groupIds?` | 队伍行数组 | 返回玩家的队伍；省略 `groupIds` 或传空数组时不按组筛选 |
| `getTeam` | `userId, groupId` | 队伍行或 `undefined` | 查找玩家在指定投票组的队伍 |
| `getTeamSizes` | `groupIds` | 对象 | 从 `vote_teams` 统计各队人数，格式为 `groupId → 字符串队伍号 → 人数` |

队伍行的字段为 `{ group_id, team_number, updated_at }`，其中时间为 Unix 秒。`getGroupTotals`、`getGroupTotalsForDay` 和 `getTeamSizes` 在 `groupIds` 为空数组或非数组时返回 `{}`。

仓库不校验活动是否开启、投票额度或队伍资格，也不计算 `dayKey` / `periodKey`。这些规则由内置投票服务处理，插件直接写库时不能假定仓库会代为校验。
