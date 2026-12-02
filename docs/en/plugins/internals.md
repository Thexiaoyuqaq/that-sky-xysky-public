# Internals

[Plugins](README.md) › Internals

How the plugin system works.

## Components

| Component | Role |
| --- | --- |
| Loader | Scans `plugins/`, reads `plugin.json`, runs `init` |
| API object | The interface passed to `init(api)` |
| Event registry | Built-in event names and their bound HTTP routes |
| Event base class | Cancellation, response and metadata |
| HTTP route table | Endpoints registered by plugins |
| File watcher | Reloads after changes |

## Startup order

1. Initialize WebSocket
2. Load plugins
3. Start listening for HTTP

The HTTP middleware is mounted during app setup, but routes are looked up per request, so plugins that load later still work.

## Loading

- Skip files and directories starting with `.` or `_`.
- Load `*.js` files and directories containing `index.js`.
- Directory plugins may include `plugin.json`.
- A module must export `init`, or it is skipped.
- Duplicate plugin names: only the first is loaded.
- Event subscriptions are only accepted for events already in the registry.
- A non-finite `priority` is treated as 0.
- Listeners are sorted by `priority` after `init`.
- If `init` throws, the plugin's listeners are removed and its routes are unregistered.

## Event dispatch

### HTTP events

After a request reaches a controller:

1. Build `req.ctx`
2. Validate the schema and required parameters
3. Check whether the route has plugin listeners
4. Run the plugins in order
5. If cancelled, return the plugin's response; otherwise run the controller's `handle`

### WebSocket events

- `onPlayerConnect` fires after the connection object is created
- `onPlayerDisconnect` fires after the connection is removed and `stillOnline` is computed

Both are fire-and-forget. They do not block the connection flow, and errors are only logged.

## sequential and parallel

- `sequential`: runs in order and stops on `cancel()`.
- `parallel`: runs concurrently; `cancel()` has no effect.
- Handler exceptions are caught and logged; other plugins are unaffected.

## Reload

- Watches `.js` and `.json` under `plugins/`.
- Debounced for 200ms.
- On reload, calls `dispose()`, clears plugins, listeners and routes, then loads again.
- In development, changes inside the plugin system also trigger a reload.

## Adding an event

1. Define the event name, bound route and mode (`sequential` / `parallel`).
2. Parse the payload and expose `getXxx()` methods.
3. Emit the event at the trigger point, or route the controller through dispatch.
4. Add a page under `docs/<lang>/plugins/events/` and update the index.
