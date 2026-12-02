# onPlayerConnect

[插件](../README.md) › [事件](README.md) › onPlayerConnect

玩家建立 WebSocket 连接时触发。

| 项目 | 值 |
| --- | --- |
| 事件名 | `onPlayerConnect` |
| 绑定接口 | 无（非 HTTP 事件） |
| 模式 | `parallel` |

## 触发时机

连接对象创建之后、消息处理之前。事件是 fire-and-forget，不会阻塞连接。

## 方法

| 方法 | 说明 |
| --- | --- |
| `getUuid()` | 玩家 UUID，等同 `event.userId` |
| `getConnectionId()` | 连接 ID |
| `getOderId()` | 客户端传入的 `oder_id`，拼写就是 Oder |
| `getRemoteAddress()` | 客户端地址，优先取 `x-real-ip` |
| `getUserAgent()` | 客户端 User-Agent |

## 行为

- 通知类事件，多个插件并发执行。
- 不要在这里修改玩家数据。
- `cancel()` 对这种事件不生效。

## 示例

```js
api.on('onPlayerConnect', async (event) => {
  api.logger.info(
    `玩家上线 uuid=${event.getUuid()} conn=${event.getConnectionId()} ip=${event.getRemoteAddress()}`
  );
});
```
