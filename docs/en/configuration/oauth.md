# oauth.yml

[Configuration](README.md) › oauth.yml

Huawei / Steam sign-in and linking settings live in `config/oauth.yml` and are read at startup and on [configuration reload](../plugins/api/config.md#reloading).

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

| Key | Description |
| --- | --- |
| `enabled` | When off, the Huawei endpoints return 503 |
| `clientId` | Defaults to `105091411`, the official 0.35.6 capture value, paired with the default callback |
| `clientSecret` | Server-side secret, not present in the capture; copy it from AppGallery Connect if you use your own client |
| `scope` | Defaults to `openid profile` |
| `authorizeUrl` / `tokenUrl` | Huawei OAuth endpoints; normally unchanged |
| `userInfoUrl` | Used when the id_token has no `openid` claim |
| `redirectUri` | Defaults to the official callback. To receive your own callback, replace it together with `clientId` / `clientSecret` from your AGC client and register it in the console |
| `returnUrl` | Optional deep link template; supports `{user_id}`, `{player_id}`, `{alias}`, `{session}` |
| `timeoutMs` | Timeout for the token exchange / userinfo request |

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

| Key | Description |
| --- | --- |
| `enabled` | When off, the Steam endpoints return 503 |
| `realm` | OpenID realm. Empty derives `https://<host>/account/auth/` from the request Host |
| `redirectUri` | OpenID return_to. Empty derives `https://<host>/account/auth/oauth_redirect`; the scheme is always https |
| `returnUrl` | Optional deep link template; supports `{user_id}`, `{player_id}`, `{alias}`, `{session}` |
| `apiKey` | Optional Steam Web API key, only used for the persona name (alias); linking works without it |
| `verifyUrl` / `profilesUrl` | Steam OpenID / profile endpoints; normally unchanged |
| `timeoutMs` | Timeout for `check_authentication` / profile lookups |

> Steam `realm` / `redirectUri` default to empty and are derived from the request Host. When the public domain differs from the request Host, set both explicitly; `realm` must be a prefix of `redirectUri`.

Endpoints, web/native flows, device_token, and troubleshooting are in [OAuth sign-in](../oauth/README.md).
