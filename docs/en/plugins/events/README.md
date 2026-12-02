# Events

[Plugins](../README.md) › Events

Plugins subscribe with `api.on(eventName, handler, options)`. Event names are built in; a wrong name is warned about and ignored. Each event has its own page; add new ones in the same format.

| Event | Fires when | Mode |
| --- | --- | --- |
| [onPlayerChat](onPlayerChat.md) | A player sends chat | `sequential` |
| [onPlayerConnect](onPlayerConnect.md) | A player connects | `parallel` |
| [onPlayerDisconnect](onPlayerDisconnect.md) | A player disconnects | `parallel` |

`sequential` runs handlers by `priority` and can be stopped by `cancel()`. `parallel` runs handlers concurrently, and `cancel()` has no effect.
