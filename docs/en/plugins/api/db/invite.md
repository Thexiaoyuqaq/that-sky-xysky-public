# inviteRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Invite codes. Access with `api.db.inviteRepository`. Data in `invites`.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getInvite` | `inviteCode` | Row or `null` | By `invite_code` or `display_code` |
| `createInvite` | `inviteCode, displayCode, creatorId, expiresAt` | Nothing | Create an invite (`status = 'pending'`) |
| `acceptInvite` | `inviteCode, targetId` | Number | Mark a `pending` invite with empty `target_id` as `accepted` and store the accepter; `inviteCode` matches `invite_code` exactly; returns updated rows (0 = already used or missing) |
| `getAllInvitesWithNicknames` | `userId` | Array | The user's `pending` / `accepted` invites (max 8, newest first) with `nickname` from `player_vars.invite_nickname_<invite_code>` (`null` when missing) |
| `deleteInvite` | `tokenId, userId` | Number | Delete an invite created by this user (matches `invite_code` or `display_code`); returns deleted rows; creator only |

## Fields

Full `invites` columns: `id, invite_code, display_code, creator_id, target_id, status, created_at, expires_at`.

- `invite_code` is the client's `token_id`; `display_code` is the display code.
- The invite nickname lives in `player_vars` under `invite_nickname_<token>`; on accept it becomes the inviter's nickname for the friend.

## Example

```js
const invite = await api.db.inviteRepository.getInvite(tokenId);
if (invite && invite.status === 'pending') {
  const updated = await api.db.inviteRepository.acceptInvite(invite.invite_code, acceptorId);
}
```
