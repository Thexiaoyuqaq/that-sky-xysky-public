# freeGiftRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

免费礼物。通过 `api.db.freeGiftRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `createFreeGiftFull` | `giftId, fromUserId, toUserId, giftType, currencyType, currencyCount, status = 'pending'` | `boolean` | 创建礼物；已存在则忽略 |
| `getPendingFreeGiftsFull` | `userId` | 数组 | 返回收到的待领取礼物，按创建时间升序 |
| `getSentPendingFreeGiftsFull` | `userId` | 数组 | 返回送出的待领取礼物 |
| `getFreeGift` | `giftId` | 行或 `null` | 按礼物 ID 查询 |
| `claimPendingFreeGift` | `giftId, toUserId` | `boolean` | 领取待领取礼物 |
| `countPendingGifts` | `userId` | 数字 | 返回待领取礼物数量 |
| `getSentMessageGifts` | `userId` | 数组 | 返回我送出的蜡烛礼物（`gift_type: 'gift'`），含已被领取的（status 为 `pending` 或 `claimed`），供 `get_pending_messages` 使用 |
| `getReceivedMessageGifts` | `userId, excludeFreeGifts = false` | 数组 | 返回待我领取的礼物；`excludeFreeGifts` 为 `true` 时排除 `gift_heart_wax` / `gift_wax` 类型 |
