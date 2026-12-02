# config

[Plugins](../README.md) › [API](README.md) › config

| Member | Description |
| --- | --- |
| `api.config` | Current config object |
| `api.reloadConfig()` | Reload config |
| `api.getRawConfig()` | Raw config |

```js
const port = api.config.server?.http?.port;
const raw = api.getRawConfig();
api.reloadConfig();
```

Config comes from `config/config.yml` and `config/cache.yml`. Call `reloadConfig()` for changes to take effect.
