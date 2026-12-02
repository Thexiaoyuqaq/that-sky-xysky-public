# voteRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Voting. Access with `api.db.voteRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | Nothing | Add votes |
| `setTeam` | `userId, groupId, teamNumber` | Nothing | Set the player's team |
| `getUserVoteTotals` | `userId` | Row | Total votes for the player |
| `getUserUsage` | `userId, groupId` | Row | The player's usage in a group |
| `getGroupTotals` | `groupIds` | Array | Total votes per group |
| `getGroupTotalsForDay` | `groupIds, dayKey` | Array | Votes per group for one day |
| `getUserTeams` | `userId, groupIds?` | Array | The player's teams |
| `getTeam` | `userId, groupId` | Team number or `null` | The player's team in a group |
| `getTeamSizes` | `groupIds` | Array | Team sizes per group |
