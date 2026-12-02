# sessionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Login sessions. Access with `api.db.sessionRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getSession` | `sessionToken, userId` | Row or `null` | Session by token and user |
| `getSessionByToken` | `sessionToken` | Row or `null` | Session by token only |
| `createSession` | `sessionToken, userId, deviceId, sessionId, expiresAt` | Nothing | Create a session |
| `deleteUserSessions` | `userId` | Nothing | Delete all sessions for the user |
| `deleteUserSessionsExcept` | `userId, keepSessionToken` | Nothing | Delete all sessions except one token |
