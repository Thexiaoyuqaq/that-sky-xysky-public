# penpalRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Legacy pen pal system (`penpals` / `penpal_messages` / `penpal_queue` tables). Access with `api.db.penpalRepository`.

> In the 0.35.x client, "pen pal messages" are rows in `social_feeds` with `pool_type = 'SocialFeedPenpal'`, served by [socialFeedPenpalRepository](social-feed-penpal.md). This repository operates the separate `penpals` relation tables.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getActivePenpalsCount` | `userId` | Number | Count of `status = 'active'` pen pals |
| `countPenpals` | `userId, status = null` | Number | Count pen pals; all statuses when `status` is empty |
| `getPenpalQueueEntry` | `userId` | Row or `null` | The player's match-queue row (`penpal_queue`) |
| `findPenpalMatch` | `userId` | Row or `null` | Any other player in the queue |
| `findPenpalMatchByLanguage` | `userId, language` | Row or `null` | Another player in the queue with `preferred_language = language` |
| `getPenpal` | `penpalId, userId` | Row or `null` | Full pen pal row from this user's perspective |
| `addPenpalQueue` | `userId, preferredLanguage` | Nothing | Join the queue (insert-ignore, existing rows are not updated) |
| `removePenpalQueue` | `userId` | Nothing | Leave the queue |
| `updatePenpalStatus` | `penpalId, userId, status` | Nothing | Update status on the user's row |
| `updatePenpalStatusByPartner` | `partnerId, userId, status` | Nothing | Update the status of the `partnerId → userId` row if it is `active` |
| `getPenpalsWithUnread` | `userId` | Array | Active pen pal rows plus `unread_count` (messages to this user with `is_read = 0`) |
| `createPenpalFull` | `penpalId, userId, partnerId, nickname, source` | Nothing | Create a pen pal row (`status = 'active'`, `message_count = 0`) |
| `getPenpalActive` | `penpalId, userId` | Row or `null` | This user's active pen pal row |
| `insertPenpalMessage` | `messageId, penpalId, fromUserId, toUserId, message, messageType` | Nothing | Insert a pen pal message; `messageType` defaults to `'text'`, `is_read = 0` |
| `updatePenpalMessageCount` | `penpalId` | Nothing | `message_count` + 1 and refresh `last_message_at` (both directions) |
| `getOtherSidePenpal` | `partnerId, userId` | Row or `null` | The other side's active row, only `{ penpal_id }` |
| `getPenpalMessages` | `userId, partnerId, limit, offset` | Array | Messages between the two (both directions), newest first; `limit` 1..500 default 50, `offset` 0..100000 default 0 |
| `markPenpalMessagesRead` | `userId, partnerId` | Nothing | Mark `partnerId → userId` unread messages as read |
| `updatePenpalNickname` | `penpalId, userId, nickname` | Nothing | Update the nickname on this user's row |

Reports for pen pal messages go through `socialFeedPenpalRepository.insertPenpalReport`.

## Removed methods

`createPenpal` (use `createPenpalFull`), `getPenpalsByFriends`, `getPenpalStatusCounts` (use `countPenpals` / `getActivePenpalsCount`) and `getPenpalBySenderReceiver` (use `getPenpal` / `getOtherSidePenpal`) were removed.

## Tables

- `penpals`: `id, penpal_id, user_id, partner_id, nickname, status, message_count, matched_at, last_message_at, source`.
- `penpal_messages`: `id, message_id, penpal_id, from_user_id, to_user_id, message, message_type, is_read, created_at`.
- `penpal_queue`: `id, user_id, preferred_language, queued_at`.

## Example

```js
const penpal = api.db.penpalRepository;
await penpal.addPenpalQueue(userId, 'zh');
const match = await penpal.findPenpalMatchByLanguage(userId, 'zh');
if (match) {
  await penpal.removePenpalQueue(userId);
  await penpal.removePenpalQueue(match.user_id);
}
```
