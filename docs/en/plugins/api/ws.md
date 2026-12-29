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
await api.ws.sendChat(senderId, {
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

Return value (`Promise<boolean>`): with `toUserId`, whether the send succeeded (`false` when suppressed); when broadcasting, `true` if at least one online player received it.

Like `/account/chat/send`, it checks the friendship: when either direction has `blocked` / `soft_deleted` / `mute`, the message is not delivered; `toUserId` is filtered the same way.

Note: `sendChat` sends the WebSocket message directly and does not go through `POST /account/chat/send`, so `onPlayerChat` plugins are not triggered.

## Server-push message types

Clients dispatch on the message `type`. Besides the business events below, the server sends connection-level messages (`pong`, `error`, `oder_id_registered`) during connection setup and heartbeat; those are not business events and are not listed here.

Every business push goes to **online** players only: messages for offline players are dropped, never queued or replayed.

### Friend presence

#### `online` — a friend came online
```json
{
  "type": "online",
  "friend_id": "uuid-string",
  "level_id": 0,
  "show_alert": true,
  "nickname": "the recipient's nickname for this friend, 新朋友 when unset"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `friend_id` | string | ✓ | The friend's UUID |
| `level_id` | int | ✗ | The friend's level ID, defaults to 0 |
| `show_alert` | bool | ✓ | `true` only for mutual friends; drives the client's online popup / local notification |
| `nickname` | string | ✗ | Friend nickname used by the notification |

Triggered when a friend's WS connection opens (`notifyFriendsOnline`), and when a friendship is established while both are online (`notifyNewFriendshipOnline`, with `show_alert: false`).

#### `offline` — a friend went offline
```json
{ "type": "offline", "friend_id": "uuid-string" }
```

Triggered when a friend's WS closes (`notifyFriendsOffline`, `notifyFriendPairPresence`).

#### `friends_updated` — friend list changed
```json
{ "type": "friends_updated" }
```

Triggered on friend list changes (`notifyrefreshFriends`); the client refreshes its friend list.

#### `accept_invite` — an invite was accepted
```json
{
  "type": "accept_invite",
  "token_id": "uuid-string",
  "friend_id": "uuid-string",
  "nickname": "the inviter-side nickname"
}
```

Triggered by a successful `POST /account/accept_invite`, pushed to the invite creator (`notifyInviteAccepted`).

### Chat

#### `chat` — chat message
```json
{
  "type": "chat",
  "sig": "signature",
  "sender_id": "uuid-string",
  "result": "success",
  "msg_id": "uuid-string",
  "msg": "message text",
  "lvl": "level id",
  "ch": "channel"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `sender_id` | string | ✓ | Sender UUID |
| `msg` | string | ✓ | Text; on the local channel non-friends get an ellipsis mask |
| `sig` | string | ✗ | Message signature |
| `result` | string | ✗ | `"success"` normally; `"denied"` when rejected (e.g. muted) |
| `msg_id` | string | ✗ | Message ID |
| `lvl` | string/int | ✗ | Level ID |
| `ch` | string/int | ✗ | Channel |

Triggered by `POST /account/chat/send` (sender echo and room/fleet fan-out) and by the plugin `api.ws.sendChat`.

### Social / notifications

#### `penpal_message` — pen pal post reminder
```json
{ "type": "penpal_message", "nickname": "the recipient's nickname for the sender, 新朋友 when unset" }
```

Triggered when `POST /service/social-feed/api/v1/create` creates a post with `pool_type = "SocialFeedPenpal"`; pushed to the recipient named in `extra_data.posted_to`.

#### `gift_message` — free gift reminder
```json
{ "type": "gift_message", "nickname": "the recipient's nickname for the giver", "gift_type": "gift_wax" }
```

Triggered after `POST /service/relationship/api/v1/free_gifts/send` claims a gift.

#### `text_translate` — translation result
```json
{ "type": "text_translate", "msg": "translated text", "message_id": 12345 }
```

Triggered when `POST /account/translate` finishes, pushed back to the requester.

### Inbox / inventory

#### `inbox_attachment` — attachment / inventory update
```json
{
  "type": "inbox_attachment",
  "update_unlocks": [ ... ],
  "update_currency": { ... },
  "update_consumable": [ ... ]
}
```

Fields appear as needed. Triggered by mail attachment redemption (`RedeemMessage`, which also carries `message`) and by admin edits to a player's currency/items/consumables.

#### `ugc_update` — full consumables refresh
```json
{ "type": "ugc_update", "update_consumables": true }
```

Triggered when the consumable list for `inbox_attachment` exceeds 50 items; the client re-fetches everything.


### Plugin-defined

Plugins may send any `type` via `api.ws.sendToUser(userId, { type: '...', ... })`; the client ignores unknown types without erroring.
