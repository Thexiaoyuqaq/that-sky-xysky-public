# voteRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

投票。通过 `api.db.voteRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | 无 | 增加票数 |
| `setTeam` | `userId, groupId, teamNumber` | 无 | 设置玩家所属队伍 |
| `getUserVoteTotals` | `userId` | 行 | 返回玩家投票总数 |
| `getUserUsage` | `userId, groupId` | 行 | 返回玩家在某组的投票用量 |
| `getGroupTotals` | `groupIds` | 数组 | 返回各组总票数 |
| `getGroupTotalsForDay` | `groupIds, dayKey` | 数组 | 返回各组某天的票数 |
| `getUserTeams` | `userId, groupIds?` | 数组 | 返回玩家在各组的队伍 |
| `getTeam` | `userId, groupId` | 队伍号或 `null` | 返回玩家在某组的队伍 |
| `getTeamSizes` | `groupIds` | 数组 | 返回各组队伍人数 |
