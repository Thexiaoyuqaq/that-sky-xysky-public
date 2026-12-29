# freeGiftRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

普通爱心礼物与免费心火共用 `free_gifts` 表。通过 `api.db.freeGiftRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `createFreeGiftFull` | `giftId, fromUserId, toUserId, giftType, currencyType, currencyCount, status = 'pending'` | `boolean` | 创建礼物（插入忽略）；返回是否真的插入了新行 |
| `getPendingFreeGiftsFull` | `userId` | 数组 | 返回收到的待领取免费礼物，不含普通爱心 `gift`，按创建时间升序 |
| `getSentPendingFreeGiftsFull` | `userId` | 数组 | 返回送出的待领取免费礼物，不含普通爱心 `gift` |
| `getFreeGift` | `giftId` | 行或 `null` | 按礼物 ID 查询 |
| `claimPendingFreeGift` | `giftId, toUserId` | `boolean` | 把待领取礼物改为 `claimed` 并写 `claimed_at`；已领取或不属于该收件人返回 `false` |
| `countPendingGifts` | `userId` | 数字 | 返回待领取礼物数量 |
| `getSentMessageGifts` | `userId` | 数组 | 返回我送出的礼物（`gift_type = 'gift'`），含 `pending` / `claimed`，供 `get_pending_messages` 使用 |
| `getReceivedMessageGifts` | `userId, excludeFreeGifts = false` | 数组 | 返回待我领取的礼物；`excludeFreeGifts` 为 `true` 时排除 `gift_heart_wax` / `gift_wax` 类型 |

## 返回字段

礼物行的列（所有查询只返回这些列）：`gift_id, from_user_id, to_user_id, gift_type, currency_type, currency_count, status, created_at, claimed_at`。

- `status`：`pending` / `claimed`。
- 新建的普通爱心礼物（`gift`）存的是收件人奖励 `heart × 1`；发送端的 `candles × 3` 是扣款成本，由协议层单独输出。旧版未领取记录即使存的是 `candles × 3`，领取接口仍按 `heart × 1` 发放。
- `claimPendingFreeGift` 只更新状态，不发放货币。不要用它代替游戏的领取接口。

## 示例

```js
const gifts = api.db.freeGiftRepository;
const pending = await gifts.getPendingFreeGiftsFull(userId);
const giftIds = pending.map(gift => gift.gift_id);
```
