# OAuth sign-in

[Docs](../../README.md) › OAuth sign-in

XYSky supports Huawei and Steam account sign-in and linking. Settings live in `config/oauth.yml`, separate from the other game settings.

## Three paths

1. **Native linking (preferred)**: the client calls `/account/link_external`, `/account/link_info_external`, and `/account/unlink_external` with a game session. One request, no WebView.
2. **Native HMS**: the Huawei client obtains an authorization code from the HMS SDK and requests `/account/auth/oauth_redirect?code=...&state=Huawei~hms://redirect_uri` directly.
3. **Web OAuth**: the WebView opens `/account/auth/oauth_signin?type=Huawei|Steam&token=<device_token>`, then returns to `/account/auth/oauth_redirect`.

All three paths write the same `users_binds` table. Login and account creation still go through `/account/auth/login` and `/account/auth/create`.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/account/auth/oauth_signin?type=Huawei\|Steam&token=<device_token>` | Carries the device token (or mints a state ticket) and returns a 302 to the Huawei or Steam authorize page |
| GET | `/account/auth/oauth_redirect` | Huawei `code` / Steam `openid.*` callback, returns JSON |
| POST | `/account/set_device_token` | Session-authenticated; stores the FCM `device_token` from the account panel |
| POST | `/account/link_external` | Session-authenticated; native Steam / Huawei linking |
| POST | `/account/link_info_external` | Session-authenticated; reads the current external links |
| POST | `/account/unlink_external` | Session-authenticated; unlinks Steam / Huawei |

`oauth_signin` returns **HTTP 302** by default so the WebView follows a native redirect. Add `?format=html` (or `?html=1`) to get the old HTML jump page for debugging.

### oauth_redirect returns JSON

Default response:

```json
{ "id": "...", "alias": "...", "token": "..." }
```

The Android client (`com.tgc.sky.accounts.OAuth` / `Huawei`) intercepts this URL in `WebViewClient.shouldOverrideUrlLoading`, fetches it with `HttpURLConnection`, and parses the body as JSON:

- `id`: SteamID64 for Steam, openid for Huawei (legacy rows may use the id_token `sub`)
- `alias`: external account name
- `token`: Huawei `access_token`, Steam `openid.sig`

`id` and `token` must be non-empty or the client treats the sign-in as failed. On failure the server returns empty `id` / `token` plus an `error` for logs.

> **Do not return HTML here.** The client's `new JSONObject(body)` fails with `json error` and signs out. Use `?format=html` when you want a human-readable page.

## device_token

The `token` on `oauth_signin` is normally the client's FCM `device_token`, not a session:

1. When the account panel opens, the client calls `POST /account/set_device_token` (body: `app_id / device_token / production`).
2. The server writes the token to `devices.device_token` for the session's device.
3. `oauth_signin` forwards it as Huawei's `nonce` and Steam's `openid.assoc_handle`.
4. Steam returns the same `assoc_handle`, and the server resolves the account from it.

A real game session token (32 hex chars) is also accepted: the server verifies it and mints a one-time `state` ticket. Huawei web linking mainly relies on this or on an already stored device token; Steam prefers the official `assoc_handle` round trip.

## Huawei

Web flow:

1. The client opens `/account/auth/oauth_signin?type=Huawei&token=<device_token>`.
2. The server returns a 302 to the Huawei authorize page with the same parameters as the 0.35.6 capture: `client_id`, `redirect_uri`, `response_type=code`, `scope=openid profile`, `nonce`, `state=Huawei-<redirect_uri>`.
3. Authorization returns to `/account/auth/oauth_redirect?code=...&state=...`.
4. The server exchanges the code, prefers the id_token `openid` (matching native HMS `player_id`), falls back to `userInfoUrl`, then to `sub`.
5. With a state ticket or device token it binds the Huawei identity to that account; otherwise it only verifies an existing binding.

Native HMS goes straight to step 3 using the code from `AccountAuthManager`; the server still returns `{ id, alias, token }`.

## Steam

Steam uses **OpenID 2.0**, not OAuth2:

1. `oauth_signin` builds a `checkid_setup` URL for `https://steamcommunity.com/openid/login`.
2. The callback carries `openid.*` parameters; the server verifies the signature with a server-to-server `check_authentication`.
3. The SteamID64 at the end of `openid.claimed_id` is the native SDK's `player_id`.
4. With `openid.assoc_handle` (device_token) it binds to the account owning that device token; otherwise it looks up an existing Steam binding.
5. It returns the same `{ id, alias, token }`, with `openid.sig` as `token`.

## Configuration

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

| Key | Description |
| --- | --- |
| `enabled` | When off, the Huawei endpoints return 503 |
| `clientId` | Defaults to `105091411`, the official 0.35.6 capture value |
| `clientSecret` | Server-side secret, not in the capture; copy it from AppGallery Connect when using your own AGC client |
| `scope` | Defaults to `openid profile` |
| `authorizeUrl` / `tokenUrl` | Huawei OAuth endpoints; normally unchanged |
| `userInfoUrl` | Used when the id_token has no `openid` claim |
| `redirectUri` | Defaults to the official callback. To receive your own callback, replace it together with `clientId` / `clientSecret` from your AGC client and register it in the console |
| `returnUrl` | Optional deep link template; supports `{user_id}`, `{player_id}`, `{alias}`, `{session}` |
| `timeoutMs` | Timeout for the token exchange / userinfo request |

> The default `clientId` and `redirectUri` belong to the same official client, so `oauth_signin` does not fail with `redirect_uri not registered`. The official callback lands on the official server, so a private server never receives the code. Changing only `redirectUri` still fails with 1101 / 20023; replace all three together to receive the callback yourself.

### Steam

| Key | Description |
| --- | --- |
| `enabled` | When off, the Steam endpoints return 503 |
| `realm` | OpenID realm. Empty derives `https://<host>/account/auth/` from the request Host |
| `redirectUri` | OpenID return_to. Empty derives `https://<host>/account/auth/oauth_redirect`; the scheme is always https |
| `returnUrl` | Optional deep link template; supports `{user_id}`, `{player_id}`, `{alias}`, `{session}` |
| `apiKey` | Optional Steam Web API key, only used for the persona name (alias); linking works without it |
| `verifyUrl` / `profilesUrl` | Steam OpenID / profile endpoints; normally unchanged |
| `timeoutMs` | Timeout for `check_authentication` / profile lookups |

`realm` must be a prefix of `redirectUri`. When the public domain differs from the request Host, set both explicitly.

`{session}` in `returnUrl` is only issued when the template explicitly contains it; it is not included by default.

## Native linking

`link_external` / `link_info_external` / `unlink_external` require a game session and only accept Steam / Huawei:

- Request fields: `external_account_type / player_id / signature / alias / dt`, plus the platform `id2 / signature2`. Link / unlink put them at the top level; login / create nest them under `external_credentials`.
- Response: `{ result, external_links: [{ type, player_id, alias }], access_token? }`.
- `result`: linking uses `ok / already / mismatch / rejected / expired / other`; unlinking adds `denied / last`. Success must be `"result": "ok"`.
- When the external account already belongs to another game account, the response is `mismatch`.

After linking, the client often retries login with `type=Steam|Huawei + device_token` (no `external_credentials`). The server resolves the account from `devices.device_token` and requires that the account actually has the matching platform binding.

## Setup

### Huawei

1. Create an OAuth client in AppGallery Connect and get its `clientId` / `clientSecret`.
2. Register `https://your-domain/account/auth/oauth_redirect` as the callback, matching `config/oauth.yml`.
3. Replace all three of `clientId` / `clientSecret` / `redirectUri` and apply the configuration.
4. After authorizing, check the log to confirm `oauth_redirect` reached the binding lookup.

### Steam

1. Set `steam.enabled` to `true`.
2. Leave `realm` / `redirectUri` empty to derive them from the request Host. Set both explicitly when the public domain differs from the request Host.
3. Apply the configuration, then use Steam linking from the in-game account panel, or open `https://your-domain/account/auth/oauth_signin?type=Steam&token=`.
4. Check the log for `steam oauth_redirect bound account` or `resolved account`.

Apply `oauth.yml` changes by restarting the server or [reloading configuration](../plugins/api/config.md#reloading) from a plugin.

## Troubleshooting

- **The client reports `json error` and signs out**: `oauth_redirect` returned HTML. It must return JSON by default; use `?format=html` only for debugging.
- **The client gets JSON but still signs out**: `id` or `token` is empty, usually because the external account is not bound or the device_token was never stored.
- **signin returns 503**: `enabled` is off, or Huawei `clientId` is empty.
- **Huawei 1101 / 20023**: `clientId` and `redirectUri` belong to different AGC clients, or the callback was not registered / differs slightly (scheme, port, trailing slash).
- **Steam reports a realm / return_to mismatch**: `realm` and `redirectUri` are not the same set; `realm` must be a prefix of `redirectUri`.
- **Steam redirects to the official domain**: `steam.redirectUri` / `realm` were explicitly set to the official values. Use your own domain or leave them empty.
- **The client keeps the old login method after linking**: linking does not switch the current session. The client must log in again with `type=Steam|Huawei`; the server now supports resolving the account from `device_token`.
- **Login keeps returning `not_found`**: the external account has not been linked yet. Run native `link_external` or `/account/auth/create` first.
