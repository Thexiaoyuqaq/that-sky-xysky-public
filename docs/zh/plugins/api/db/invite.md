# inviteRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

邀请码。通过 `api.db.inviteRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getInvite` | `inviteCode` | 行或 `null` | 按邀请码查询 |
| `createInvite` | `inviteCode, displayCode, creatorId, expiresAt` | 无 | 创建邀请码 |
| `acceptInvite` | `inviteCode, targetId` | 无 | 记录接受者 |
| `getAllInvitesWithNicknames` | `userId` | 数组 | 返回该用户创建的邀请和昵称 |
| `deleteInvite` | `tokenId, userId` | 无 | 删除该用户的邀请 |
