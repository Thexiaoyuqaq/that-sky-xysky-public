# config.yml

[配置](README.md) › config.yml

服务、数据库、JWT 和游戏参数都在 `config/config.yml`。没写的键一般保持默认就行。

## 日志

```yaml
logger:
  api_register: false        # 启动时是否打印每个注册的接口
  request_stack_error: true  # 请求出错时是否打印堆栈

  request:
    enabled: true
    include: []              # 为空表示记录全部路径
    exclude:
      - "/account/find_previous_or_empty"
    log_errors: false        # 是否单独记录非 200/201 响应
```

- `include` 为空表示不限路径；不为空时只记录命中的路径。
- `exclude` 里的路径永远不记录，优先级高于 `include`。
- 条目是精确匹配，结尾写 `*` 表示前缀匹配，例如 `/account/*`。
- `log_errors` 不受 `enabled` 影响：打开后非 200/201 的响应会单独写 error 日志。
- 旧的 `type` / `blacklist` / `whitelist` / `log_non_ok` 仍然能读，会按等价规则归一化成 `include` / `exclude` / `log_errors`。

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
