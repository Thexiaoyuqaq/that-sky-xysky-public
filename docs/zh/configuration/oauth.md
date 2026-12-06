# oauth.yml

[配置](README.md) › oauth.yml

Huawei / Steam 的登录与绑定配置在 `config/oauth.yml`，启动时或调用[配置重载](../plugins/api/config.md#重新加载)时读取。

## huawei

```yaml
huawei:
  enabled: false
  clientId: "105091411"
  clientSecret: ""
  scope: "openid profile"
  authorizeUrl: "https://oauth-login.cloud.huawei.com/oauth2/v3/authorize"
  tokenUrl: "https://oauth-login.cloud.huawei.com/oauth2/v3/token"
  userInfoUrl: "https://oauth-login.cloud.huawei.com/oauth2/v3/userinfo"
  redirectUri: "https://live.radiance.thatgamecompany.com/account/auth/oauth_redirect"
  returnUrl: ""
  timeoutMs: 5000
```

| 键 | 说明 |
| --- | --- |
| `enabled` | 关闭时 Huawei 端点返回 503 |
| `clientId` | 默认 `105091411`，官方 0.35.6 抓包值，和默认回调成对使用 |
| `clientSecret` | 服务端密钥，抓包里没有；使用自己的 AGC 客户端时从 AppGallery Connect 复制 |
| `scope` | 默认 `openid profile` |
| `authorizeUrl` / `tokenUrl` | 华为 OAuth 端点，通常不用改 |
| `userInfoUrl` | id_token 没有 `openid` 时用它补取 |
| `redirectUri` | 默认官方回调。要接收自己的回调时，和 `clientId` / `clientSecret` 一起换成自己 AGC 客户端的三项，并与华为后台登记一致 |
| `returnUrl` | 可选深链模板，支持 `{user_id}`、`{player_id}`、`{alias}`、`{session}` |
| `timeoutMs` | 换 token / 取 userinfo 的超时时间 |

## steam

```yaml
steam:
  enabled: false
  realm: ""
  redirectUri: ""
  returnUrl: ""
  apiKey: ""
  verifyUrl: "https://steamcommunity.com/openid/login"
  profilesUrl: "https://api.steampowered.com/ISteamUser/GetPlayerSummaries/v2/"
  timeoutMs: 5000
```

| 键 | 说明 |
| --- | --- |
| `enabled` | 关闭时 Steam 端点返回 503 |
| `realm` | OpenID realm。留空时按请求 Host 推导为 `https://<host>/account/auth/` |
| `redirectUri` | OpenID return_to。留空时推导为 `https://<host>/account/auth/oauth_redirect`；协议固定为 https |
| `returnUrl` | 可选深链模板，支持 `{user_id}`、`{player_id}`、`{alias}`、`{session}` |
| `apiKey` | 可选 Steam Web API key，只用于取昵称（alias）；不配也能绑定 |
| `verifyUrl` / `profilesUrl` | Steam OpenID / 资料端点，通常不用改 |
| `timeoutMs` | `check_authentication` / 取资料的超时时间 |

> Steam 默认 `realm` / `redirectUri` 留空，按请求 Host 推导；公网域名和请求 Host 不一致时两项一起显式填写，且 `realm` 必须是 `redirectUri` 的前缀。

端点、网页/原生流程、device_token 和排查见 [OAuth 登录](../oauth/README.md)。
