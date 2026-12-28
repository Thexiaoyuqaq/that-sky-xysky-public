# playerDataRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

云存档、外观与检查点。通过 `api.db.playerDataRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getUserdata` | `userId` | 行或 `null` | 返回存档整行：`user_id, time, version, data, updated_at` |
| `saveUserdataIfNewer` | `userId, time, version, data` | 无 | 比较后写入：无行时插入，已有行时仅当 `time` 为 `NULL` 或小于传入 `time` 才覆盖 |
| `getOutfit` | `userId` | 行或 `null` | 返回 `{ outfit_data }`，没有记录时 `null` |
| `getOutfitsByUserIds` | `userIds` | `Map` | 批量查外观，键为 `user_id` 字符串，值为 `outfit_data`；空数组返回空 `Map` |
| `upsertOutfit` | `userId, outfitData` | 无 | 插入或更新外观 |
| `getCheckpoints` | `userId` | 数组 | 返回全部检查点整行，按 `updated_at` 倒序 |
| `upsertCheckpoint` | `userId, levelId, levelHash, bstId, states, isFurthest, arcOrder` | 无 | 按 `(user_id, level_id)` 插入或更新检查点 |
| `getCheckpointCount` | `userId` | 数字 | 返回检查点数量 |

## 字段说明

- `userdata`：`time` 是客户端逻辑时钟（uint32 秒），不是服务器时间；只有 `server.time > local.time` 客户端才会采用。服务端写入规则是「严格大于已存时间才覆盖」，`time = 0` 表示新客户端（不能直接转成 now）。
- `outfits` 行列：`user_id, outfit_data, updated_at`；`outfit_data` 是 JSON 字符串。
- `checkpoints` 行列：`id, user_id, level_id, level_hash, bst_id, states, is_furthest, arc_order, updated_at`。
- 旧文档里的 `upsertUserdata` 已删除（云存档必须走 CAS 规则），请用 `saveUserdataIfNewer`。

## 示例

```js
const playerData = api.db.playerDataRepository;
const row = await playerData.getUserdata(userId);
if (!row || row.time < clientTime) {
  await playerData.saveUserdataIfNewer(userId, clientTime, version, data);
}
const outfits = await playerData.getOutfitsByUserIds([a, b, c]); // Map<userId, outfit_data>
```
