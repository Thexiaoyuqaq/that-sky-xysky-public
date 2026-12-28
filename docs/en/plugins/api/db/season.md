# seasonRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Season progress. Access with `api.db.seasonRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `completeSeasonProgress` | `userId, seasonId` | Nothing | Mark the matching `season_progress` row completed (`completed = 1`) and update `updated_at`; never inserts |

This only updates season progress: it does not grant the season pass, convert season candles, or write the `season_finish_<id>` unlock. See [Season config](../../../content.md#season-config) for the built-in season settlement flow.
