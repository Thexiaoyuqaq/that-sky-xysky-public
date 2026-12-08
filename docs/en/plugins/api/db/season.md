# seasonRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Season progress. Access with `api.db.seasonRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `completeSeasonProgress` | `userId, seasonId` | Nothing | Mark the matching `season_progress` row as complete and update `updated_at`, without creating a new row |

This method updates progress only. It does not grant a season pass, convert seasonal candles or write the `season_finish_<id>` unlock. See [Season configuration](../../../content.md#season-configuration) for the built-in settlement flow.
