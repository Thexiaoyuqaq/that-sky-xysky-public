# forgeRateRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

锻造速率。通过 `api.db.forgeRateRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getForgeRates` | `userId` | 行或 `null` | 返回锻造速率整行 |
| `initForgeRates` | `userId` | 行 | 不存在才创建，返回当前记录 |
| `resetForgeRates` | `userId` | 行 | 当日蜡烛、当日光、等级和重置时间归零/复位，返回最新记录 |
