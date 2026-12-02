# achievementRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

成就统计。通过 `api.db.achievementRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getAchievementStats` | `userId` | 数组 | 返回该玩家的全部统计行（`stat_type`、`stat_value`、`updated_at`） |
| `getAchievementStat` | `userId, statType` | 行或 `null` | 返回单个统计类型 |
| `upsertAchievementStat` | `userId, statType, statValue, executor?` | 无 | 插入或更新统计值；`executor` 可传事务执行器 |
