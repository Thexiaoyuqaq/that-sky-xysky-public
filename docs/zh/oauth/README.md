# OAuth 登录

[文档](../../README.md) › OAuth 登录

XYSky 支持华为（Huawei）OAuth 登录。配置单独放在 `config/oauth.yml`，不和其他游戏配置混在一起。

## 两种华为登录

1. 客户端本机 HMS 登录：游戏直接带 `external_credentials` 调 `/account/auth/login` 或 `/account/auth/create`。
2. 网页 OAuth：客户端在 WebView 里打开 `/account/auth/oauth_signin?type=Huawei`，走华为网页授权，完成后回到 `/account/auth/oauth_redirect`。

本页说的是第 2 种。两条路最终都落到同一组账号接口和同一张 `users_binds` 表。

## 端点

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| GET | `/account/auth/oauth_signin?type=Huawei&token=` | 返回 meta refresh 页面，跳到华为授权页 |
| GET | `/account/auth/oauth_redirect?code=...&state=Huawei-...` | 用 code 换 id_token，解析 `sub` 和 `nickname` |

`oauth_signin` 的跳转参数与 0.35.6 抓包一致：`client_id`、`redirect_uri`、`response_type=code`、`scope`、`nonce`、`state=Huawei-<redirect_uri>`。

`oauth_redirect` 只做身份验证：`users_binds` 里能查到华为绑定就显示成功页，查不到就提示回游戏创建账号。它不会自己建号，也不会下发会话。

## 配置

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
| `enabled` | 关闭时两个端点都返回 503 页面 |
| `clientId` | 默认 `105091411`，是官方 0.35.6 抓包里看到的客户端 ID |
| `clientSecret` | 服务端密钥，抓包里没有；使用自己的 AGC 客户端时从 AppGallery Connect 复制 |
| `scope` | 默认 `openid profile` |
| `redirectUri` | 默认官方回调。要接收自己的回调时，和 `clientId` / `clientSecret` 一起换成自己 AGC 客户端的三项，并与华为后台登记一致 |
| `returnUrl` | 可选深链模板，结果页支持 `{user_id}`、`{player_id}`、`{alias}` |
| `timeoutMs` | 换 token 的超时时间 |

> 默认的 `clientId` 和 `redirectUri` 属于同一个官方客户端，所以 `oauth_signin` 不会报 `redirect_uri not registered`。但官方回调落在官方服务器，私服收不到 code。只改 `redirectUri` 而不换 `clientId` 会报 1101 / 20023；要自己接收回调，三项必须一起换。

## 登录和建号

- `type: Local` 的登录在找不到账号时会直接在 `/login` 里创建（兼容只调 login 的本地客户端）。
- 其它类型（包括华为等第三方）找不到账号时返回 `{ "result": "not_found" }`，需要走 `/account/auth/create`。
- 新账号走 `/account/auth/create` 时，带华为凭据会把绑定写进 `users_binds`。
- 之后同一个华为 `player_id` 再登录，会按绑定反查回同一个账号。

客户端一般先调 login，收到 `not_found` 再调 create。这是官方行为，不是错误。

## 上线步骤

应用 `oauth.yml` 的改动时，可以重启服务，也可以通过插件[重载配置](../plugins/api/config.md#重新加载)。

只用官方默认值，让 signin 正常跳转：

1. 把 `enabled` 改成 `true`，应用配置。
2. 浏览器打开 `https://你的域名/account/auth/oauth_signin?type=Huawei`，应该跳到华为登录页，不再报 1101。
3. 授权完成后会回到官方服务器，私服不会收到回调；实际登录仍由客户端带 `external_credentials` 调 login/create。

要让回调回到自己的服务器：

1. 在 AppGallery Connect 创建 OAuth 客户端，拿到 `clientId` 和 `clientSecret`。
2. 回调登记 `https://你的域名/account/auth/oauth_redirect`，和 `config/oauth.yml` 保持一致。
3. 同时替换 `clientId` / `clientSecret` / `redirectUri` 三项，应用配置。
4. 授权完成后看服务端日志，确认 `oauth_redirect` 走到了绑定查询。

## 排查

- **signin 返回 503**：`enabled` 没开，或者 `clientId` 为空。
- **华为返回 `redirect_uri not registered`（1101 / 20023）**：`clientId` 和 `redirectUri` 不属于同一个 AGC 客户端，或者回调地址没有在华为后台登记、有细微差异（协议、端口、结尾斜杠）。
- **华为提示 redirect_uri 不匹配**：`redirectUri` 和后台登记值不一致，注意协议、端口和结尾斜杠。
- **redirect 显示“华为账号验证失败”**：`clientSecret` 不对，或者换 token 时用的 `redirect_uri` 和授权时不一致。
- **登录一直返回 not_found**：这个华为账号还没绑定过，先走一次 create。
