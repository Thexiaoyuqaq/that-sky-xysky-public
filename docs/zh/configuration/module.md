# module.yml

[配置](README.md) › module.yml

`udp`、`cdn`、`mqtt` 和 `contentModeration` 在 `config/module.yml`。这些段原来在 `config.yml` 里，启动时会自动迁移过来并从 `config.yml` 删除。

## UDP

```yaml
udp:
  uri: "100.64.15.8:19132"
  fallback: "127.0.0.1:201"
```

`uri` 可以填固定的 UDP 地址，也可以填 QWD 的 `/allocate` 地址。`fallback` 是分配不到房间时给客户端的地址，别填 `127.0.0.1`。部署方式见 [UDP 服务器](../udp.md)。

## CDN

```yaml
cdn:
  request_token: false
  host: "127.0.0.1:1234"
  prefix: ""
  apiKey: ""
  timeoutMs: 3000
```

`request_token` 打开后，登录时会向 `host` 的 `/service/auth/api/v1/token` 要一个玩家级 token，然后把 host、prefix、token 一起给客户端。`request_token` 关闭，或者请求失败时，客户端不会去请求 CDN 资源，但登录不受影响。

`prefix` 会作为 `X-CDN-Prefix` 发给客户端，通常留空。

## MQTT

```yaml
mqtt:
  brokerUrl: ""
  username: ""
  password: ""
```

需要接 MQTT 时再填。留空就是不启用。

## 内容审核

```yaml
contentModeration:
  enabled: true
  apiUrl: "http://127.0.0.1:8787"
  apiToken: ""
  timeoutMs: 3000
  onError: "allow"
  cacheTtlSeconds: 60
  logViolations: true
```

审核走一个独立的 HTTP 服务，不在本仓库里。`apiUrl` 指向那个服务，`apiToken` 要和对方的 token 配置一致。

- `onError`：审核服务挂了怎么办。`allow` 是放行，聊天照常；`block` 是失败即拦截。
- `cacheTtlSeconds`：同一段文本的审核结果缓存多久。
- `logViolations`：是否记录命中违规的内容。

不想用审核就把 `enabled` 设成 `false`。
