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
await api.ws.sendChat(senderId, {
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

返回值（`Promise<boolean>`）：指定 `toUserId` 时返回是否发送成功（被屏蔽时为 `false`）；广播时只要成功发给了至少一个在线玩家就返回 `true`。

与 `/account/chat/send` 一样会检查好友关系：发送者与该玩家之间任一方向存在 `blocked` / `soft_deleted` / `mute` 时不投递；`toUserId` 也被同样过滤。

注意：`sendChat` 直接发 WebSocket 消息，不经过 `POST /account/chat/send`，所以不会再触发 `onPlayerChat` 插件。

## 服务端主动推送的消息类型

客户端按消息的 `type` 字段分发处理。除下表所列事件外，服务端还会在 WS 建连、心跳等场景发送连接层消息（`pong`、`error`、`oder_id_registered`），它们不是业务事件，这里不展开。

所有业务推送都只发给**在线**玩家：离线玩家的消息直接丢弃，不排队、不补发。

### 好友状态

#### `online` — 好友上线
```json
{
  "type": "online",
  "friend_id": "uuid-string",
  "level_id": 0,
  "show_alert": true,
  "nickname": "接收方给该好友的备注，无备注为 新朋友"
}
```

| 字段 | 类型 | 必须 | 说明 |
| --- | --- | --- | --- |
| `friend_id` | string | ✓ | 上线好友的 UUID |
| `level_id` | int | ✗ | 好友所在关卡 ID，默认 0 |
| `show_alert` | bool | ✓ | 只有双向好友才为 `true`，触发客户端的上线弹窗/本地通知 |
| `nickname` | string | ✗ | 好友备注，用于通知显示 |

触发场景：好友 WS 连接建立（`notifyFriendsOnline`），以及两个好友同时在线时建立好友关系（`notifyNewFriendshipOnline`，此时 `show_alert: false`）。

#### `offline` — 好友离线
```json
{ "type": "offline", "friend_id": "uuid-string" }
```

触发场景：好友 WS 断开（`notifyFriendsOffline`、`notifyFriendPairPresence`）。

#### `friends_updated` — 好友列表更新
```json
{ "type": "friends_updated" }
```

触发场景：好友列表发生变化（`notifyrefreshFriends`），客户端收到后刷新好友列表。

#### `accept_invite` — 邀请被接受
```json
{
  "type": "accept_invite",
  "token_id": "uuid-string",
  "friend_id": "uuid-string",
  "nickname": "邀请人视角的备注"
}
```

触发场景：`POST /account/accept_invite` 成功后推送给邀请创建者（`notifyInviteAccepted`）。

### 聊天

#### `chat` — 聊天消息
```json
{
  "type": "chat",
  "sig": "签名",
  "sender_id": "uuid-string",
  "result": "success",
  "msg_id": "uuid-string",
  "msg": "消息内容",
  "lvl": "关卡 ID",
  "ch": "频道"
}
```

| 字段 | 类型 | 必须 | 说明 |
| --- | --- | --- | --- |
| `sender_id` | string | ✓ | 发送者 UUID |
| `msg` | string | ✓ | 消息内容；本地频道对非好友是省略号掩码 |
| `sig` | string | ✗ | 消息签名 |
| `result` | string | ✗ | `"success"` 正常；`"denied"` 表示被拒绝（如禁言） |
| `msg_id` | string | ✗ | 消息 ID |
| `lvl` | string/int | ✗ | 关卡 ID |
| `ch` | string/int | ✗ | 频道 |

触发场景：`POST /account/chat/send` 的回执（发给发送者本人）与同房间/全服投递（发给其他玩家）；插件 `api.ws.sendChat`。

### 社交 / 通知

#### `penpal_message` — 笔友留言提醒
```json
{ "type": "penpal_message", "nickname": "接收方给发送者的备注，无备注为 新朋友" }
```

触发场景：`POST /service/social-feed/api/v1/create` 创建 `pool_type = "SocialFeedPenpal"` 的动态时，推送给 `extra_data.posted_to` 指定的收件人。

#### `gift_message` — 礼物提醒
```json
{ "type": "gift_message", "nickname": "接收方给赠送者的备注", "gift_type": "gift_wax" }
```

触发场景：`POST /service/relationship/api/v1/free_gifts/send` 领取免费礼物后推送给赠送者视角的收件人。

#### `text_translate` — 翻译结果
```json
{ "type": "text_translate", "msg": "翻译后的文本", "message_id": 12345 }
```

触发场景：`POST /account/translate` 异步翻译完成后回给请求玩家。

### 收件箱 / 背包

#### `inbox_attachment` — 附件/库存更新
```json
{
  "type": "inbox_attachment",
  "update_unlocks": [ ... ],
  "update_currency": { ... },
  "update_consumable": [ ... ]
}
```

三个字段按需出现。触发场景：站内消息附件领取（`RedeemMessage`，此时带 `message` 字段）、管理端修改玩家货币/物品/消耗品。

#### `ugc_update` — 消耗品全量刷新
```json
{ "type": "ugc_update", "update_consumables": true }
```

触发场景：`inbox_attachment` 的消耗品列表超过 50 条时改发此消息，客户端拉全量。


### 插件自定义

插件可以用 `api.ws.sendToUser(userId, { type: '...', ... })` 发送任意 `type` 的消息；客户端对未知 `type` 会忽略，不会报错。
