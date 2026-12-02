# stageRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

场景和小屋。通过 `api.db.stageRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getStageDocument` | `userId, stageId, levelId?` | 行或 `null` | 返回场景文档 |
| `setStageDocument` | `userId, stageId, levelId, revision` | 无 | 保存场景文档和版本号 |
| `updateApartmentStatus` | `userId, ownerId, welcomeLevel` | 无 | 更新小屋状态 |
| `leaveApartment` | `userId` | 无 | 离开小屋 |
| `getFriendsInApartments` | `userId, updatedAfter` | 数组 | 返回在好友小屋里的人 |
