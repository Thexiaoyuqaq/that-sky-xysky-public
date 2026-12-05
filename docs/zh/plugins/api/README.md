# API 参考

[插件](../README.md) › API

`init(api)` 拿到的对象。事件订阅见 [编写插件](../writing.md)，HTTP 路由见 [HTTP 路由](../http-routes.md)。

## 基本信息

| 属性 | 说明 |
| --- | --- |
| `api.pluginName` | 插件名 |
| `api.pluginDir` | 插件所在目录 |
| `api.meta` | 元数据，合并了模块导出的 `name` / `version` 和 `plugin.json` |

## 文档

| 文档 | 内容 |
| --- | --- |
| [logger](logger.md) | 日志 |
| [db](db/README.md) | 数据库 Repository 索引，按分类查 |
| [database](database.md) | 直接执行 SQL、事务 |
| [staticData](static-data.md) | 静态数据读写和查询 |
| [dailyQuest](daily-quest.md) | 每日任务 |
| [eventEngine](event-engine.md) | 活动引擎 |
| [ws](ws.md) | WebSocket 消息 |
| [config](config.md) | 配置 |
