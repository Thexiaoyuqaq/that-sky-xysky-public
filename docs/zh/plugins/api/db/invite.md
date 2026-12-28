# inviteRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

邀请码。通过 `api.db.inviteRepository` 访问。数据在 `invites` 表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getInvite` | `inviteCode` | 行或 `null` | 按 `invite_code` 或 `display_code` 查询 |
| `createInvite` | `inviteCode, displayCode, creatorId, expiresAt` | 无 | 创建邀请码（`status = 'pending'`） |
| `acceptInvite` | `inviteCode, targetId` | 数字 | 把 `pending` 且 `target_id` 为空的邀请置为 `accepted` 并写入接受者；`inviteCode` 按 `invite_code` 精确匹配；返回更新行数（0 表示已被用掉或不存在） |
| `getAllInvitesWithNicknames` | `userId` | 数组 | 返回该用户创建且 `pending` / `accepted` 的邀请（最多 8 条，按创建倒序），附带 `nickname`（来自 `player_vars.invite_nickname_<invite_code>`，没有为 `null`） |
| `deleteInvite` | `tokenId, userId` | 数字 | 删除该用户创建的邀请（按 `invite_code` 或 `display_code` 匹配），返回删除行数；只有创建者能删 |

## 字段说明

`invites` 整行列：`id, invite_code, display_code, creator_id, target_id, status, created_at, expires_at`。

- `invite_code` 是客户端 `token_id`，`display_code` 是展示码。
- 邀请昵称存在 `player_vars` 的 `invite_nickname_<token>` 键下；接受时它成为邀请人视角的好友备注。

## 示例

```js
const invite = await api.db.inviteRepository.getInvite(tokenId);
if (invite && invite.status === 'pending') {
  const updated = await api.db.inviteRepository.acceptInvite(invite.invite_code, acceptorId);
}
```
