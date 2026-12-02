# commerceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

订单、内购和购买记录。通过 `api.db.commerceRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCommerceOrder` | `orderId` | 行或 `null` | 按订单号返回整行 |
| `getPendingCommerceOrder` | `userId, productId` | 行或 `null` | 返回该玩家某商品最近的 `pending` 订单 |
| `getCommerceOrderByExternal` | `userId, platform, externalOrder` | 行或 `null` | 按平台和外部订单号返回最近订单 |
| `getCommerceOrdersForFriend` | `userId, friendId` | 数组 | 返回该玩家为某好友完成的订单（商品、完成时间） |
| `acknowledgeCommerceOrder` | `orderId, userId, platform, productId` | `boolean` | 标记外部确认 |
| `createCommerceOrder` | `orderId, userId, targetUserId, productId, platform, amount = 0, status = 'pending', receipt = null, externalOrder = null` | 订单号 | 创建订单；`orderId` 为空时自动生成 UUID |
| `updateCommerceOrderStatus` | `orderId, status` | `boolean` | 更新状态 |
| `completeCommerceOrder` | `orderId, userId, receipt` | `boolean` | 把 `processing` 订单置为 `completed` 并写回执 |
| `claimCommerceOrder` | `orderId, userId` | `boolean` | 把 `pending` 订单置为 `processing` |
| `releaseCommerceOrder` | `orderId, userId` | `boolean` | 把 `processing` 订单退回 `pending` |
| `addPurchase` | `userId, itemId, itemType, currencyType, amount` | 无 | 写入购买记录 |
| `getPurchasesByType` | `userId, itemType` | 数组 | 按商品统计购买次数和最后购买时间 |
| `getPurchasesByTypeSince` | `userId, itemType, since` | 数组 | 同上，只统计指定时间之后 |
| `getPurchaseCountSince` | `userId, itemId, itemType, since` | 数字 | 返回某商品在指定时间后的购买次数 |
