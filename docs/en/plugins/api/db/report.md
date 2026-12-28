# reportRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Reports. Access with `api.db.reportRepository`. Data in `social_feed_reports` (social feed reports) and `player_reports` (player reports).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `listSocialFeedReports` | `filters = {}, pagination = {}` | Array | Social feed report list (joined with `social_feeds` for post info), newest first |
| `countSocialFeedReports` | `filters = {}` | Number | Social feed report count |
| `getSocialFeedReportStats` | — | `{ total, last24h, uniqueReporters }` | Social feed report stats |
| `listPlayerReports` | `filters = {}, pagination = {}` | Array | Player report list, newest first |
| `countPlayerReports` | `filters = {}` | Number | Player report count |
| `getPlayerReportStats` | — | `{ total, last24h, uniqueReporters }` | Player report stats |
| `createPlayerReport` | `{ reporterUserId, offenderId, reportType = 0, message = '', socialFeedId = null, chatMsg = null, createdAt = now (sec) }` | Nothing | Insert a player report (`state = 'open'`) |

## Filters

Social feed reports (`listSocialFeedReports / countSocialFeedReports`):

| Field | Meaning |
| --- | --- |
| `reporterId` | prefix match on `r.user_id` |
| `offenderId` | prefix match on `r.author_id`, the post's `author_id` or `user_id` |
| `socialFeedId` | prefix match on `social_feed_id` |
| `poolType` / `poolName` | exact match on the post's `pool_type` / `pool_name` |
| `query` | fuzzy match on the post text and `social_feed_id` |

Player reports (`listPlayerReports / countPlayerReports`):

| Field | Meaning |
| --- | --- |
| `reporterId` | prefix match on `reporter_user_id` |
| `offenderId` | prefix match on `offender_id` |
| `socialFeedId` | prefix match on `social_feed_id` |
| `sourceKind` | `'chat'` only rows with non-empty `chat_msg`; `'player'` only rows with empty `chat_msg` |
| `query` | fuzzy match on `message / chat_msg / offender_id` |

`pagination`: `{ page = 1, limit = 20 }`; the limit cap is 200 for social feed reports and 5000 for player reports.

## Row fields

- `listSocialFeedReports` items: `id, social_feed_id, reporter_user_id, reported_author_id, report_created_at, feed_user_id, feed_author_id, pool_type, pool_name, level_id, message, state, comments_enabled, children_enabled, create_at, expire_at, total_report_count, total_hide_count, total_like_count, extra_data`.
- `listPlayerReports` items: `id, reporter_user_id, offender_id, report_type, message, social_feed_id, chat_msg, state, report_created_at`.
- Both stats are `{ total, last24h, uniqueReporters }`: total count, count in the last 24 hours, distinct reporters.
- A `createPlayerReport` row with non-empty `chat_msg` is listed under the chat report source in the admin panel.

## Example

```js
const reports = api.db.reportRepository;
await reports.createPlayerReport({ reporterUserId: userId, offenderId: targetId, reportType: 0, message: 'bad content' });
const { total } = await reports.getPlayerReportStats();
const list = await reports.listSocialFeedReports({ poolType: 'SocialFeedPool' }, { page: 1, limit: 50 });
```
