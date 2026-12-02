# penpalRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Pen pal matching, messages and status. Access with `api.db.penpalRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getActivePenpalsCount` | `userId` | Number | Active pen pal count |
| `countPenpals` | `userId, status?` | Number | Count by status |
| `getPenpalQueueEntry` | `userId` | Row or `null` | The player's match queue entry |
| `findPenpalMatch` | `userId` | Row or `null` | Find a match |
| `getPenpal` | `penpalId, userId` | Row or `null` | A pen pal relationship |
| `addPenpalQueue` | `userId, preferredLanguage` | Nothing | Join the queue |
| `removePenpalQueue` | `userId` | Nothing | Leave the queue |
| `createPenpal` | `penpalId, userId, partnerId` | Nothing | Create a relationship |
| `updatePenpalStatus` | `penpalId, userId, status` | Nothing | Update status |
| `getPenpalsWithUnread` | `userId` | Array | Pen pals with unread messages |
| `findPenpalMatchByLanguage` | `userId, language` | Row or `null` | Match by language |
| `createPenpalFull` | `penpalId, userId, partnerId, nickname, source` | Nothing | Create a full relationship |
| `getPenpalActive` | `penpalId, userId` | Row or `null` | An active relationship |
| `insertPenpalMessage` | `messageId, penpalId, fromUserId, toUserId, message, messageType` | Nothing | Write a pen pal message |
| `updatePenpalMessageCount` | `penpalId` | Nothing | Update the message count |
| `getOtherSidePenpal` | `partnerId, userId` | Row or `null` | The other side's relationship row |
| `getPenpalMessages` | `userId, partnerId, limit, offset` | Array | Page through messages |
| `markPenpalMessagesRead` | `userId, partnerId` | Nothing | Mark messages read |
| `updatePenpalNickname` | `penpalId, userId, nickname` | Nothing | Update the nickname |
| `updatePenpalStatusByPartner` | `partnerId, userId, status` | Nothing | Update status from the partner's side |
| `getPenpalsByFriends` | `userId, friendIds` | Array | Pen pals who are also friends |
| `getPenpalStatusCounts` | `userId` | Row | Counts by status |
| `getPenpalBySenderReceiver` | `userId, partnerId` | Row or `null` | Look up by sender and receiver |
