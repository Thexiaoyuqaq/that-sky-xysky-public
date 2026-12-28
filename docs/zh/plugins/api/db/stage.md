# stageRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

舞台 / 公寓文档与状态（`/service/stage/*`）。通过 `api.db.stageRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getStageDocument` | `userId, stageId, levelId = null` | 行或 `null` | 返回舞台文档整行；传 `levelId` 时精确匹配，否则返回最新一条（按 `updated_at` 倒序） |
| `setStageDocument` | `userId, stageId, levelId, revision` | `{ row, accepted }` | 保存舞台文档；`revision` 为 `{ sequence, version, propsCount, stageJson }`；已有行的 `sequence` 大于传入值时不会覆盖，但仍返回 `{ row: 当前行, accepted: true }`；新行插入忽略；整个过程在事务中执行 |
| `updateApartmentStatus` | `userId, ownerId, welcomeLevel` | 无 | 该玩家进入 `ownerId` 的小屋：`in_apartment = 1`，记录欢迎等级 |
| `leaveApartment` | `userId` | 无 | 离开小屋：`owner_id`、`welcome_level` 置空，`in_apartment = 0` |
| `getFriendsInApartments` | `userId, updatedAfter` | 数组 | 返回仍在好友小屋里、且 `updated_at >= updatedAfter`（Unix 秒）的好友，最多 150 条，元素 `{ friend_id, nickname }` |

## 字段说明

- `stage_documents` 整行列：`id, user_id, stage_id, level_id, sequence, version, props_count, stage_json, updated_at`。
- `apartment_status` 整行列：`user_id, owner_id, welcome_level, in_apartment, updated_at`。
- `getFriendsInApartments` 只关联 `friendships` 中 `soft_deleted = 0` 的好友；`nickname` 优先取好友备注，其次 `users.username`，都没有时为 `'新朋友'`。

## 示例

```js
const stage = api.db.stageRepository;
const doc = await stage.getStageDocument(ownerId, stageId, levelId);
await stage.updateApartmentStatus(userId, ownerId, 'friends_only');
const inApartments = await stage.getFriendsInApartments(userId, Math.floor(Date.now() / 1000) - 600);
```
