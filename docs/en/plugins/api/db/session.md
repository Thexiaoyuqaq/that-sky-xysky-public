# sessionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Login sessions. Access with `api.db.sessionRepository`. Data in `sessions`.

> Only the **SHA-256 digest** of a session token is stored in `session_token`; callers pass the raw token and the repository hashes it.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getSession` | `sessionToken, userId` | Row or `null` | Look up by token and user; skips expired rows (`expires_at` null or greater than now) |
| `getSessionByToken` | `sessionToken` | Row or `null` | Look up by token only (also skips expired) |
| `createSession` | `sessionToken, userId, deviceId, sessionId, expiresAt` | Nothing | Insert a session (insert-ignore); `session_token` stores the digest |
| `deleteUserSessions` | `userId` | Nothing | Delete all sessions of the user |
| `deleteUserSessionsExcept` | `userId, keepSessionToken` | Nothing | Delete all sessions except the given token |

## Fields

Full `sessions` columns: `id, session_token, user_id, device_id, session_id, created_at, expires_at`. `expires_at` is Unix seconds; `NULL` never expires.

## Example

```js
const session = await api.db.sessionRepository.getSessionByToken(rawToken);
if (session) {
  await api.db.sessionRepository.deleteUserSessionsExcept(session.user_id, rawToken);
}
```
