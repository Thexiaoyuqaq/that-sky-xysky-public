# config

[Plugins](../README.md) › [API](README.md) › config

`api.config` is the active configuration object. It contains the validated settings from all four YAML files, with defaults applied. Read properties such as `api.config.server.http.port` or `api.config.udp.uri`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `api.config.get()` | `key: string, fallback?: any` | The value, `fallback`, or `undefined` | Looks up a dot-separated path in raw `config/config.yml`. Uses `fallback` only when the path is missing. |
| `api.getRawConfig()` / `api.config.raw()` | None | `object` | Returns the loaded raw `config/config.yml` object without rereading it. |
| `api.reloadConfig()` / `api.config.reload()` | None | `Promise<object>` | Rereads and validates all four YAML files. Resolves to the updated `api.config`. |

Example:

```js
const port = api.config.server.http.port;
const udpUri = api.config.udp.uri;
const registerLogs = api.config.get('logger.api_register', false);
const rawServer = api.getRawConfig().server;
```

`get()` uses YAML key names: `logger.api_register` corresponds to the runtime property `api.config.logger.apiregister`. Neither `get()` nor `raw()` applies defaults or looks in the other three files. For example, read the Huawei switch from `oauth.yml` via `api.config.oauth.huawei.enabled`. Treat config objects as read-only and do not dump them; they can contain secrets.

## Reloading

```js
await api.reloadConfig();
const udpUri = api.config.udp.uri;
```

- A read, parse, or validation error rejects the promise and keeps the previous configuration. After validation, reload applies the configuration before running the runtime hook; a hook failure does not roll back the changes.
- Reload keeps the same `api.config` object but replaces its nested objects. Read properties again when you need current values.
- Reload does not write config files, restart listeners, or reconnect to the database or Redis. See [Configuration](../../configuration/README.md) for settings that require a restart.

`api.config.applyRuntimeConfig()` is internal. It runs the runtime hook without rereading files.
