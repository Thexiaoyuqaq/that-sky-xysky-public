# 事件

[插件](../README.md) › 事件

插件用 `api.on(事件名, 处理函数, 选项)` 订阅事件。事件名是内置的，写错会警告并忽略。每个事件单独一篇，后面加新事件时按这个格式补。

| 事件 | 触发时机 | 模式 |
| --- | --- | --- |
| [onPlayerChat](onPlayerChat.md) | 玩家发聊天 | `sequential` |
| [onPlayerConnect](onPlayerConnect.md) | 玩家连接 | `parallel` |
| [onPlayerDisconnect](onPlayerDisconnect.md) | 玩家断开 | `parallel` |

`sequential` 按 `priority` 依次执行，可以被 `cancel()` 中断；`parallel` 并发执行，`cancel()` 不生效。
