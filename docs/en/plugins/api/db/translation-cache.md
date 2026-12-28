# translationCacheRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Translation cache. Access with `api.db.translationCacheRepository`. Data in `translation_cache`, unique by `(source, source_id, source_text_hash, target_lang)`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getTranslationCache` | `source, sourceId, sourceTextHash, targetLang` | Row or `null` | Full cache row |
| `incrementTranslationCacheHit` | `id` | Nothing | `cache_hit_count` + 1 and refresh `last_hit_at` / `updated_at` (milliseconds) |
| `insertTranslationCache` | `entry` | Row or `null` | Upsert the translation by the unique key; returns the latest row |

## `entry` fields

| Field | Column | Default |
| --- | --- | --- |
| `source` | `source` | required |
| `sourceId` | `source_id` | required |
| `sourceTextHash` | `source_text_hash` | required |
| `targetLang` | `target_lang` | required |
| `sourceText` | `source_text` | written on insert only |
| `translatedText` | `translated_text` | required |
| `clientMessageId` / `userId` / `poolType` / `poolName` | same-named columns | `null` |
| `sourceLang` | `source_lang` | `'auto'` |
| `provider` | `provider` | `'uapis'` |

## Fields

Full `translation_cache` columns: `id, source, source_id, client_message_id, user_id, pool_type, pool_name, source_text, source_text_hash, source_lang, target_lang, translated_text, provider, cache_hit_count, created_at, updated_at, last_hit_at`. Time columns are **millisecond** timestamps.
