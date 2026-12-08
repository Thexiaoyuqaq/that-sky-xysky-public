# commerceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

订单、内购和购买记录。通过 `api.db.commerceRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCommerceOrder` | `orderId` | 行或 `null` | 按订单号返回整行 |
| `getPendingCommerceOrder` | `userId, productId` | 行或 `null` | 返回该玩家某商品最近的 `pending` 订单 |
| `getCommerceOrderByExternal` | `userId, platform, externalOrder` | 行或 `null` | 按平台和外部订单号返回最近订单 |
| `getCommerceOrdersForFriend` | `userId, friendId` | 数组 | 返回 `userId` 送给 `friendId` 的已完成订单，字段为 `product_id`、`completed_at`；按完成时间倒序 |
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

`getCommerceOrdersForFriend` 是当前玩家的送礼记录，不是好友的商品拥有列表。`friend_info` 如何判断好友已拥有的商品，见[商店和商品](../../../content.md#商店和商品)。
