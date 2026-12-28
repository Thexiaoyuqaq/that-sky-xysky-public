# reportRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

举报。通过 `api.db.reportRepository` 访问。数据在 `social_feed_reports`（社交动态举报）与 `player_reports`（玩家举报）两张表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `listSocialFeedReports` | `filters = {}, pagination = {}` | 数组 | 返回社交动态举报列表（关联 `social_feeds` 取动态信息），按举报时间倒序 |
| `countSocialFeedReports` | `filters = {}` | 数字 | 返回社交动态举报数量 |
| `getSocialFeedReportStats` | — | `{ total, last24h, uniqueReporters }` | 社交动态举报统计 |
| `listPlayerReports` | `filters = {}, pagination = {}` | 数组 | 返回玩家举报列表，按举报时间倒序 |
| `countPlayerReports` | `filters = {}` | 数字 | 返回玩家举报数量 |
| `getPlayerReportStats` | — | `{ total, last24h, uniqueReporters }` | 玩家举报统计 |
| `createPlayerReport` | `{ reporterUserId, offenderId, reportType = 0, message = '', socialFeedId = null, chatMsg = null, createdAt = 当前秒 }` | 无 | 写入玩家举报（`state = 'open'`） |

## 筛选参数（filters）

社交动态举报 `listSocialFeedReports / countSocialFeedReports`：

| 字段 | 说明 |
| --- | --- |
| `reporterId` | 匹配 `r.user_id` 前缀 |
| `offenderId` | 匹配 `r.author_id`、动态的 `author_id`、`user_id` 任一前缀 |
| `socialFeedId` | 匹配 `social_feed_id` 前缀 |
| `poolType` / `poolName` | 精确匹配动态的 `pool_type` / `pool_name` |
| `query` | 关键字模糊匹配动态正文与 `social_feed_id` |

玩家举报 `listPlayerReports / countPlayerReports`：

| 字段 | 说明 |
| --- | --- |
| `reporterId` | 匹配 `reporter_user_id` 前缀 |
| `offenderId` | 匹配 `offender_id` 前缀 |
| `socialFeedId` | 匹配 `social_feed_id` 前缀 |
| `sourceKind` | `'chat'` 只取 `chat_msg` 非空；`'player'` 只取 `chat_msg` 为空 |
| `query` | 关键字模糊匹配置 `message / chat_msg / offender_id` |

`pagination`：`{ page = 1, limit = 20 }`；社交动态举报 `limit` 上限 200，玩家举报上限 5000。

## 返回字段

- `listSocialFeedReports` 每项：`id, social_feed_id, reporter_user_id, reported_author_id, report_created_at, feed_user_id, feed_author_id, pool_type, pool_name, level_id, message, state, comments_enabled, children_enabled, create_at, expire_at, total_report_count, total_hide_count, total_like_count, extra_data`。
- `listPlayerReports` 每项：`id, reporter_user_id, offender_id, report_type, message, social_feed_id, chat_msg, state, report_created_at`。
- 两个 `stats` 都是 `{ total, last24h, uniqueReporters }`：总数、最近 24 小时数、不同举报人数。
- `createPlayerReport` 的 `chat_msg` 非空时，管理端会把它归为聊天举报来源。

## 示例

```js
const reports = api.db.reportRepository;
await reports.createPlayerReport({ reporterUserId: userId, offenderId: targetId, reportType: 0, message: '违规内容' });
const { total } = await reports.getPlayerReportStats();
const list = await reports.listSocialFeedReports({ poolType: 'SocialFeedPool' }, { page: 1, limit: 50 });
```
