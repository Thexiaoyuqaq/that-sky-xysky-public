# freeGiftRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Free gifts. Access with `api.db.freeGiftRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `createFreeGiftFull` | `giftId, fromUserId, toUserId, giftType, currencyType, currencyCount, status = 'pending'` | `boolean` | Create a gift; ignored if it already exists |
| `getPendingFreeGiftsFull` | `userId` | Array | Pending gifts received, oldest first |
| `getSentPendingFreeGiftsFull` | `userId` | Array | Pending gifts sent |
| `getFreeGift` | `giftId` | Row or `null` | Query by gift ID |
| `claimPendingFreeGift` | `giftId, toUserId` | `boolean` | Claim a pending gift |
| `countPendingGifts` | `userId` | Number | Pending gift count |
