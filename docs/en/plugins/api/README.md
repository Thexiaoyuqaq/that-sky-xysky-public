# API reference

[Plugins](../README.md) › API

The object passed to `init(api)`. Event subscription is covered in [Writing plugins](../writing.md), HTTP routes in [HTTP routes](../http-routes.md).

## Basics

| Property | Description |
| --- | --- |
| `api.pluginName` | Plugin name |
| `api.pluginDir` | Plugin directory |
| `api.meta` | Metadata merged from the module's `name` / `version` and `plugin.json` |

## Pages

| Page | Contents |
| --- | --- |
| [logger](logger.md) | Logging |
| [db](db/README.md) | Repository index, grouped by category |
| [database](database.md) | Raw SQL and transactions |
| [staticData](static-data.md) | Reading and querying static data |
| [dailyQuest](daily-quest.md) | Daily quests |
| [eventEngine](event-engine.md) | Event engine |
| [ws](ws.md) | WebSocket messages |
| [config](config.md) | Configuration |
