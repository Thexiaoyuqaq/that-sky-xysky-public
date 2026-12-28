# serendipityRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Serendipity match records. Access with `api.db.serendipityRepository`. Data in `serendipity_matches`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getSerendipityTypes` | `userId` | Array | Distinct serendipity types involving the player, items `{ serendipity_type }`; matches both `user_id` and `matched_user_id` |
| `getSerendipityMatches` | `userId` | Array | Matches this player initiated, newest first by `matched_at`: `{ matched_user_id, serendipity_type, matched_at }` |

## Fields

Full `serendipity_matches` columns: `id, user_id, matched_user_id, serendipity_type, matched_at`. `getSerendipityMatches` only returns the `user_id = userId` direction; use `getSerendipityTypes` to see the reverse side.
