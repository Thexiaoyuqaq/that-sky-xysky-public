# onPlayerDisconnect

[插件](../README.md) › [事件](README.md) › onPlayerDisconnect

玩家断开连接时触发。

| 项目 | 值 |
| --- | --- |
| 事件名 | `onPlayerDisconnect` |
| 绑定接口 | 无（非 HTTP 事件） |
| 模式 | `parallel` |

## 触发时机

连接从连接表删除后，`stillOnline` 计算完。事件是 fire-and-forget，不会阻塞断开流程。

## 方法

| 方法 | 说明 |
| --- | --- |
| `getUuid()` | 玩家 UUID，等同 `event.userId` |
| `getConnectionId()` | 连接 ID |
| `getCode()` | 断开码 |
| `getReason()` | 断开原因，可能是 `null` |
| `isStillOnline()` | 是否还有其他连接在线 |

## 行为

- 通知类事件，多个插件并发执行。
- 不要在这里修改玩家数据。
- `cancel()` 对这种事件不生效。
- `isStillOnline()` 为 true 表示玩家还有别的连接，比如换设备重连。

## 示例

```js
api.on('onPlayerDisconnect', async (event) => {
  api.logger.info(
    `玩家下线 uuid=${event.getUuid()} code=${event.getCode()} 仍在线=${event.isStillOnline()}`
  );
});
```
