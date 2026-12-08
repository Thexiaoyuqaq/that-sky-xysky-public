# commerceRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Orders, in-app purchases and purchase records. Access with `api.db.commerceRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCommerceOrder` | `orderId` | Row or `null` | Full order row |
| `getPendingCommerceOrder` | `userId, productId` | Row or `null` | Latest `pending` order for a product |
| `getCommerceOrderByExternal` | `userId, platform, externalOrder` | Row or `null` | Latest order by platform and external order ID |
| `getCommerceOrdersForFriend` | `userId, friendId` | Array | Completed orders sent by `userId` to `friendId`. Returns `product_id` and `completed_at`, most recent first |
| `acknowledgeCommerceOrder` | `orderId, userId, platform, productId` | `boolean` | Mark the external acknowledgement |
| `createCommerceOrder` | `orderId, userId, targetUserId, productId, platform, amount = 0, status = 'pending', receipt = null, externalOrder = null` | Order ID | Create an order; generates a UUID when `orderId` is empty |
| `updateCommerceOrderStatus` | `orderId, status` | `boolean` | Update status |
| `completeCommerceOrder` | `orderId, userId, receipt` | `boolean` | Move `processing` to `completed` and store the receipt |
| `claimCommerceOrder` | `orderId, userId` | `boolean` | Move `pending` to `processing` |
| `releaseCommerceOrder` | `orderId, userId` | `boolean` | Move `processing` back to `pending` |
| `addPurchase` | `userId, itemId, itemType, currencyType, amount` | Nothing | Write a purchase record |
| `getPurchasesByType` | `userId, itemType` | Array | Purchase count and last purchase time per item |
| `getPurchasesByTypeSince` | `userId, itemType, since` | Array | Same, limited to purchases after `since` |
| `getPurchaseCountSince` | `userId, itemId, itemType, since` | Number | Purchase count for one item after `since` |

`getCommerceOrdersForFriend` reads the current player's gift history, not the friend's owned products. See [Shops and products](../../../content.md#shops-and-products) for how `friend_info` reports owned products.
