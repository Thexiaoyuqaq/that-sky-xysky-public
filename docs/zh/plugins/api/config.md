# config

[插件](../README.md) › [API](README.md) › config

`api.config` 是当前生效的配置对象，包含四份 YAML 经校验后得到的设置和默认值。通过属性读取，如 `api.config.server.http.port`、`api.config.udp.uri`。

## 方法

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `api.config.get()` | `key: string, fallback?: any` | 配置值、`fallback` 或 `undefined` | 按点分路径读取原始 `config/config.yml`。只有路径缺失时才用 `fallback`。 |
| `api.getRawConfig()` / `api.config.raw()` | 无 | `object` | 返回当前加载的原始 `config/config.yml` 对象，不重新读盘。 |
| `api.reloadConfig()` / `api.config.reload()` | 无 | `Promise<object>` | 重新读取并校验四份 YAML，成功后返回更新后的 `api.config`。 |

示例：

```js
const port = api.config.server.http.port;
const udpUri = api.config.udp.uri;
const registerLogs = api.config.get('logger.api_register', false);
const rawServer = api.getRawConfig().server;
```

`get()` 使用 YAML 键名：`logger.api_register` 对应运行时属性 `api.config.logger.apiregister`。`get()` 和 `raw()` 都不应用默认值，也不查其他三个文件；例如，读 `oauth.yml` 中的华为开关请用 `api.config.oauth.huawei.enabled`。配置对象可能含有密钥，请按只读使用，不要整份输出。

## 重新加载

```js
await api.reloadConfig();
const udpUri = api.config.udp.uri;
```

- 读取、解析或校验失败时，Promise 会拒绝并保留旧配置。校验通过后先更新配置，再执行运行时钩子；钩子失败时不回滚。
- 重载保留 `api.config` 对象本身，但会替换其中的子对象。需要最新值时，请重新读取属性。
- 重载不写配置文件，也不重启监听器或重建数据库、Redis 连接。哪些设置需要重启，见 [配置](../../configuration/README.md)。

`api.config.applyRuntimeConfig()` 是内部方法，只执行运行时钩子，不重新读盘。
