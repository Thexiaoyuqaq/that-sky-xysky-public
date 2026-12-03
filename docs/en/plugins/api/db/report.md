# reportRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Reports. Access with `api.db.reportRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `listSocialFeedReports` | `filters = {}, pagination = {}` | Array | Social feed reports |
| `countSocialFeedReports` | `filters = {}` | Number | Social feed report count |
| `getSocialFeedReportStats` | — | Row | Social feed report stats |
| `listPlayerReports` | `filters = {}, pagination = {}` | Array | Player reports |
| `countPlayerReports` | `filters = {}` | Number | Player report count |
| `getPlayerReportStats` | — | Row | Player report stats |
| `createPlayerReport` | `{ reporterUserId, offenderId, reportType?, message?, socialFeedId?, chatMsg?, createdAt? }` | Nothing | Insert a player report |
