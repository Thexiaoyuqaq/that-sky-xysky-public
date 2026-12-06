# OAuth 登录

[文档](../../README.md) › OAuth 登录

XYSky 支持 Huawei 和 Steam 的账号登录与绑定。配置单独放在 `config/oauth.yml`，不和其他游戏配置混在一起。

## 三条路径

1. **原生绑定（推荐）**：客户端带游戏会话调 `/account/link_external`、`/account/link_info_external`、`/account/unlink_external`，一次请求完成，不经过 WebView。
2. **原生 HMS**：华为客户端用 HMS SDK 拿到授权码后，直接请求 `/account/auth/oauth_redirect?code=...&state=Huawei~hms://redirect_uri`。
3. **网页 OAuth**：WebView 打开 `/account/auth/oauth_signin?type=Huawei|Steam&token=<device_token>`，授权完成后回到 `/account/auth/oauth_redirect`。

三条路最终都写同一张 `users_binds` 表，登录和创建账号仍走 `/account/auth/login` 和 `/account/auth/create`。

## 端点

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| GET | `/account/auth/oauth_signin?type=Huawei\|Steam&token=<device_token>` | 带上设备 token（或转成 state 票据），返回 302 跳到华为或 Steam 授权页 |
| GET | `/account/auth/oauth_redirect` | 华为 `code` / Steam `openid.*` 回调，返回 JSON |
| POST | `/account/set_device_token` | 会话鉴权，保存账号面板带上的 FCM `device_token` |
| POST | `/account/link_external` | 会话鉴权，原生绑定 Steam / Huawei |
| POST | `/account/link_info_external` | 会话鉴权，查询当前账号的外部绑定 |
| POST | `/account/unlink_external` | 会话鉴权，解绑 Steam / Huawei |

`oauth_signin` 默认返回 **HTTP 302**，让 WebView 原生跳转，最快也最稳。加 `?format=html`（或 `?html=1`）才返回调试用的 HTML 跳转页。

### oauth_redirect 返回 JSON

默认响应：

```json
{ "id": "...", "alias": "...", "token": "..." }
```

Android 客户端（`com.tgc.sky.accounts.OAuth` / `Huawei`）会在 `WebViewClient.shouldOverrideUrlLoading` 里拦截这个 URL，用 `HttpURLConnection` 取回响应并按 JSON 解析：

- `id`：Steam 为 SteamID64，Huawei 为 openid（历史数据可能是 id_token 的 `sub`）
- `alias`：外部账号昵称
- `token`：Huawei 为 `access_token`，Steam 为 `openid.sig`

`id` 和 `token` 必须非空，否则客户端按登录失败处理。失败时返回空 `id` / `token`，并带一个 `error` 便于排查。

> **不要在这里返回 HTML。** 客户端 `new JSONObject(body)` 会报 `json error`，随后按登出处理。需要人类可读页面时用 `?format=html`。

## device_token

`oauth_signin` 的 `token` 不是会话，正常情况下是客户端的 FCM `device_token`：

1. 账号面板打开时，客户端调 `POST /account/set_device_token`（body：`app_id / device_token / production`）。
2. 服务端把 token 写到当前会话设备对应的 `devices.device_token`。
3. `oauth_signin` 把它传给 Huawei 的 `nonce`、Steam 的 `openid.assoc_handle`。
4. Steam 回调会带回同一个 `assoc_handle`，服务端据此找到账号并绑定。

也接受真正的游戏会话 token（32 位 hex）：服务端会校验它并签发一次性 `state` 票据。Huawei 网页绑定主要靠这条，或靠已经保存的 device_token；Steam 优先走官方的 `assoc_handle` 往返。

## Huawei

网页流程：

1. 客户端打开 `/account/auth/oauth_signin?type=Huawei&token=<device_token>`。
2. 服务端返回 302 到华为授权页，参数与 0.35.6 抓包一致：`client_id`、`redirect_uri`、`response_type=code`、`scope=openid profile`、`nonce`、`state=Huawei-<redirect_uri>`。
3. 授权完成回到 `/account/auth/oauth_redirect?code=...&state=...`。
4. 服务端用 code 换 token，优先取 id_token 的 `openid`（与 HMS 原生 `player_id` 对齐），缺失时请求 `userInfoUrl`，最后回落到 `sub`。
5. 有 state 票据或 device_token 时把华为身份绑定到对应账号；否则只按已有绑定做身份验证。

华为原生 HMS 直接走第 3 步，授权码来自 `AccountAuthManager`，服务端同样返回 `{ id, alias, token }`。

## Steam

Steam 使用 **OpenID 2.0**，不是 OAuth2：

1. `oauth_signin` 生成 `https://steamcommunity.com/openid/login` 的 `checkid_setup` 地址。
2. 回调带回 `openid.*` 参数；服务端向 Steam 发 `check_authentication` 校验签名。
3. `openid.claimed_id` 末尾的 SteamID64 就是原生 SDK 的 `player_id`。
4. 有 `openid.assoc_handle`（device_token）时绑定到 `devices.device_token` 对应的账号；否则按已有 Steam 绑定查找。
5. 响应同样返回 `{ id, alias, token }`，`token` 用 `openid.sig`。

## 配置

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

### Huawei

| 键 | 说明 |
| --- | --- |
| `enabled` | 关闭时 Huawei 的两个端点返回 503 |
| `clientId` | 默认 `105091411`，官方 0.35.6 抓包值 |
| `clientSecret` | 服务端密钥，抓包里没有；用自己的 AGC 客户端时从 AppGallery Connect 复制 |
| `scope` | 默认 `openid profile` |
| `authorizeUrl` / `tokenUrl` | 华为 OAuth 端点，通常不用改 |
| `userInfoUrl` | id_token 没有 `openid` 时用它补取 |
| `redirectUri` | 默认官方回调。要接收自己的回调时，和 `clientId` / `clientSecret` 一起换成自己 AGC 客户端的三项，并与华为后台登记一致 |
| `returnUrl` | 可选深链模板，支持 `{user_id}`、`{player_id}`、`{alias}`、`{session}` |
| `timeoutMs` | 换 token / 取 userinfo 的超时时间 |

> 默认的 `clientId` 和 `redirectUri` 属于同一个官方客户端，所以 `oauth_signin` 不会报 `redirect_uri not registered`。但官方回调落在官方服务器，私服收不到 code。只改 `redirectUri` 而不换 `clientId` 会报 1101 / 20023；要自己接收回调，三项必须一起换。

### Steam

| 键 | 说明 |
| --- | --- |
| `enabled` | 关闭时 Steam 端点返回 503 |
| `realm` | OpenID realm。留空时按请求 Host 推导为 `https://<host>/account/auth/` |
| `redirectUri` | OpenID return_to。留空时推导为 `https://<host>/account/auth/oauth_redirect`；协议固定为 https |
| `returnUrl` | 可选深链模板，支持 `{user_id}`、`{player_id}`、`{alias}`、`{session}` |
| `apiKey` | 可选 Steam Web API key，只用于取昵称（alias）；不配也能绑定 |
| `verifyUrl` / `profilesUrl` | Steam OpenID / 资料端点，通常不用改 |
| `timeoutMs` | `check_authentication` / 取资料的超时时间 |

`realm` 必须是 `redirectUri` 的前缀。公网域名和请求 Host 不一致时，两项一起显式填写。

`returnUrl` 里的 `{session}` 只有模板显式包含时才会创建会话并拼进去，默认不下发。

## 原生绑定

`link_external` / `link_info_external` / `unlink_external` 需要游戏会话，只接受 Steam / Huawei：

- 请求字段：`external_account_type / player_id / signature / alias / dt`，平台附加 `id2 / signature2`；link / unlink 直接写在 body 顶层，login / create 才嵌套在 `external_credentials` 里。
- 响应：`{ result, external_links: [{ type, player_id, alias }], access_token? }`。
- `result`：链接用 `ok / already / mismatch / rejected / expired / other`，解绑另加 `denied / last`；成功必须是 `"result": "ok"`。
- 外部账号已属于其他游戏账号时返回 `mismatch`。

绑定完成后，客户端常用 `type=Steam|Huawei + device_token`（没有 `external_credentials`）重试登录；服务端会按 `devices.device_token` 找回账号，并要求该账号确实有对应平台的绑定。

## 上线步骤

### Huawei

1. 在 AppGallery Connect 创建 OAuth 客户端，拿到 `clientId` / `clientSecret`。
2. 回调登记 `https://你的域名/account/auth/oauth_redirect`，和 `config/oauth.yml` 保持一致。
3. 同时替换 `clientId` / `clientSecret` / `redirectUri`，应用配置。
4. 授权完成后看日志，确认 `oauth_redirect` 走到了绑定查询。

### Steam

1. 把 `steam.enabled` 改成 `true`。
2. 默认 `realm` / `redirectUri` 留空即可按请求 Host 推导；公网域名和请求 Host 不一致时两项一起填写。
3. 应用配置后，从游戏账号面板点 Steam 绑定，或直接访问 `https://你的域名/account/auth/oauth_signin?type=Steam&token=`。
4. 看日志确认出现 `steam oauth_redirect bound account` 或 `resolved account`。

应用 `oauth.yml` 的改动时，可以重启服务，也可以通过插件[重载配置](../plugins/api/config.md#重新加载)。

## 排查

- **客户端报 `json error` 并登出**：`oauth_redirect` 返回了 HTML。默认必须是 JSON；调试页用 `?format=html`。
- **客户端收到 JSON 但仍登出**：`id` 或 `token` 为空，通常是外部账号未绑定，或 device_token 没写进 `devices`。
- **signin 返回 503**：`enabled` 没开，或者 Huawei 的 `clientId` 为空。
- **华为 1101 / 20023**：`clientId` 和 `redirectUri` 不属于同一个 AGC 客户端，或回调没有在华为后台登记、有细微差异（协议、端口、结尾斜杠）。
- **Steam 提示 realm / return_to 不匹配**：`realm` 和 `redirectUri` 不是同一套；`realm` 必须是 `redirectUri` 的前缀。
- **Steam 回调跳到了官方域名**：`steam.redirectUri` / `realm` 被显式写成了官方值；自建服改成自己的域名或留空推导。
- **Web 绑定后客户端还是原来的登录方式**：绑定不等于切换当前会话。客户端需要重新用 `type=Steam|Huawei` 登录；现在服务端支持用 `device_token` 找回账号。
- **登录一直返回 `not_found`**：外部账号还没绑定，先走一次原生 `link_external` 或 `/account/auth/create`。
