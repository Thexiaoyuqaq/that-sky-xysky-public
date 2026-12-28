# voteRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Vote data and teams. Access with `api.db.voteRepository`. Data in `vote_data` and `vote_teams`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `bumpVote` | `{ userId, groupId, voteId, teamNumber = 0, dayKey = 0, periodKey = 'all', count = 1 }` | Nothing | Add votes by `(user_id, group_id, vote_id, period_key, day_key)`; `teamNumber` is written only when creating the row |
| `setTeam` | `userId, groupId, teamNumber` | `{ group_id, team_number, updated_at }` | Set the player's team (upsert) without changing vote history |
| `getUserVoteTotals` | `userId` | Array | Totals per group and option: `{ group_id, vote_id, amount, updated_at }` (last update time) |
| `getUserUsage` | `userId, groupId` | Array | Raw rows: `{ vote_id, day_key, period_key, count }` |
| `getGroupTotals` | `groupIds` | Object | Totals across all periods: `groupId → voteId → votes` |
| `getGroupTotalsForDay` | `groupIds, dayKey` | Object | Same, filtered by `dayKey`, not by period |
| `getUserTeams` | `userId, groupIds = null` | Array | The player's team rows `{ group_id, team_number, updated_at }`; omit `groupIds` or pass `[]` for all groups |
| `getTeam` | `userId, groupId` | Row or `undefined` | The player's team row in the group |
| `getTeamSizes` | `groupIds` | Object | Team sizes from `vote_teams`: `groupId → team number string → count` |

## Notes

- Team rows are `{ group_id, team_number, updated_at }` with Unix seconds.
- `getGroupTotals`, `getGroupTotalsForDay` and `getTeamSizes` return `{}` when `groupIds` is empty or not an array.
- The repository does not check whether the event is open, vote quotas or team eligibility, and does not compute `dayKey` / `periodKey`. Those rules belong to the built-in vote service; do not assume the repository checks them.
- Full `vote_data` columns: `id, user_id, group_id, vote_id, team_number, count, day_key, period_key, created_at, updated_at`.
- Full `vote_teams` columns: `id, user_id, group_id, team_number, updated_at`.
