# freeGiftRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Ordinary heart gifts and free heart-light gifts share the `free_gifts` table. Access it with `api.db.freeGiftRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createFreeGiftFull` | `giftId, fromUserId, toUserId, giftType, currencyType, currencyCount, status = 'pending'` | `boolean` | Create a gift (insert-ignore); whether a new row was actually inserted |
| `getPendingFreeGiftsFull` | `userId` | Array | Incoming pending free gifts, oldest first; excludes ordinary heart gifts (`gift`) |
| `getSentPendingFreeGiftsFull` | `userId` | Array | Outgoing pending free gifts; excludes ordinary heart gifts (`gift`) |
| `getFreeGift` | `giftId` | Row or `null` | By gift id |
| `claimPendingFreeGift` | `giftId, toUserId` | `boolean` | Mark pending → `claimed` and set `claimed_at`; `false` when already claimed or not the recipient's |
| `countPendingGifts` | `userId` | Number | Pending gift count |
| `getSentMessageGifts` | `userId` | Array | Gifts I sent (`gift_type = 'gift'`), including `pending` / `claimed`, for `get_pending_messages` |
| `getReceivedMessageGifts` | `userId, excludeFreeGifts = false` | Array | Pending gifts for me; `excludeFreeGifts: true` excludes `gift_heart_wax` / `gift_wax` |

## Row fields

All queries return these columns: `gift_id, from_user_id, to_user_id, gift_type, currency_type, currency_count, status, created_at, claimed_at`.

- `status`: `pending` / `claimed`.
- New ordinary heart gifts (`gift`) store the recipient’s reward (`heart × 1`). The sender’s cost (`candles × 3`) is reported separately by the protocol. The claim endpoint also grants `heart × 1` for older pending rows that stored `candles × 3`.
- `claimPendingFreeGift` only updates status. It does not grant currency and is not a replacement for the game’s claim endpoint.

## Example

```js
const gifts = api.db.freeGiftRepository;
const pending = await gifts.getPendingFreeGiftsFull(userId);
const giftIds = pending.map(gift => gift.gift_id);
```
