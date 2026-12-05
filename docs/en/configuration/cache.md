# cache.yml

[Configuration](README.md) › cache.yml

Cache settings live in `config/cache.yml`.

```yaml
cache:
  type: "memory"             # memory or redis
  namespace: "xysky"
  defaultTTL: 0
```

`defaultTTL` is in seconds. `0` means entries do not expire unless their group sets a TTL.

## Namespaces and TTLs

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

## Memory cache

```yaml
cache:
  memory:
    maxEntries: 30000
    sweepIntervalMs: 30000
```

`maxEntries` is the entry cap, `sweepIntervalMs` is how often expired entries are cleaned up.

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

Use Redis for multi-instance deployments. Instances share the cache and the message bus through it.
