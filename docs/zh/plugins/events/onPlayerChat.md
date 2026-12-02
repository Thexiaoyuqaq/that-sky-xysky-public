# onPlayerChat

[插件](../README.md) › [事件](README.md) › onPlayerChat

玩家发聊天时触发。

| 项目 | 值 |
| --- | --- |
| 事件名 | `onPlayerChat` |
| 绑定接口 | `POST /account/chat/send` |
| 模式 | `sequential` |

## 触发时机

请求通过 schema 和必填参数校验后，控制器 `handle()` 之前。插件取消后，控制器不会执行。

`event.userId` 来自 `req.ctx.userId`。

## 方法

| 方法 | 说明 |
| --- | --- |
| `getMessage()` | 消息内容，对应 `body.msg` |
| `setMessage(text)` | 同时改 `event.body.msg` 和 `req.body.msg` |
| `getChannel()` | 频道，对应 `body.ch` |
| `setChannel(ch)` | 改频道 |
| `getLevelId()` | 地图 ID，对应 `body.lvl` |
| `setLevelId(levelId)` | 改地图 ID |

`event.body` 是校验后的请求体，`event.req` / `event.res` 是 Express 对象。

## 取消

```js
event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
```

`cancel()` 不传参数时，返回给客户端的是 `{ result: 'invalid' }`。传了参数就用传入的对象作为响应。

取消后同一事件后面的插件不再执行。

## 示例

```js
api.on('onPlayerChat', async (event) => {
  const msg = event.getMessage() || '';

  if (msg.includes('http://') || msg.includes('https://')) {
    return event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
  }

  event.setMessage(msg.trim());
}, { priority: 10 });
```
