# socialFeedPenpalRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Pen pal messages in the social feed: rows in `social_feeds` with `pool_type = 'SocialFeedPenpal'`. Access with `api.db.socialFeedPenpalRepository`.

The recipient is stored in `posted_to` (also duplicated in `extra_data.posted_to`), the sender in `user_id`. For the posts themselves see [socialFeedRepository](social-feed.md); for the legacy pen pal tables see [penpalRepository](penpal.md).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPenpalFeeds` | `userId, friendIds, now = Date.now()` | Array | Inbox of `posted_to = userId`: visible, unexpired, newest first; only senders in `friendIds` when non-empty; only the latest message per sender |
| `hasReceivedPenpal` | `viewerId, friendId, now = Date.now()` | `boolean` | Whether `friendId`'s inbox has any visible unexpired message (any sender) |
| `retirePreviousPenpals` | `userId, receiverId` | Number | Mark older `userId → receiverId` messages as `state = 'deleted'`; returns updated rows |
| `getPenpalFeedBySender` | `senderId, receiverId, now = Date.now()` | Row or `null` | Latest visible unexpired message strictly in the `sender → receiver` direction |
| `markPenpalRead` | `penpalId, viewerId` | Number | Writes `read_at` (ISO string) into `extra_data`; sender or recipient only |
| `deletePenpalFeed` | `penpalId, viewerId` | Number | Marks the message `deleted`; sender or recipient only |
| `insertPenpalReport` | `penpalId, userId, createdAt = now (sec)` | Nothing | Insert into `penpal_reports`; one row per user + message |

## Matching rules

- User IDs accept dashed or undashed UUIDs and a `:hash` suffix; comparison strips the suffix and dashes and lowercases.
- `penpalId` is the message's `social_feed_id`; lookup accepts the full id, a full-id prefix, or the base UUID prefix.
- All-zero UUIDs in `friendIds` are ignored; an empty array means "no sender filter".
- Visible means `state` is `normal` or `NULL`; unexpired means `expire_at` is `NULL` or greater than `now`.
- Per-sender de-duplication happens at query time (keyed by `user_id` without `:hash` / dashes), keeping the newest. `retirePreviousPenpals` actually marks old rows `deleted`.

## Protocol mapping

| Protocol endpoint | Method |
| --- | --- |
| `get_penpals` | `getPenpalFeeds` |
| `get_penpal_status` `received_from_others` | `hasReceivedPenpal` |
| `get_penpal_by_sender_receiver` | `getPenpalFeedBySender` |
| `read_penpal` | `markPenpalRead` |
| `delete_penpal` | `deletePenpalFeed` |
| `report_penpal` | `insertPenpalReport` |

Creating a `SocialFeedPenpal` message goes through `socialFeedRepository.createSocialFeed` with `postedTo` set to the recipient; call `retirePreviousPenpals` to replace older messages from the same sender.

## Example

```js
const penpals = await api.db.socialFeedPenpalRepository.getPenpalFeeds(userId, friendIds);
const hasUnread = await api.db.socialFeedPenpalRepository.hasReceivedPenpal(viewerId, friendId);
await api.db.socialFeedPenpalRepository.markPenpalRead(penpalId, viewerId);
```
