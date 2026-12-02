# onPlayerChat

[Plugins](../README.md) › [Events](README.md) › onPlayerChat

Fires when a player sends chat.

| Item | Value |
| --- | --- |
| Event name | `onPlayerChat` |
| Bound route | `POST /account/chat/send` |
| Mode | `sequential` |

## When it fires

After the request passes schema and required-parameter validation, before the controller's `handle()`. If a plugin cancels, the controller does not run.

`event.userId` comes from `req.ctx.userId`.

## Methods

| Method | Description |
| --- | --- |
| `getMessage()` | Message text, from `body.msg` |
| `setMessage(text)` | Updates both `event.body.msg` and `req.body.msg` |
| `getChannel()` | Channel, from `body.ch` |
| `setChannel(ch)` | Replace the channel |
| `getLevelId()` | Level ID, from `body.lvl` |
| `setLevelId(levelId)` | Replace the level ID |

`event.body` is the validated request body. `event.req` and `event.res` are the Express objects.

## Cancelling

```js
event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
```

With no argument, the client receives `{ result: 'invalid' }`. With an argument, that object becomes the response.

After cancellation, later plugins for the same event do not run.

## Example

```js
api.on('onPlayerChat', async (event) => {
  const msg = event.getMessage() || '';

  if (msg.includes('http://') || msg.includes('https://')) {
    return event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
  }

  event.setMessage(msg.trim());
}, { priority: 10 });
```
