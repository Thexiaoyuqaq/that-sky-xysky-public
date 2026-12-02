# config

[插件](../README.md) › [API](README.md) › config

| 成员 | 说明 |
| --- | --- |
| `api.config` | 当前配置对象 |
| `api.reloadConfig()` | 重新加载配置 |
| `api.getRawConfig()` | 取原始配置 |

```js
const port = api.config.server?.http?.port;
const raw = api.getRawConfig();
api.reloadConfig();
```

配置来自 `config/config.yml` 和 `config/cache.yml`，改完调用 `reloadConfig()` 才会生效。
