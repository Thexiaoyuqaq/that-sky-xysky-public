# playerVarRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Player variables. Access with `api.db.playerVarRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getPlayerVar` | `userId, varKey` | Value or `null` | Read a variable |
| `setPlayerVar` | `userId, varKey, varValue, executor?` | Nothing | Insert or update a variable; `executor` accepts a transaction executor |
| `deletePlayerVar` | `userId, varKey` | Nothing | Delete a variable |
