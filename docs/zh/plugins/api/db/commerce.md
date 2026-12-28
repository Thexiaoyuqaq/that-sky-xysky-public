# commerceRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

订单、内购与购买记录。通过 `api.db.commerceRepository` 访问。订单在 `commerce_orders` 表，购买历史在 `purchases` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getCommerceOrder` | `orderId` | 行或 `null` | 按订单号返回整行 |
| `getPendingCommerceOrder` | `userId, productId` | 行或 `null` | 返回该玩家某商品最近的 `pending` 订单 |
| `getCommerceOrderByExternal` | `userId, platform, externalOrder` | 行或 `null` | 按平台和外部订单号返回最近订单 |
| `getCommerceOrdersForFriend` | `userId, friendId` | 数组 | 返回 `userId` 送给 `friendId` 的已完成订单，字段 `{ product_id, completed_at }`，按完成时间倒序 |
| `acknowledgeCommerceOrder` | `orderId, userId, platform, productId` | `boolean` | 标记外部确认 `external_ack = 1`，四列都需匹配 |
| `createCommerceOrder` | `orderId, userId, targetUserId, productId, platform, amount = 0, status = 'pending', receipt = null, externalOrder = null` | 订单号 | 创建订单；`orderId` 为空时自动生成 UUID；`targetUserId` 为空时等于 `userId`；`platform` 为空时为 `'steam'`；`status = 'completed'` 时同步写 `completed_at` |
| `completeCommerceOrder` | `orderId, userId, receipt` | `boolean` | 把 `processing` 订单置为 `completed` 并写回执 |
| `claimCommerceOrder` | `orderId, userId` | `boolean` | 把 `pending` 订单置为 `processing`（防并发处理） |
| `releaseCommerceOrder` | `orderId, userId` | `boolean` | 把 `processing` 订单退回 `pending` |
| `addPurchase` | `userId, itemId, itemType, currencyType, amount` | 无 | 写入购买记录 |
| `getPurchasesByType` | `userId, itemType` | 数组 | 按 `item_id` 统计购买次数，返回 `{ item_id, count, last_purchase }` |
| `getPurchasesByTypeSince` | `userId, itemType, since` | 数组 | 同上，只统计 `purchased_at >= since` 的记录 |
| `getPurchaseCountSince` | `userId, itemId, itemType, since` | 数字 | 某商品在指定时间后的购买次数 |

## 字段说明

- `commerce_orders` 整行：`id, order_id, user_id, target_user_id, product_id, platform, amount, status, receipt, external_order, external_ack, created_at, updated_at, completed_at`。状态流转：`pending → processing → completed`；`claimCommerceOrder` / `completeCommerceOrder` / `releaseCommerceOrder` 都要求当前状态与调用者匹配，返回是否真的更新。
- `getCommerceOrdersForFriend` 是当前玩家的送礼记录，不是好友的商品拥有列表；`friend_info` 如何判断好友已拥有的商品，见[商店和商品](../../../content.md#商店和商品)。
- 旧文档里的 `updateCommerceOrderStatus` 已删除，请按上面的状态方法流转。
