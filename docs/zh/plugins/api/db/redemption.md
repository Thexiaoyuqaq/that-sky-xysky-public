# redemptionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

兑换码。通过 `api.db.redemptionRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getRedemptionCode` | `code` | 行或 `null` | 按兑换码查询 |
| `hasRedeemed` | `userId, code` | `boolean` | 是否已兑换 |
| `redeemCode` | `userId, code, rewardGiven` | 无 | 记录兑换结果 |
| `getRedemptionHistory` | `userId, limit = 50` | 数组 | 返回兑换历史 |
