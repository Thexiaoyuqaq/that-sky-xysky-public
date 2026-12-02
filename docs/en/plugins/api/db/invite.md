# inviteRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Invite codes. Access with `api.db.inviteRepository`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getInvite` | `inviteCode` | Row or `null` | Query by invite code |
| `createInvite` | `inviteCode, displayCode, creatorId, expiresAt` | Nothing | Create an invite |
| `acceptInvite` | `inviteCode, targetId` | Nothing | Record the accepter |
| `getAllInvitesWithNicknames` | `userId` | Array | Invites created by the user, with nicknames |
| `deleteInvite` | `tokenId, userId` | Nothing | Delete an invite owned by the user |
