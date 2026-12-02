# infractionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Infraction records. Access with `api.db.infractionRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getActiveInfractions` | `userId` | Array | Active, unexpired infractions for the user |
| `getAllActiveInfractions` | — | Array | All active, unexpired infractions |
| `getActiveInfractionsMany` | `userIds` | Array | Active infractions for several users |
| `getAllInfractions` | — | Array | All infractions |
| `getInfractionById` | `id` | Row or `null` | Query by ID |
| `createInfraction` | `userId, infractionType, reason, createdAt, expiresAt, extra = {}` | Nothing | Create a record; `extra` is merged in |
| `updateInfraction` | `id, fields = {}` | Nothing | Update the given fields |
| `revokeInfraction` | `id` | Nothing | Mark as revoked |
| `getActiveInfractionById` | `id` | Row or `null` | Active infraction by ID |
