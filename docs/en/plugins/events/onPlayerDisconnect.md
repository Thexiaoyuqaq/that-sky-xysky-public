# onPlayerDisconnect

[Plugins](../README.md) › [Events](README.md) › onPlayerDisconnect

Fires when a player disconnects.

| Item | Value |
| --- | --- |
| Event name | `onPlayerDisconnect` |
| Bound route | None (non-HTTP event) |
| Mode | `parallel` |

## When it fires

After the connection is removed from the connection table and `stillOnline` has been computed. The event is fire-and-forget and does not block disconnection.

## Methods

| Method | Description |
| --- | --- |
| `getUuid()` | Player UUID, same as `event.userId` |
| `getConnectionId()` | Connection ID |
| `getCode()` | Disconnect code |
| `getReason()` | Disconnect reason, may be `null` |
| `isStillOnline()` | Whether another connection is still online |

## Behavior

- Notification event. Handlers run concurrently.
- Do not change player data here.
- `cancel()` has no effect on this event.
- `isStillOnline()` returning true means the player still has another connection, for example after switching devices.

## Example

```js
api.on('onPlayerDisconnect', async (event) => {
  api.logger.info(
    `disconnected uuid=${event.getUuid()} code=${event.getCode()} stillOnline=${event.isStillOnline()}`
  );
});
```
