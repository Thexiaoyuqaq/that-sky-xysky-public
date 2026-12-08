# voteRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Voting. Access with `api.db.voteRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | Nothing | Add votes for the user, group, option, period key and day key. `teamNumber` is written only when inserting a new row |
| `setTeam` | `userId, groupId, teamNumber` | Team row | Set the player's team without changing past votes |
| `getUserVoteTotals` | `userId` | Array | Totals grouped by group and option, with `{ group_id, vote_id, amount, updated_at }`; `updated_at` is the latest update |
| `getUserUsage` | `userId, groupId` | Array | Unaggregated records with `{ vote_id, day_key, period_key, count }` |
| `getGroupTotals` | `groupIds` | Object | Totals across all periods, keyed by `groupId → voteId → count` |
| `getGroupTotalsForDay` | `groupIds, dayKey` | Object | Same shape, filtered by day key but not by voting period |
| `getUserTeams` | `userId, groupIds?` | Array of team rows | The player's teams; omitting `groupIds` or passing an empty array applies no group filter |
| `getTeam` | `userId, groupId` | Team row or `undefined` | The player's team in one group |
| `getTeamSizes` | `groupIds` | Object | Count members from `vote_teams`, keyed by `groupId → team number as a string → member count` |

Team rows contain `{ group_id, team_number, updated_at }`, with timestamps in Unix seconds. `getGroupTotals`, `getGroupTotalsForDay` and `getTeamSizes` return `{}` for an empty or non-array `groupIds`.

The repository does not check whether voting is open, enforce limits or validate team eligibility. It does not calculate `dayKey` or `periodKey`. The built-in voting service handles these rules; direct repository writes do not apply them.
