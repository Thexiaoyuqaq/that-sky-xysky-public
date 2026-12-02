# Configuration

[Docs](../README.md) › Configuration

The server merges `config/config.yml` and `config/cache.yml` at startup. Restart after changing either file.

This page covers the keys the server actually uses. Leave anything else at its default.

## Logging

```yaml
logger:
  api_register: false        # Log every registered endpoint at startup
  request_stack_error: true  # Print a stack trace when a request fails

  request:
    enabled: true
    type: blacklist          # blacklist or whitelist
    blacklist:
      - "/account/find_previous_or_empty"
    whitelist:
      - ""
    log_non_ok: false        # Also log non-2xx responses
```

With `type: blacklist`, paths in `blacklist` are not logged. With `whitelist`, only paths in `whitelist` are logged. `log_non_ok` controls whether failed requests show up.

## Server

```yaml
server:
  host: "0.0.0.0"
  type: "http"               # http / https / "http,https"
  http:
    port: 25565
  https:
    port: 25566
    cert: "./data/ssl/fullchain.pem"
    key: "./data/ssl/privkey.key"
```

`0.0.0.0` listens on all interfaces. Use `127.0.0.1` if the server is only for local use.

## Database

`database.type` picks the backend. The other blocks can stay in the file; they are ignored.

### SQLite

```yaml
database:
  type: "sqlite"
  sqlite:
    path: "./data/db/sky.db"
  migrations:
    runOnStartup: true
```

The simplest option for a single machine. The whole database is one file, so backup is just copying `sky.db`.

### MySQL

```yaml
database:
  type: "mysql"
  mysql:
    host: "127.0.0.1"
    port: 3306
    user: "xysky"
    password: "use-a-strong-password"
    name: "xysky"
    connectionLimit: 10
    queueLimit: 0
    idleTimeout: 60000
    maxIdle: 5
    connectTimeout: 10000
    ssl: false
  migrations:
    runOnStartup: true
```

### PostgreSQL

```yaml
database:
  type: "postgres"
  postgres:
    host: "127.0.0.1"
    port: 5432
    user: "xysky"
    password: "use-a-strong-password"
    name: "xysky"
    max: 10
    idleTimeout: 30000
    connectTimeout: 10000
    ssl: false
  migrations:
    runOnStartup: true
```

With `migrations.runOnStartup` enabled, schema migrations run at startup. Back up before upgrading.

## JWT

```yaml
jwt:
  secret: "a-random-string-of-at-least-32-characters"
  expiresIn: "7d"
```

Replace `secret`. The value in the repo is public. Changing it invalidates every existing token, so players have to log in again.

## Game settings

```yaml
game:
  initialCurrency:
    candles: 5
    hearts: 5
    season_candle: 5
    prestige: 5

  dailyResetTimeZone: "Asia/Shanghai"

  support:
    url: "https://qm.qq.com/cgi-bin/qm/qr?k=273576833"
    channel: "Beta"
    defaultLanguage: "zh"
```

- `initialCurrency`: starting currency for new accounts.
- `dailyResetTimeZone`: the time zone used for daily quest and completion resets. The live game resets at midnight Pacific time; this default is `Asia/Shanghai`.
- `support`: the URL returned when a player opens the support entry in game. `url` may contain `{user_id}` and `{language}`. If empty, the official `https://sky.support.thatgame.co/<language>/player_insights/<user_id>` form is used.

### Social feed

```yaml
game:
  socialFeed:
    socialFeedExpireDays: 30
    uri: "serveruri.cn"
    curatedFeeds:
      defaultFillPriority: [ "friends", "followed", "public", "local" ]
      friendsQueryLimit: 2000
      followedQueryLimit: 2000
      publicQueryLimit: 4000
      localQueryLimit: 4000
      maxBucketCount: 200
      allowCrossRingFill: true
      allowCrossBucketFill: true
      defaultInnerRadius: 16
      defaultOuterRadius: 0
      defaultVerticalRadius: 24
      scoreAlgoVersion: "v1a32"
      totalAvailableResultsMode: "filtered_unique"
      liteFields:
        - "social_feed_id"
        - "user_id"
        - "author_id"
        - "pool_type"
        - "pool_name"
        - "level_id"
        - "create_at"
        - "expire_at"
        - "message"
        - "content_type"
        - "content"
        - "resource_id"
        - "recording_id"
        - "tags"
        - "reactions"
        - "state"
        - "comments_enabled"
        - "location"
        - "local_creation"
        - "followed"
        - "friend"
```

`defaultFillPriority` is the order pools are used to fill the feed: friends, followed, public, local. The `*QueryLimit` values cap how many entries are read from each pool. `maxBucketCount` limits bucketing. The radius and scoring values rarely need changing. `liteFields` is what the lightweight response returns; check the client before adding or removing fields.

`uri` is shown to players in share links, so point it at your own domain.

## UDP

```yaml
udp:
  uri: "100.64.15.8:19132"
  fallback: "127.0.0.1:201"
```

`uri` can be a fixed UDP address or a QWD `/allocate` URL. `fallback` is the address given to the client when no room can be allocated; do not leave it at `127.0.0.1`. See [UDP servers](udp.md) for the deployment side.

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

## Cache

Cache settings live in `config/cache.yml`.

```yaml
cache:
  type: "memory"             # memory or redis
  namespace: "xysky"
  defaultTTL: 0
```

`defaultTTL` is in seconds. `0` means entries do not expire unless their group sets a TTL.

### Namespaces and TTLs

```yaml
cache:
  namespaces:
    session: "session"
    users: "users"
    currency: "currency"
    forgeRates: "forge-rates"
    contentModeration: "content-moderation"
    translation: "translation-cache"
    room: "room"

  list:
    session:
      ttl: 24000
      max_entries: 30000
    contentModeration:
      ttl: 300
    translation:
      ttl: 86400
    user:
      ttl: 30
    currency:
      ttl: 2
    forgeRates:
      minTTL: 60
      resetGraceTTL: 300
    room:
      refreshMs: 1000
      batchSize: 500
      ttl: 30
```

A few that are easy to misread:

- `session.ttl` is 24000 seconds, the login session cache lifetime.
- `currency.ttl` is only 2 seconds, so currency changes show up quickly.
- `room` is the membership index used to scope chat to one room. `refreshMs` is how often room membership is re-read from the allocator (1 second by default); `batchSize` is how many players are looked up per request (the allocator caps it at 1000); `ttl` only bounds how long an entry survives a restart, not how fresh it is.

### Memory cache

```yaml
cache:
  memory:
    maxEntries: 30000
    sweepIntervalMs: 30000
```

`maxEntries` is the entry cap, `sweepIntervalMs` is how often expired entries are cleaned up.

### Redis

```yaml
cache:
  type: "redis"
  redis:
    mode: "standalone"
    host: "127.0.0.1"
    port: 6379
    db: 0
    username: ""
    password: ""
    lazyConnect: true
    enableOfflineQueue: true
    enableAutoPipelining: true
    maxRetriesPerRequest: 1
    connectTimeout: 5000
    keepAlive: 30000
```

Use Redis for multi-instance deployments. Instances share the cache and the message bus through it.

## Before going public

- Replace `jwt.secret`.
- Enable HTTPS, or put the server behind a trusted reverse proxy.
- Do not expose MySQL, PostgreSQL or Redis to the internet.
- Use a dedicated database account with a strong password.
- Enable content moderation if you need it, and deploy the moderation service.
- Do not leave `udp.fallback` at `127.0.0.1`.
