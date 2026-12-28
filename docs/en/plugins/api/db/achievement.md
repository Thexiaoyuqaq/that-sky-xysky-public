# achievementRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Achievement stats. Access with `api.db.achievementRepository`. Data in `achievement_stats`, one row per player and `stat_type`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getAchievementStats` | `userId` | Array | All stat rows: `{ stat_type, stat_value, updated_at }`; `[]` when none |
| `getAchievementStat` | `userId, statType` | Row or `null` | One stat type: `{ stat_value, updated_at }` |
| `upsertAchievementStat` | `userId, statType, statValue` | Nothing | Insert or update by `(user_id, stat_type)`; `updated_at` is set to the current Unix second |

## Example

```js
await api.db.achievementRepository.upsertAchievementStat(userId, 'friends_made', 3);
const stat = await api.db.achievementRepository.getAchievementStat(userId, 'friends_made');
// stat: { stat_value: 3, updated_at: 1730000000 } | null
const all = await api.db.achievementRepository.getAchievementStats(userId);
```

The `executor` parameter listed in older docs does not exist; put writes inside `api.database.transaction` to reuse the current transaction.
