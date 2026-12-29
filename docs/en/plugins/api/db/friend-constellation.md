# friendConstellationRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Reads and writes for the friend constellation pages (star chart). Access with `api.db.friendConstellationRepository`.

Pages live in `friend_constellation_pages`: one row per user, `pages` holds a JSON array (default 10 pages × 10 star nodes each). Reading and writing friendships themselves is in [friendshipRepository](friendship.md).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getFriendConstellationPage` | `userId` | Row or `null` | Returns `{ pages, updated_at }`; prefers a row with non-empty `pages`, otherwise the newest row |
| `getConstellationFriendIds` | `userId` | Array | Friend IDs displayable on the star chart: excludes only "blocked by me" and "deleted by me"; keeps "deleted by them" and "blocked by them" |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | Filter the given IDs to displayable friends (excludes "blocked by me" and "deleted by me"; lowercased) |
| `getConstellationStorableFriendIdsAmong` | `userId, playerIds` | `Set` | Filter the given IDs to friends that may still be stored on a constellation page (only requires the friendship row to exist; blocked / soft-deleted keep their slot; lowercased) |
| `filterConstellationPagesForDisplay` | `pages, displayableIds` | Pages array | Filter constellation pages to the displayable IDs for the client response (no DB write); blocked / self-deleted entries are hidden |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | Friends with an active mutual relationship (neither deleted nor blocked) that appear on both constellation pages |
| `replaceFriendConstellationPages` | `userId, pages, { preserveHidden = false } = {}` | Normalized stored pages | Replace and save the layout. With `preserveHidden: true`, keep existing slots hidden by your blocks or soft deletes; move displaced entries to free slots when available |
| `addFriendToConstellation` | `userId, friendId, options = {}` | `{ pages, added, page_index, node_index }` | Place the friend in the first free node; refuses when not a friend or blocked by me (soft-deleted friends may be placed back) |
| `reconcileFriendConstellationPages` | `userId, options = {}` | Normalized pages array | Remove only entries whose friendship row no longer exists and repair broken nodes; blocked / soft-deleted friends keep their node; never auto-fills |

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

- `getConstellationFriendIds`: own rows with `blocked = 0 AND soft_deleted = 0`; deduplicated, ordered by `created_at, friend_id`.
- `getConstellationStorableFriendIdsAmong` only checks that the friendship row exists. `update_friend_constellation_pages` uses it to validate submitted IDs and enables `preserveHidden` when saving slots omitted by the client.
- `filterConstellationPagesForDisplay`: filters each page's `friends` to the given displayable ID set; empty pages become `{}`; never writes to the database. `get_friend_statues` uses it for `constellation_friend_pages`.
- `getMutualConstellationFriendIds`: first requires both sides to be unblocked and not soft-deleted, then requires each side to list the other on its own constellation page.
- `addFriendToConstellation`: requires a `userId → friendId` row that is not blocked (`soft_deleted` is ignored); returns `added: false` when already listed or no free slot (with `page_index` / `node_index` = `null`).
- `reconcileFriendConstellationPages`: removes only entries whose friendship row no longer exists; blocked / self-deleted friends keep their node (hidden at output time by `filterConstellationPagesForDisplay`) and return to the same node after unblock / restore; without a stored row it returns normalized empty pages without writing; saves only when something changed.
- Official behavior: blocking or soft-deleting a friend removes them from both `set_friend_statues` and `constellation_friend_pages`; unblocking / restoring returns them to their original node; `set_friend_statues` lists constellation-page friends first in page/node order, then friends not on the star chart.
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
