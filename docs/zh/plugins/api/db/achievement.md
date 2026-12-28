# achievementRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

成就统计。通过 `api.db.achievementRepository` 访问。数据在 `achievement_stats` 表，每个玩家的每种 `stat_type` 一行。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getAchievementStats` | `userId` | 数组 | 返回该玩家全部统计行，元素 `{ stat_type, stat_value, updated_at }`；没有记录时返回 `[]` |
| `getAchievementStat` | `userId, statType` | 行或 `null` | 返回单个类型，元素 `{ stat_value, updated_at }` |
| `upsertAchievementStat` | `userId, statType, statValue` | 无 | 按 `(user_id, stat_type)` 插入或更新；`updated_at` 自动写当前 Unix 秒 |

## 示例

```js
await api.db.achievementRepository.upsertAchievementStat(userId, 'friends_made', 3);
const stat = await api.db.achievementRepository.getAchievementStat(userId, 'friends_made');
// stat: { stat_value: 3, updated_at: 1730000000 } | null
const all = await api.db.achievementRepository.getAchievementStats(userId);
```

旧文档里的 `executor` 参数不存在，写操作放进 `api.database.transaction` 即可复用当前事务。
