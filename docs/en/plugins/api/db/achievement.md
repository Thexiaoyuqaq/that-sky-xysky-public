# achievementRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Achievement statistics. Access with `api.db.achievementRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getAchievementStats` | `userId` | Array | All stat rows for the player (`stat_type`, `stat_value`, `updated_at`) |
| `getAchievementStat` | `userId, statType` | Row or `null` | A single stat type |
| `upsertAchievementStat` | `userId, statType, statValue, executor?` | Nothing | Insert or update a stat; `executor` accepts a transaction executor |
