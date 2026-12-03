# recordingRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Recordings. Access with `api.db.recordingRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getRecording` | `recordingId` | Row or `null` | Recording row |
| `createRecording` | `recordingId, userId, recordingData` | Nothing | Create a recording |
| `getRecordingWithDetails` | `recordingId` | Row or `null` | Recording with details |
| `updateRecordingSeekTable` | `recordingId, seekTable` | Nothing | Update the seek table |
| `updateRecordingChatMetadata` | `recordingId, startedAtMs, lastChet, signatures` | Nothing | Update chat metadata |
| `createRecordingFull` | `recordingId, userId, levelId, poolType, link, seekTable, startedAtMs?` | Nothing | Create a full recording with level/link/seek table |
