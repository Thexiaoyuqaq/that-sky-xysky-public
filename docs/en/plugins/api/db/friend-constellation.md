# friendConstellationRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Reads and writes for the friend constellation pages (star chart). Access with `api.db.friendConstellationRepository`.

Pages live in `friend_constellation_pages`: one row per user, `pages` holds a JSON array (default 10 pages × 10 star nodes each). Reading and writing friendships themselves is in [friendshipRepository](friendship.md).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getFriendConstellationPage` | `userId` | Row or `null` | Returns `{ pages, updated_at }`; prefers a row with non-empty `pages`, otherwise the newest row |
| `getConstellationFriendIds` | `userId` | Array | Friend IDs displayable in the constellation / statues: excludes "blocked by me", "deleted by me" and "deleted by them"; keeps "blocked by them" |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | Filter the given IDs to displayable friends (lowercased) |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | Friends with an active mutual relationship that appear on both constellation pages |
| `replaceFriendConstellationPages` | `userId, pages` | Normalized pages array | Replace all pages and save |
| `addFriendToConstellation` | `userId, friendId, options = {}` | `{ pages, added, page_index, node_index }` | Place the friend in the first free node; refuses when not a friend, blocked or soft-deleted |
| `reconcileFriendConstellationPages` | `userId, options = {}` | Normalized pages array | Remove no-longer-displayable friends and repair broken nodes; never auto-fills |

## Data shape

```json
[
  {
    "name": "page name",
    "friends": [
      { "friend_id": "uuid", "constellation_node_index": 0 }
    ]
  }
]
```

- Default 10 pages, node index `0..9`. `addFriendToConstellation` and `reconcileFriendConstellationPages` accept `options.pageCount` / `options.nodesPerPage` (min 1).
- `replaceFriendConstellationPages` always normalizes to 10 × 10: pads pages, de-duplicates `friend_id` (case-insensitive, first wins), drops out-of-range or duplicate node indices.
- Only `friend_id` and `constellation_node_index` are stored per entry; a non-string `name` becomes `''`.

## Behaviour

- `getConstellationFriendIds`: own row `blocked = 0 AND soft_deleted = 0` and reverse row `soft_deleted = 0` (a missing reverse row passes); deduplicated, ordered by `created_at, friend_id`.
- `getMutualConstellationFriendIds`: first requires both sides to be unblocked and not soft-deleted, then requires each side to list the other on its own constellation page.
- `addFriendToConstellation`: requires a `userId → friendId` row that is neither blocked nor soft-deleted; returns `added: false` when already listed or no free slot (with `page_index` / `node_index` = `null`).
- `reconcileFriendConstellationPages`: removes entries not in `getConstellationFriendIds`; valid friends that were displaced are re-placed in free slots (dropped when out of slots); without a stored row it returns normalized empty pages without writing; saves only when something changed.
- New friends are added to the constellation page by `friendshipRepository.createFriendshipBidirectional` (when the row was only soft-deleted) and `friendshipRepository.restoreFriendBidirectional`, both of which call `addFriendToConstellation` and therefore use the first free node of page one.

## Example

```js
const constellation = api.db.friendConstellationRepository;
const page = await constellation.getFriendConstellationPage(userId); // { pages, updated_at } | null
const shown = await constellation.getConstellationFriendIds(userId);    // string[]
const res = await constellation.addFriendToConstellation(userId, friendId);
if (res.added) {
  api.logger.info(`added to constellation page=${res.page_index} node=${res.node_index}`);
}
```
