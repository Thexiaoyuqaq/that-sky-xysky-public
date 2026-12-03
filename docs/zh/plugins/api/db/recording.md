# recordingRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

录制。通过 `api.db.recordingRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getRecording` | `recordingId` | 行或 `null` | 返回录制记录 |
| `createRecording` | `recordingId, userId, recordingData` | 无 | 创建录制 |
| `getRecordingWithDetails` | `recordingId` | 行或 `null` | 返回带详情的录制 |
| `updateRecordingSeekTable` | `recordingId, seekTable` | 无 | 更新跳转表 |
| `updateRecordingChatMetadata` | `recordingId, startedAtMs, lastChet, signatures` | 无 | 更新聊天元数据 |
| `createRecordingFull` | `recordingId, userId, levelId, poolType, link, seekTable, startedAtMs?` | 无 | 创建带关卡/链接/跳转表的完整录制 |
