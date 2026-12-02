# ws

[Plugins](../README.md) › [API](README.md) › ws

| Method | Description |
| --- | --- |
| `sendToUser(userId, message)` | Send to one player; returns success |
| `broadcast(message, excludeUserId?)` | Broadcast, optionally excluding one player |
| `isUserOnline(userId)` | Whether the player is online |
| `getOnlineUserIds()` | Online player IDs |
| `sendChat(senderId, options)` | Send chat as a player |

## sendToUser / broadcast

`message` is a plain object and is sent as the WebSocket message:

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

| Option | Description |
| --- | --- |
| `msg` | Message text |
| `lvl` | Level ID; defaults to `Unknown` |
| `ch` | Channel |
| `toUserId` | Send only to this player; omit to send to everyone online except the sender |
| `recordable` | Whether it can be recorded; included in the signature |
| `msgId` | Message ID; generated when omitted |

A chat signature (`sig`) is generated automatically. The payload looks like this:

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

Return value: with `toUserId`, whether the send succeeded; when broadcasting, `true` if at least one online player received it.

Note: `sendChat` sends the WebSocket message directly and does not go through `POST /account/chat/send`, so `onPlayerChat` plugins are not triggered.
