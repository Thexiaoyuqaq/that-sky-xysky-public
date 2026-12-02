# stageRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Stages and apartments. Access with `api.db.stageRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getStageDocument` | `userId, stageId, levelId?` | Row or `null` | Stage document |
| `setStageDocument` | `userId, stageId, levelId, revision` | Nothing | Save a stage document and revision |
| `updateApartmentStatus` | `userId, ownerId, welcomeLevel` | Nothing | Update apartment status |
| `leaveApartment` | `userId` | Nothing | Leave the apartment |
| `getFriendsInApartments` | `userId, updatedAfter` | Array | Friends currently in apartments |
