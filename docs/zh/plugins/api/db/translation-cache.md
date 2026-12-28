# translationCacheRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

翻译缓存。通过 `api.db.translationCacheRepository` 访问。数据在 `translation_cache` 表，按 `(source, source_id, source_text_hash, target_lang)` 唯一。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getTranslationCache` | `source, sourceId, sourceTextHash, targetLang` | 行或 `null` | 查询翻译缓存整行 |
| `incrementTranslationCacheHit` | `id` | 无 | `cache_hit_count` 加 1，并更新 `last_hit_at` / `updated_at`（毫秒时间戳） |
| `insertTranslationCache` | `entry` | 行或 `null` | 按唯一键插入或更新译文，返回最新整行 |

## entry 字段

| 字段 | 存储列 | 缺省 |
| --- | --- | --- |
| `source` | `source` | 必填 |
| `sourceId` | `source_id` | 必填 |
| `sourceTextHash` | `source_text_hash` | 必填 |
| `targetLang` | `target_lang` | 必填 |
| `sourceText` | `source_text` | 仅插入时写入 |
| `translatedText` | `translated_text` | 必填 |
| `clientMessageId` / `userId` / `poolType` / `poolName` | 同名列 | `null` |
| `sourceLang` | `source_lang` | `'auto'` |
| `provider` | `provider` | `'uapis'` |

## 字段说明

`translation_cache` 整行列：`id, source, source_id, client_message_id, user_id, pool_type, pool_name, source_text, source_text_hash, source_lang, target_lang, translated_text, provider, cache_hit_count, created_at, updated_at, last_hit_at`。时间列是**毫秒**时间戳。
