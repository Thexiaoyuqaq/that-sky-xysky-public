# seasonRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

季节进度。通过 `api.db.seasonRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `completeSeasonProgress` | `userId, seasonId` | 无 | 将匹配的 `season_progress` 记录标为完成（`completed = 1`）并更新 `updated_at`，不创建新记录 |

此方法只更新赛季进度，不发季卡、不转换季蜡，也不写 `season_finish_<id>` 解锁。内置赛季结算流程见[赛季配置](../../../content.md#赛季配置)。
