# onPlayerConnect

[Plugins](../README.md) › [Events](README.md) › onPlayerConnect

Fires when a player establishes a WebSocket connection.

| Item | Value |
| --- | --- |
| Event name | `onPlayerConnect` |
| Bound route | None (non-HTTP event) |
| Mode | `parallel` |

## When it fires

After the connection object is created, before message handling. The event is fire-and-forget and does not block the connection.

## Methods

| Method | Description |
| --- | --- |
| `getUuid()` | Player UUID, same as `event.userId` |
| `getConnectionId()` | Connection ID |
| `getOderId()` | The client's `oder_id`; the spelling is Oder |
| `getRemoteAddress()` | Client address, preferring `x-real-ip` |
| `getUserAgent()` | Client User-Agent |

## Behavior

- Notification event. Handlers run concurrently.
- Do not change player data here.
- `cancel()` has no effect on this event.

## Example

```js
api.on('onPlayerConnect', async (event) => {
  api.logger.info(
    `connected uuid=${event.getUuid()} conn=${event.getConnectionId()} ip=${event.getRemoteAddress()}`
  );
});
```
