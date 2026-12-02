# translationCacheRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Translation cache. Access with `api.db.translationCacheRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getTranslationCache` | `source, sourceId, sourceTextHash, targetLang` | Row or `null` | Look up a cached translation |
| `incrementTranslationCacheHit` | `id` | Nothing | Add 1 to the hit count |
| `insertTranslationCache` | `entry` | Nothing | Insert a cache entry |
