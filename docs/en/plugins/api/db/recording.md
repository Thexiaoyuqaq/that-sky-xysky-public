# recordingRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Recording records. Access with `api.db.recordingRepository`. Data in `recordings`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getRecording` | `recordingId` | Row or `null` | Full recording row |
| `getRecordingWithDetails` | `recordingId` | Row or `null` | Display fields only: `recording_id, user_id, level_id, pool_type, seek_table, link, started_at_ms, last_chet, chat_signatures` |
| `createRecordingFull` | `recordingId, userId, levelId, poolType, link, seekTable, startedAtMs = Date.now()` | Nothing | Create a recording: `recording_data = null`, `last_chet = 0`, `chat_signatures = '[]'` |
| `updateRecordingSeekTable` | `recordingId, seekTable` | Nothing | Update `seek_table` |
| `updateRecordingChatMetadata` | `recordingId, startedAtMs, lastChet, signatures` | Nothing | Update `started_at_ms`, `last_chet`, `chat_signatures` (array stored as JSON) |

## Fields

Full `recordings` columns: `recording_id, user_id, level_id, pool_type, recording_data, link, seek_table, started_at_ms, last_chet, chat_signatures, created_at`.

- `started_at_ms` is a **millisecond** timestamp.
- `chat_signatures` is a JSON array string.
- `createRecording` from older docs was removed; use `createRecordingFull`.
