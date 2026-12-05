# module.yml

[Configuration](README.md) › module.yml

`udp`, `cdn`, `mqtt` and `contentModeration` live in `config/module.yml`. These sections used to be in `config.yml`; they are migrated automatically at startup and removed from `config.yml`.

## UDP

```yaml
udp:
  uri: "100.64.15.8:19132"
  fallback: "127.0.0.1:201"
```

`uri` can be a fixed UDP address or a QWD `/allocate` URL. `fallback` is the address given to the client when no room can be allocated; do not leave it at `127.0.0.1`. See [UDP servers](../udp.md) for the deployment side.

## CDN

```yaml
cdn:
  request_token: false
  host: "127.0.0.1:1234"
  prefix: ""
  apiKey: ""
  timeoutMs: 3000
```

With `request_token` enabled, login asks `host` for a per-player token at `/service/auth/api/v1/token`, then gives the client the host, prefix and token. If the flag is off, or the request fails, the client makes no CDN requests and login still works.

`prefix` is sent to the client as `X-CDN-Prefix` and is usually empty.

## MQTT

```yaml
mqtt:
  brokerUrl: ""
  username: ""
  password: ""
```

Leave empty to disable.

## Content moderation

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

Moderation is handled by a separate HTTP service that is not part of this repo. Point `apiUrl` at it. `apiToken` has to match the service's token.

- `onError`: what to do if the service is down. `allow` lets chat through; `block` rejects it.
- `cacheTtlSeconds`: how long a moderation result is cached.
- `logViolations`: log messages that were flagged.

Set `enabled: false` to turn it off.
