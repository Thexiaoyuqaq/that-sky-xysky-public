# HTTP routes

[Plugins](README.md) › HTTP routes

Plugins can register their own HTTP endpoints with `api.route`.

## Registering

```js
api.route('POST /plugin/report', async (req, res) => {
  res.json({ ok: true });
}, { public: true });
```

`routeStr` is `METHOD path`. Supported methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`.

## Path rules

- A leading `/` is added if missing.
- A trailing `/` is removed, except for the root path `/`.
- Paths are case-sensitive.
- `:param` segments are supported:

```js
api.route('GET /plugin/user/:id', (req, res) => {
  res.json({ id: req.params.id });
});
```

Matched parameters are merged into `req.params` and URL-decoded.

## Request

| Property | Description |
| --- | --- |
| `req.params` | Path parameters |
| `req.body` | Parsed request body |
| `req.pluginRoute` | `{ pluginName, method, path }` |
| `req.headers` | Request headers |

## Response

The handler is responsible for responding:

```js
res.json({ ok: true });
res.status(404).json({ error: 'not found' });
```

Calling `next()` continues to later routes, but that is rarely needed. Thrown errors go to the global error handler.

## Conflicts

- If two plugins register the same `method + path`, the later one fails and the conflict is logged.
- The same plugin registering the same route again overwrites it.
- Parameter routes are not checked for conflicts; the first registered match wins.

## Authentication

**Plugin routes bypass the built-in session check and ban check.** The built-in middleware passes any plugin route through, so the plugin must verify identity itself.

`{ public: true }` is recorded and can be queried with `httpRegistry.isPublicPluginRoute()`, but the built-in middleware does not use it.

## Relationship to built-in endpoints

Plugin middleware runs before the built-in router. If a plugin registers the same `method + path` as a built-in endpoint, the plugin handles it and the built-in endpoint never runs.

## Unloading

Reloading a plugin removes all routes it registered.
