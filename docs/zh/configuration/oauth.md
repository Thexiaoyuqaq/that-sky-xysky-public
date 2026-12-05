# oauth.yml

[配置](README.md) › oauth.yml

华为 OAuth 的配置在 `config/oauth.yml`，启动时或调用[配置重载](../plugins/api/config.md#重新加载)时读取。

```yaml
huawei:
  enabled: false
  clientId: "105091411"
  clientSecret: ""
  scope: "openid profile"
  authorizeUrl: "https://oauth-login.cloud.huawei.com/oauth2/v3/authorize"
  tokenUrl: "https://oauth-login.cloud.huawei.com/oauth2/v3/token"
  redirectUri: "https://live.radiance.thatgamecompany.com/account/auth/oauth_redirect"
  returnUrl: ""
  timeoutMs: 5000
```

| 键 | 说明 |
| --- | --- |
| `enabled` | 关闭时两个 OAuth 端点都返回 503 页面 |
| `clientId` | 默认 `105091411`，是官方抓包值，和默认回调成对使用 |
| `clientSecret` | 服务端密钥，抓包里没有；需要自己的客户端时从 AppGallery Connect 复制 |
| `scope` | 默认 `openid profile` |
| `redirectUri` | 默认官方回调。要接收自己的回调时，和 `clientId` / `clientSecret` 一起换成自己 AGC 客户端的三项，并与华为后台登记一致 |
| `returnUrl` | 可选深链模板，结果页支持 `{user_id}`、`{player_id}`、`{alias}` |
| `timeoutMs` | 换 token 的超时时间 |

端点、登录流程、建号规则和排查见 [OAuth 登录](../oauth/README.md)。
