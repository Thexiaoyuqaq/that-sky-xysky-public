# translationCacheRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

翻译缓存。通过 `api.db.translationCacheRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getTranslationCache` | `source, sourceId, sourceTextHash, targetLang` | 行或 `null` | 查询翻译缓存 |
| `incrementTranslationCacheHit` | `id` | 无 | 命中次数加 1 |
| `insertTranslationCache` | `entry` | 无 | 写入缓存 |
