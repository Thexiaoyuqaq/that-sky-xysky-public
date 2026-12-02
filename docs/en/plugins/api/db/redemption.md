# redemptionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Redemption codes. Access with `api.db.redemptionRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getRedemptionCode` | `code` | Row or `null` | Query by code |
| `hasRedeemed` | `userId, code` | `boolean` | Whether already redeemed |
| `redeemCode` | `userId, code, rewardGiven` | Nothing | Record a redemption |
| `getRedemptionHistory` | `userId, limit = 50` | Array | Redemption history |
