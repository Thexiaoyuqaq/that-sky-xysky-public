# reportRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

举报。通过 `api.db.reportRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `listSocialFeedReports` | `filters = {}, pagination = {}` | 数组 | 返回社交动态举报列表 |
| `countSocialFeedReports` | `filters = {}` | 数字 | 返回社交动态举报数量 |
| `getSocialFeedReportStats` | — | 行 | 返回社交动态举报统计 |
| `listPlayerReports` | `filters = {}, pagination = {}` | 数组 | 返回玩家举报列表 |
| `countPlayerReports` | `filters = {}` | 数字 | 返回玩家举报数量 |
| `getPlayerReportStats` | — | 行 | 返回玩家举报统计 |
| `createPlayerReport` | `{ reporterUserId, offenderId, reportType?, message?, socialFeedId?, chatMsg?, createdAt? }` | 无 | 写入玩家举报 |
