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

Config comes from `config/config.yml`, `config/cache.yml`, `config/module.yml` and `config/oauth.yml`. Call `reloadConfig()` after editing `config.yml` / `cache.yml`; `module.yml` / `oauth.yml` are read at startup and need a restart.
