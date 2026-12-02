# Plugins

[Docs](../../README.md) › Plugins

Plugins live in `plugins/` and load at startup. They can add chat filters, connection logging, HTTP endpoints, and they can call the database and static data directly.

## Shortest example

Drop a `hello.js` into `plugins/`:

```js
module.exports = {
  name: 'hello',
  version: '1.0.0',

  init(api) {
    api.logger.info('hello loaded');

    api.on('onPlayerChat', async (event) => {
      if ((event.getMessage() || '').includes('hello')) {
        event.setMessage('hi');
      }
    });

    api.route('GET /plugin/hello', (req, res) => {
      res.json({ ok: true });
    });
  },
};
```

After a restart:

- Chat containing `hello` becomes `hi`
- `GET /plugin/hello` returns `{ "ok": true }`

## Docs

| Doc | Contents |
| --- | --- |
| [Writing plugins](writing.md) | Module format, `init` / `dispose`, priority, metadata |
| [API reference](api/README.md) | Database, static data, daily quests, events engine, WebSocket, config |
| [HTTP routes](http-routes.md) | Adding endpoints with `api.route` |
| [Events](events/README.md) | Event index, one page per event |
| [Example plugins](examples.md) | The four bundled examples |
| [Internals](internals.md) | How loading, dispatch and reload work |

## Where plugins live

The server looks in this order:

1. `plugins/` under the process working directory
2. `plugins/` under the runtime directory

If neither exists, it creates one under the runtime directory. In a release build this is usually the `plugins/` folder next to the binary.

## Plugin shapes

Single file:

```text
plugins/
└── my-plugin.js
```

Directory:

```text
plugins/
└── my-plugin/
    ├── index.js
    └── plugin.json
```

A single file is the module itself; a directory uses `index.js` as the entry. Both must export `init(api)`.

`plugin.json` is optional:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "enabled": false
}
```

- The plugin name resolves from the module's `name`, then `plugin.json`'s `name`, then the entry file name. For a directory plugin the entry is `index.js`, so the fallback is `index`. The version resolves from the module's `version`, then `plugin.json`'s `version`, then `0.0.0`.
- `enabled: false` skips the plugin.
- A single-file plugin reads `plugins/plugin.json`, which applies to every single-file plugin. Use a directory if you need per-plugin settings.

## Discovery

- Files and directories starting with `.` or `_` are skipped.
- `*.js` files and directories containing `index.js` are loaded.
- `.js.0` is not loaded. That is how a plugin is disabled.
- If two plugins have the same name, only the first is loaded.
- Load order comes from the filesystem and is not guaranteed. Do not rely on one plugin loading before another.

## Loading and reload

Plugins load after WebSocket initialization and before the HTTP server starts listening.

Changing a `.js` or `.json` file under `plugins/` triggers a reload: every plugin's `dispose()` is called, listeners and routes are cleared, then everything is loaded again and `init()` runs. Multiple changes within 200ms are merged.

Renaming `x.js` to `x.js.0` sometimes does not trigger a reload, because the watcher sees the new file name. If it does not take effect, restart, or touch any `.js` file.

Reload runs `init()` again. Do not keep state that must survive a reload in memory; persist it in the database.

## Failures

- `init()` throws: the plugin is not enabled, and any listeners or routes it registered are removed.
- Event handler throws: logged, other plugins are unaffected, and the request does not crash.
- HTTP route handler throws: passed to the global error handler.
- Unknown event name: warned and ignored.
