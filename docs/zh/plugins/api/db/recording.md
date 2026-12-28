# recordingRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

录制记录。通过 `api.db.recordingRepository` 访问。数据在 `recordings` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getRecording` | `recordingId` | 行或 `null` | 返回录制整行 |
| `getRecordingWithDetails` | `recordingId` | 行或 `null` | 只返回展示用字段：`recording_id, user_id, level_id, pool_type, seek_table, link, started_at_ms, last_chet, chat_signatures` |
| `createRecordingFull` | `recordingId, userId, levelId, poolType, link, seekTable, startedAtMs = Date.now()` | 无 | 创建录制：`recording_data = null`、`last_chet = 0`、`chat_signatures = '[]'` |
| `updateRecordingSeekTable` | `recordingId, seekTable` | 无 | 更新跳转表 `seek_table` |
| `updateRecordingChatMetadata` | `recordingId, startedAtMs, lastChet, signatures` | 无 | 更新 `started_at_ms`、`last_chet`、`chat_signatures`（`signatures` 数组转 JSON 字符串） |

## 字段说明

`recordings` 整行列：`recording_id, user_id, level_id, pool_type, recording_data, link, seek_table, started_at_ms, last_chet, chat_signatures, created_at`。

- `started_at_ms` 是**毫秒**时间戳。
- `chat_signatures` 是 JSON 数组字符串。
- 旧文档里的 `createRecording` 已删除，请用 `createRecordingFull`。
