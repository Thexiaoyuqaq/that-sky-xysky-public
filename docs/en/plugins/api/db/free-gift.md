# freeGiftRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Free gifts (heart light / candle gifts). Access with `api.db.freeGiftRepository`. Data in `free_gifts`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createFreeGiftFull` | `giftId, fromUserId, toUserId, giftType, currencyType, currencyCount, status = 'pending'` | `boolean` | Create a gift (insert-ignore); whether a new row was actually inserted |
| `getPendingFreeGiftsFull` | `userId` | Array | Pending gifts received, oldest first |
| `getSentPendingFreeGiftsFull` | `userId` | Array | Pending gifts sent |
| `getFreeGift` | `giftId` | Row or `null` | By gift id |
| `claimPendingFreeGift` | `giftId, toUserId` | `boolean` | Mark pending → `claimed` and set `claimed_at`; `false` when already claimed or not the recipient's |
| `countPendingGifts` | `userId` | Number | Pending gift count |
| `getSentMessageGifts` | `userId` | Array | Gifts I sent (`gift_type = 'gift'`), including `pending` / `claimed`, for `get_pending_messages` |
| `getReceivedMessageGifts` | `userId, excludeFreeGifts = false` | Array | Pending gifts for me; `excludeFreeGifts: true` excludes `gift_heart_wax` / `gift_wax` |

## Row fields

All queries return these columns: `gift_id, from_user_id, to_user_id, gift_type, currency_type, currency_count, status, created_at, claimed_at`.

- `status`: `pending` / `claimed`.
- `currency_count` is the amount of currency in the gift, `currency_type` the currency field name.

## Example

```js
const gifts = api.db.freeGiftRepository;
const pending = await gifts.getPendingFreeGiftsFull(userId);
if (pending.length) {
  const ok = await gifts.claimPendingFreeGift(pending[0].gift_id, userId);
}
```
