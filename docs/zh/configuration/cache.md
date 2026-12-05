# cache.yml

[配置](README.md) › cache.yml

缓存配置在 `config/cache.yml`。

```yaml
cache:
  type: "memory"             # memory 或 redis
  namespace: "xysky"
  defaultTTL: 0
```

`defaultTTL` 是默认过期秒数，`0` 表示不过期，具体条目可以在下面单独设。

## 命名空间和 TTL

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

## 内存缓存

```yaml
cache:
  memory:
    maxEntries: 30000
    sweepIntervalMs: 30000
```

`maxEntries` 是条目上限，`sweepIntervalMs` 是清理过期条目的间隔。

## Redis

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
