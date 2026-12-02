# Writing plugins

[Plugins](README.md) › Writing plugins

The properties and methods available on `api` are in the [API reference](api/README.md).

## Module format

```js
module.exports = {
  name: 'my-plugin',
  version: '1.0.0',

  init(api) {
    api.logger.info('loaded');
  },

  dispose() {
    // Called on reload or unload
  },
};
```

- `init(api)` must be a function, or the plugin is skipped.
- `init` is called synchronously. A returned Promise is not awaited; manage async work yourself.
- If `init` throws, the plugin is not enabled and any registered listeners or routes are removed.
- `dispose()` is called on reload, also synchronously. Promises are not awaited.
- If `name` is omitted, the file name is used.

## Subscribing to events

```js
api.on('onPlayerChat', async (event) => {
  // ...
}, { priority: 10 });
```

- Event names are built in. A wrong name is warned about and ignored.
- `priority` defaults to 0. Lower runs first; equal priorities keep registration order.
- `on()` returns `api`, so calls can be chained.
- The event list is in [Events](events/README.md).

## Registering HTTP routes

```js
api.route('GET /plugin/hello', (req, res) => {
  res.json({ ok: true });
});
```

See [HTTP routes](http-routes.md) for the details.

## Event object

Every event extends `BaseEvent`:

| Member | Description |
| --- | --- |
| `event.req` / `event.res` | Express request and response; null for non-HTTP events |
| `event.userId` | Player ID; from `req.ctx.userId` for HTTP events, from connection info otherwise |
| `cancel(response?)` | Cancel the event. A passed `response` becomes the response |
| `isCancelled()` | Whether it has been cancelled |
| `setResponse(payload)` / `getResponse()` | Set or read the response |
| `setMeta` / `getMeta` / `hasMeta` / `mergeMeta` / `getAllMeta` | Per-dispatch data |

## Order and cancellation

- `sequential` events run one at a time by `priority`. After `cancel()`, later plugins do not run.
- `parallel` events run concurrently. `cancel()` has no effect.
- Handler exceptions are caught and logged; other plugins are unaffected.

## Metadata

Do not `require` one plugin from another. Pass values through metadata:

```js
event.setMeta('spamScore', 7);
const score = event.getMeta('spamScore', 0);
```

Metadata lives for one dispatch only. It does not leak into the request or response, and it does not carry over to the next message.

## Logging

```js
api.logger.info('...');
api.logger.warn('...');
api.logger.error('...');
api.logger.success('...');
```

Output is prefixed with `[Plugin:pluginName]`.
