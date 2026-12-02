# 配置

[文档](../README.md) › 配置

服务启动时会合并读取 `config/config.yml` 和 `config/cache.yml`。改完重启生效。

下面列的是配置文件和实际行为里用到的项。没写的键一般保持默认就行。

## 日志

```yaml
logger:
  api_register: false        # 启动时是否打印每个注册的接口
  request_stack_error: true  # 请求出错时是否打印堆栈

  request:
    enabled: true
    type: blacklist          # blacklist 或 whitelist
    blacklist:
      - "/account/find_previous_or_empty"
    whitelist:
      - ""
    log_non_ok: false        # 是否记录非 2xx 响应
```

`type: blacklist` 时不记录黑名单里的路径，`whitelist` 时只记录白名单里的路径。`log_non_ok` 打开后失败请求也会进日志。

## 服务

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

`host` 写 `0.0.0.0` 会监听所有网卡，只给本机用可以写 `127.0.0.1`。

## 数据库

`database.type` 决定用哪个后端，其他两个的配置留着不影响。

### SQLite

```yaml
database:
  type: "sqlite"
  sqlite:
    path: "./data/db/sky.db"
  migrations:
    runOnStartup: true
```

单机最省事。数据库就是一个文件，备份直接拷 `sky.db`。

### MySQL

```yaml
database:
  type: "mysql"
  mysql:
    host: "127.0.0.1"
    port: 3306
    user: "xysky"
    password: "改成强密码"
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
    password: "改成强密码"
    name: "xysky"
    max: 10
    idleTimeout: 30000
    connectTimeout: 10000
    ssl: false
  migrations:
    runOnStartup: true
```

`migrations.runOnStartup` 打开后，启动时自动执行数据库迁移。升级版本前建议先备份。

## JWT

```yaml
jwt:
  secret: "至少 32 位的随机串"
  expiresIn: "7d"
```

`secret` 一定要换，仓库里的值是公开的。换掉之后旧令牌会全部失效，玩家需要重新登录。

## 游戏参数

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

- `initialCurrency`：新账号的初始货币。
- `dailyResetTimeZone`：每日任务、完成状态的刷新时区。官方按太平洋时间 0 点刷新，这里默认写的是 `Asia/Shanghai`，按自己需要改。
- `support`：游戏里点客服入口时返回的地址。`url` 里可以用 `{user_id}` 和 `{language}` 占位。留空就用官方的 `https://sky.support.thatgame.co/<language>/player_insights/<user_id>`。

### Social Feed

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

`defaultFillPriority` 是推荐流里各来源的填充顺序：好友、关注、公开、本地。`*QueryLimit` 限制每类最多取多少条，`maxBucketCount` 限制分桶数量。半径和评分算法一般不用动。`liteFields` 是轻量接口返回的字段，加字段要注意客户端认不认。

`uri` 会出现在客户端展示的分享/跳转地址里，按自己的域名改。

## UDP

```yaml
udp:
  uri: "100.64.15.8:19132"
  fallback: "127.0.0.1:201"
```

`uri` 可以填固定的 UDP 地址，也可以填 QWD 的 `/allocate` 地址。`fallback` 是分配不到房间时给客户端的地址，别填 `127.0.0.1`。部署方式见 [UDP 服务器](udp.md)。

## CDN

```yaml
cdn:
  request_token: false
  host: "127.0.0.1:1234"
  prefix: ""
  apiKey: ""
  timeoutMs: 3000
```

`request_token` 打开后，登录时会向 `host` 的 `/service/auth/api/v1/token` 要一个玩家级 token，然后把 host、prefix、token 一起给客户端。`request_token` 关闭，或者请求失败时，客户端不会去请求 CDN 资源，但登录不受影响。

`prefix` 会作为 `X-CDN-Prefix` 发给客户端，通常留空。

## MQTT

```yaml
mqtt:
  brokerUrl: ""
  username: ""
  password: ""
```

需要接 MQTT 时再填。留空就是不启用。

## 内容审核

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

审核走一个独立的 HTTP 服务，不在本仓库里。`apiUrl` 指向那个服务，`apiToken` 要和对方的 token 配置一致。

- `onError`：审核服务挂了怎么办。`allow` 是放行，聊天照常；`block` 是失败即拦截。
- `cacheTtlSeconds`：同一段文本的审核结果缓存多久。
- `logViolations`：是否记录命中违规的内容。

不想用审核就把 `enabled` 设成 `false`。

## 缓存

缓存配置在 `config/cache.yml`。

```yaml
cache:
  type: "memory"             # memory 或 redis
  namespace: "xysky"
  defaultTTL: 0
```

`defaultTTL` 是默认过期秒数，`0` 表示不过期，具体条目可以在下面单独设。

### 命名空间和 TTL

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

几个容易误解的：

- `session.ttl` 是 24000 秒，登录会话的缓存时间。
- `currency.ttl` 只有 2 秒，货币变动后很快失效，避免读到旧值。
- `room` 是聊天分频用的房间成员索引。`refreshMs` 是重新从分配器读取房间的频率，默认 1 秒；`batchSize` 是一次批量查询多少人，分配器上限 1000；`ttl` 只是重启后能撑多久，不是新鲜度窗口。

### 内存缓存

```yaml
cache:
  memory:
    maxEntries: 30000
    sweepIntervalMs: 30000
```

`maxEntries` 是条目上限，`sweepIntervalMs` 是清理过期条目的间隔。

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

多实例部署时用 Redis，各实例共享同一份缓存和消息总线。

## 上线前检查

- 换掉 `jwt.secret`。
- 公网部署开 HTTPS，或者放在可信反向代理后面。
- MySQL、PostgreSQL、Redis 不要直接暴露到公网。
- 数据库用单独的账号，密码别用默认的。
- 按需打开内容审核，并部署对应的审核服务。
- `udp.fallback` 别留 `127.0.0.1`。
