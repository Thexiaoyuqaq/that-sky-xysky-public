# OAuth sign-in

[Docs](../../README.md) › OAuth sign-in

XYSky supports Huawei OAuth sign-in. Its settings live in `config/oauth.yml`, separate from the other game settings.

## Two Huawei flows

1. Native HMS sign-in: the client sends `external_credentials` directly to `/account/auth/login` or `/account/auth/create`.
2. Web OAuth: the client opens `/account/auth/oauth_signin?type=Huawei` in a WebView, completes the Huawei page, and returns to `/account/auth/oauth_redirect`.

This page covers the second flow. Both end up in the same account endpoints and the same `users_binds` table.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/account/auth/oauth_signin?type=Huawei&token=` | Returns a meta refresh page that redirects to the Huawei authorize page |
| GET | `/account/auth/oauth_redirect?code=...&state=Huawei-...` | Exchanges the code for an id_token and reads `sub` / `nickname` |

The `oauth_signin` redirect matches the 0.35.6 capture: `client_id`, `redirect_uri`, `response_type=code`, `scope`, `nonce`, and `state=Huawei-<redirect_uri>`.

`oauth_redirect` only verifies the identity. If `users_binds` has a Huawei binding it shows a success page; otherwise it tells the user to create an account in-game. It never creates an account or issues a session.

## Configuration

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
| `enabled` | When off, both endpoints return a 503 page |
| `clientId` | Defaults to `105091411`, the client ID seen in the official 0.35.6 capture |
| `clientSecret` | Server-side secret, not in the capture; copy it from AppGallery Connect when using your own AGC client |
| `scope` | Defaults to `openid profile` |
| `redirectUri` | Defaults to the official callback. To receive your own callback, replace it together with `clientId` / `clientSecret` from your own AGC client and register it in the console |
| `returnUrl` | Optional deep link template; the result page supports `{user_id}`, `{player_id}`, `{alias}` |
| `timeoutMs` | Timeout for the token exchange |

> The default `clientId` and `redirectUri` belong to the same official client, so `oauth_signin` does not fail with `redirect_uri not registered`. The official callback lands on the official server, so a private server never receives the code. Changing only `redirectUri` still fails with 1101 / 20023; replace all three together to receive the callback yourself.

## Login and account creation

- `type: Local` login creates the account directly through `/login` when it does not exist (for local clients that never call create).
- Other types (including Huawei) return `{ "result": "not_found" }` when no account is found and must use `/account/auth/create`.
- New accounts created through `/account/auth/create` with Huawei credentials get their binding written to `users_binds`.
- Later logins with the same Huawei `player_id` resolve back to the same account through the binding.

The client normally calls login first, gets `not_found`, then calls create. That is expected.

## Setup

Apply changes to `oauth.yml` by restarting the server or [reloading configuration](../plugins/api/config.md#reloading) from a plugin.

With the official defaults, only make signin work:

1. Set `enabled` to `true` and apply the configuration.
2. Open `https://your-domain/account/auth/oauth_signin?type=Huawei` in a browser; it should redirect to the Huawei login page without error 1101.
3. After authorizing, the browser returns to the official server; your server never receives the callback. The actual login still goes through the client's `external_credentials` to login/create.

To receive the callback on your own server:

1. Create an OAuth client in AppGallery Connect and get its `clientId` / `clientSecret`.
2. Register `https://your-domain/account/auth/oauth_redirect` as the callback, matching `config/oauth.yml`.
3. Replace all three of `clientId` / `clientSecret` / `redirectUri` and apply the configuration.
4. After authorizing, check the server log to confirm `oauth_redirect` reached the binding lookup.

## Troubleshooting

- **signin returns 503**: `enabled` is off or `clientId` is empty.
- **`redirect_uri not registered` (1101 / 20023)**: `clientId` and `redirectUri` belong to different AGC clients, or the callback was not registered / differs slightly (scheme, port, trailing slash).
- **Huawei reports a redirect_uri mismatch**: `redirectUri` differs from the console value. Check scheme, port, and trailing slash.
- **redirect shows "Huawei account verification failed"**: wrong `clientSecret`, or the `redirect_uri` used for the token exchange differs from the authorize request.
- **login keeps returning not_found**: the Huawei account has never been bound; run create once.
