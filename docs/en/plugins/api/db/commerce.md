# commerceRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Orders, in-app purchases and purchase history. Access with `api.db.commerceRepository`. Orders live in `commerce_orders`, purchase history in `purchases`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getCommerceOrder` | `orderId` | Row or `null` | Full order row by id |
| `getPendingCommerceOrder` | `userId, productId` | Row or `null` | Latest `pending` order of the user for the product |
| `getCommerceOrderByExternal` | `userId, platform, externalOrder` | Row or `null` | Latest order by platform and external order number |
| `getCommerceOrdersForFriend` | `userId, friendId` | Array | Completed orders `userId` sent to `friendId`: `{ product_id, completed_at }`, newest first |
| `acknowledgeCommerceOrder` | `orderId, userId, platform, productId` | `boolean` | Mark `external_ack = 1`; all four columns must match |
| `createCommerceOrder` | `orderId, userId, targetUserId, productId, platform, amount = 0, status = 'pending', receipt = null, externalOrder = null` | Order id | Create an order; empty `orderId` generates a UUID; empty `targetUserId` becomes `userId`; empty `platform` becomes `'steam'`; `status = 'completed'` also sets `completed_at` |
| `completeCommerceOrder` | `orderId, userId, receipt` | `boolean` | Move a `processing` order to `completed` with a receipt |
| `claimCommerceOrder` | `orderId, userId` | `boolean` | Move a `pending` order to `processing` (guards against concurrent processing) |
| `releaseCommerceOrder` | `orderId, userId` | `boolean` | Move a `processing` order back to `pending` |
| `addPurchase` | `userId, itemId, itemType, currencyType, amount` | Nothing | Insert a purchase record |
| `getPurchasesByType` | `userId, itemType` | Array | Group purchases by `item_id`: `{ item_id, count, last_purchase }` |
| `getPurchasesByTypeSince` | `userId, itemType, since` | Array | Same, only `purchased_at >= since` |
| `getPurchaseCountSince` | `userId, itemId, itemType, since` | Number | Purchase count of one item since the given time |

## Fields

- Full `commerce_orders` row: `id, order_id, user_id, target_user_id, product_id, platform, amount, status, receipt, external_order, external_ack, created_at, updated_at, completed_at`. State flow: `pending → processing → completed`; `claimCommerceOrder` / `completeCommerceOrder` / `releaseCommerceOrder` each require the current state and owner, and return whether a row actually changed.
- `getCommerceOrdersForFriend` lists gifts this player sent, not what the friend owns; see [Shops and products](../../../content.md#shops-and-products) for how `friend_info` decides ownership.
- `updateCommerceOrderStatus` from older docs was removed; use the state methods above.
