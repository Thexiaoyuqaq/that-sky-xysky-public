# oauth.yml

[Configuration](README.md) › oauth.yml

Huawei OAuth settings live in `config/oauth.yml` and are read at startup and on [configuration reload](../plugins/api/config.md#reloading).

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

| Key | Description |
| --- | --- |
| `enabled` | When off, both OAuth endpoints return a 503 page |
| `clientId` | Defaults to `105091411`, the official capture value, paired with the default callback |
| `clientSecret` | Server-side secret, not present in the capture; copy it from AppGallery Connect if you use your own client |
| `scope` | Defaults to `openid profile` |
| `redirectUri` | Defaults to the official callback. To receive your own callback, replace it together with `clientId` / `clientSecret` from your AGC client and register it in the console |
| `returnUrl` | Optional deep link template; the result page supports `{user_id}`, `{player_id}`, `{alias}` |
| `timeoutMs` | Timeout for the token exchange |

Endpoints, the login flow, account creation and troubleshooting are in [OAuth sign-in](../oauth/README.md).
