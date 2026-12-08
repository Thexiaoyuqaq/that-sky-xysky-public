# config.yml

[Configuration](README.md) › config.yml

Server, database, JWT and game settings live in `config/config.yml`. Leave anything not listed here at its default.

## Logging

```yaml
logger:
  api_register: false        # Log every registered endpoint at startup
  request_stack_error: true  # Print a stack trace when a request fails

  request:
    enabled: true
    include: []              # Empty = all paths
    exclude:
      - "/account/find_previous_or_empty"
    log_errors: false        # Also log non-200/201 responses separately
```

- An empty `include` means no path restriction; otherwise only matching paths are logged.
- `exclude` always wins over `include`.
- Entries match exactly, or a trailing `*` matches a path prefix such as `/account/*`.
- `log_errors` is independent of `enabled`: non-200/201 responses get their own error log.
- The legacy `type` / `blacklist` / `whitelist` / `log_non_ok` keys are still accepted and normalized to `include` / `exclude` / `log_errors`.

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
- `dailyResetTimeZone`: the IANA time zone for server day boundaries. The default is `Asia/Shanghai` (midnight Beijing time). Daily quests, daily pickups, daily vote limits, forge rate resets and [heart-gift abilities](../content.md#trust-and-relationships) share this boundary. Generic shops use the same zone for daily, weekly, monthly and yearly resets. Event schedules use it only if `timezone` is omitted. Restart after changing it so scheduled tasks use the new boundary.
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
