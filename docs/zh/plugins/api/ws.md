# ws

[插件](../README.md) › [API](README.md) › ws

| 方法 | 说明 |
| --- | --- |
| `sendToUser(userId, message)` | 给单个玩家发消息，返回是否成功 |
| `broadcast(message, excludeUserId?)` | 广播，可排除一个玩家 |
| `isUserOnline(userId)` | 是否在线 |
| `getOnlineUserIds()` | 在线玩家 ID 列表 |
| `sendChat(senderId, options)` | 以某个玩家的身份发聊天 |

## sendToUser / broadcast

`message` 是普通对象，会直接作为 WebSocket 消息发出去：

```js
api.ws.sendToUser(userId, { type: 'notice', text: 'hello' });
api.ws.broadcast({ type: 'notice', text: 'server restart' });
```

## sendChat

```js
api.ws.sendChat(senderId, {
  msg: 'hello',
  lvl: 'Level',
  ch: 'general',
  toUserId: null,
  recordable: false,
  msgId: null,
});
```

| 参数 | 说明 |
| --- | --- |
| `msg` | 消息内容 |
| `lvl` | 地图 ID，不填用 `Unknown` |
| `ch` | 频道 |
| `toUserId` | 填了就只发给这个人；不填就发给所有在线玩家，排除发送者 |
| `recordable` | 是否可录制，参与签名 |
| `msgId` | 消息 ID，不填自动生成 |

会自动生成聊天签名（`sig`），payload 结构是：

```json
{
  "type": "chat",
  "sig": "...",
  "sender_id": "...",
  "result": "success",
  "msg_id": "...",
  "msg": "...",
  "lvl": "...",
  "ch": "..."
}
```

返回值：指定 `toUserId` 时返回是否发送成功；广播时只要发给了至少一个在线玩家就返回 `true`。

注意：`sendChat` 直接发 WebSocket 消息，不经过 `POST /account/chat/send`，所以不会再触发 `onPlayerChat` 插件。
