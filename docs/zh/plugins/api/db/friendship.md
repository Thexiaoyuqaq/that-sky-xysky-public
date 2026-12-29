# friendshipRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

好友关系的双向记录、拉黑、禁聊、软删除、能力与提示点。通过 `api.db.friendshipRepository` 访问。

星座页（星盘）的操作已拆到 [friendConstellationRepository](friend-constellation.md)。

## 关系模型

`friendships` 表每位用户对每位好友**各存一行**：`(user_id, friend_id)` 为主键，`user_id` 是记录所有者，`friend_id` 是对方。所有「设置类」方法默认只改 `userId → friendId` 这一个方向，除非方法名带 `Bidirectional`。

行字段（`selectAll` / 查询结果）：

| 列 | 说明 |
| --- | --- |
| `user_id, friend_id` | 关系主键 |
| `custom_name` | 自己给对方设置的备注 |
| `relationship_level` | 关系等级，整数，最小 0 |
| `created_at` | 建立时间（Unix 秒） |
| `abilities` | 已解锁能力 ID 的 JSON 数组字符串；解析失败时按 `[1, 2, 9, 10, 19]` 处理 |
| `hints` | 待确认红点 ID 的 JSON 数组字符串 |
| `given / recvd` | 是否已赠送 / 收到过心火 |
| `soft_deleted` | 是否软删除（0/1） |
| `blocked` | 是否被我拉黑（0/1） |
| `mute` | 是否被禁聊（0/1） |

带反向状态的查询（`getFriends`、`getFriendsByIds`、`getFriendStatuesData`、`getFriendStatueRow`）还会附带：

| 列 | 说明 |
| --- | --- |
| `they_soft_deleted` | 对方是否把我软删除（反向行不存在时为 `null`） |
| `they_blocked` | 对方是否拉黑我（反向行不存在时为 `null`） |
| `username` | 对方在 `users` 表的用户名 |
| `player_badge_type` | 对方的徽章类型 |

## 查询方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getFriends` | `userId` | 数组 | 我方向全部好友行（含已删除、已拉黑），带反向状态与用户名；按 `created_at, friend_id` 升序、按 `friend_id` 去重 |
| `getFriendsByIds` | `userId, playerIds` | 数组 | 只取给定 ID，任一方向软删除都排除；拉黑的关系仍可返回，通过 `blocked` / `they_blocked` 区分方向；`playerIds` 为空时返回 `[]` |
| `getFriendStatuesData` | `userId, maxFriends` | 数组 | 雕像用：只保留我方向 `blocked = 0 且 soft_deleted = 0`（拉黑或我软删除的好友都不返回）；对方删除/拉黑我的记录仍返回（`they_*` 可见）；默认上限 150（最大 150），不查外观 |
| `getFriendStatueRow` | `userId, friendId` | 行或 `null` | 单个好友的关系行，带反向状态；我拉黑或软删除时返回 `null`，对方拉黑或软删除时仍可查询 |
| `getFriendship` | `userId, friendId` | 行或 `null` | 我方向的原始整行，`abilities` / `hints` 已解析为数组 |
| `getReverseFriendship` | `userId, friendId` | 行或 `null` | 对方方向的行，等价于 `getFriendship(friendId, userId)` |
| `getFriendshipWithUsername` | `userId, friendId` | 行或 `null` | 我方向未软删除的行，附带 `username`（关联 `user_id` 对应的 `users` 行） |
| `getMutualFriends` | `userId` | 数组 | 有效双向好友：双方都未软删除，我方向未拉黑；字段为 `user_id, username, steam_id, custom_name, created_at` |
| `getFriendGistRows` | `userId` | 数组 | 好友简表：只排除「我拉黑」，**包含已删除**；字段 `friend_id, custom_name, mute, blocked, soft_deleted` |
| `getFriendDisplayCount` | `userId` | 数字 | 客户端显示的好友数：我方向 `blocked = 0 且 soft_deleted = 0` 的行数 |
| `getFriendedBy` | `userId` | 数组 | 把我加为好友且双方都未拉黑、对方未软删除的人；字段 `user_id, custom_name, username` |
| `getBlockedFriends` | `userId` | 数组 | 我主动拉黑的列表，元素 `{ blocked_user_id, created_at }`，按 `created_at` 升序 |
| `getAllFriendships` | `userId` | 数组 | 我方向未软删除的行，字段 `user_id, friend_id, custom_name, soft_deleted, blocked` |

旧文档里的 `getFriendCount`、`getActiveFriendCount`、`getOnlineFriends`、`getFriendIds`、`getActiveFriendIds`、`getActiveFriendIdsAmong`、`addFriend`、`softDeleteFriend`、`restoreFriend`、`getBlockedRelationIds`、`checkExistingFriendship`、`getAllFriendships2`、`isUserBlocked`、`setAbilities`、`addAbility` 均已删除；在线好友请用 `api.ws.getOnlineUserIds()` 结合好友列表过滤，好友数量用 `getFriendDisplayCount`。

## 判定方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `areFriends` | `userId1, userId2` | `boolean` | 双向行都存在且都 `soft_deleted = 0、blocked = 0` |
| `hasMutualFriendship` | `userId1, userId2` | `boolean` | 双向行是否存在，不看拉黑和删除 |
| `isOnline` | `userId` | `boolean` | `player_status.is_online = 1` 且 `last_seen` 在 5 分钟内 |
| `getMutualActiveFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出双向都未删除、未拉黑的好友（返回原始大小写的字符串 Set） |
| `getChatSuppressedRelationIds` | `userId, candidateIds` | `Set` | 在候选 ID 中筛出与 `userId` 不能互看聊天的对象：任一方向 `blocked / soft_deleted / mute` 为 1 即命中；不含 `userId` 自身；返回值为去掉 `:hash` 后缀的小写 ID |
| `isChatSuppressed` | `userId, otherId` | `boolean` | 单人版：`userId` 与 `otherId` 之间是否存在任一方向的拉黑 / 软删除 / 禁聊 |
| `checkAbilityUnlock` | `userId, friendId, ability` | `boolean` | 我在这个好友上是否拥有某能力；`ability` 需与存储的数字类型一致（传数字） |
| `getAbilities` | `userId, friendId` | 数组 | 我方向已解锁能力 ID 数组，缺行或解析失败返回 `[]` |
| `getHints` | `userId, friendId` | 数组 | 我方向待确认的能力红点 ID 数组（与已解锁能力不是一回事） |

## 写入方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `setFriendName` | `userId, friendId, customName` | 无 | 设置好友备注；行不存在时自动新建 |
| `setFriendBlocked` | `userId, friendId, blocked` | `boolean` | 只改我方向的拉黑标记；行不存在返回 `false` |
| `setFriendMute` | `userId, friendId, muted` | `boolean` | 只改我方向的禁聊标记；行不存在返回 `false` |
| `setFriendSoftDeleted` | `userId, friendId, deleted` | `boolean` | 只改我方向的软删除标记；行不存在返回 `false` |
| `setRelationshipLevel` | `userId, friendId, level` | 无 | 设置关系等级，负数或非法值按 0；行不存在时自动新建 |
| `deleteRelationshipHint` | `userId, friendId, hintType` | 无 | 从 `hints` 中移除一个 ID |
| `addAbilities` | `userId, friendId, abilities` | 无 | 追加上能力 ID（转成整数、去重、升序排序），新增能力同时追加到 `hints`；已有的能力不会恢复红点；行不存在时自动新建 |
| `setAbilitiesAndHints` | `userId, friendId, abilities, hints` | 无 | 同时覆盖设置两个数组（原样 `JSON.stringify`，不排序/不去重） |
| `setHints` | `userId, friendId, hints` | 无 | 覆盖设置红点数组 |
| `removeAbilitiesEverywhere` | `abilityIds` | 数字 | 从**所有**好友行的 `abilities` 和 `hints` 中移除给定 ID（`abilityIds` 为 ID 数组），返回修改的行数（双向各算一行）；没有有效 ID 返回 `0` |
| `createFriendshipBidirectional` | `userId, friendId, nickname1, nickname2` | 无 | 双向建立好友：双方 `given = recvd = 1`、`relationship_level = 1`、`soft_deleted = 0`；新行 `blocked = 0`。已存在的行只更新 `custom_name` 与 `soft_deleted`（保留原有能力、红点、拉黑等字段）。`nickname1` 是 `userId` 给 `friendId` 的备注，`nickname2` 反向；若已有 `custom_name` 则保留旧备注。若原行是「仅软删除」（`soft_deleted = 1 且 blocked != 1`），会调用星座仓库把对方加回星座页 |
| `softDeleteFriendBidirectional` | `userId, friendId` | 无 | 双向 `soft_deleted = 1`；行不存在时新建 |
| `restoreFriendBidirectional` | `userId, friendId` | 无 | 双向 `soft_deleted = 0`，并把双方加回各自的星座页 |
| `clearFriendshipBlockAndDeleteBidirectional` | `userId, friendId` | 无 | 双向 `blocked = 0、soft_deleted = 0`（只更新已有行，不新建） |

`addAbility` / `setAbilities` 已删除：单个能力用 `addAbilities(userId, friendId, [ability])`，覆盖设置用 `setAbilitiesAndHints` 或先读后写。

## 建交与授予能力

`createFriendshipBidirectional` 不再接受能力参数，也不会自动写入反向记录。需要同时授予能力时，在同一事务里按方向显式调用 `addAbilities`：

```js
const friendships = api.db.friendshipRepository;
const abilityIds = [1, 2, 9, 10, 19];

await api.database.transaction(async () => {
  await friendships.createFriendshipBidirectional(userId, friendId, nicknameForFriend, nicknameForUser);
  await friendships.addAbilities(userId, friendId, abilityIds);
  await friendships.addAbilities(friendId, userId, abilityIds);
});
```

`addAbilities` 不读取 `give_also`，也不会自动展开关联能力；插件若要相同行为，可用 `api.staticData.getRelationshipAbilityById(id)` 读取定义自行展开去重后再传入。重复授予已有能力不会恢复已确认的红点。

## 拉黑方向与删除语义

- 查询行里的 `blocked` 永远是「我拉黑对方」，`they_blocked` 是「对方拉黑我」；`soft_deleted` / `they_soft_deleted` 同理，反向行不存在时 `they_*` 为 `null`。
- `local_blocked` / `local_soft_deleted` 是客户端回包字段名，不是仓库字段。
- 好友列表的展示范围：`getFriendGistRows` 只排除「我拉黑」、保留已删除；`getFriendStatuesData` 排除「我拉黑」与「我删除」；`getFriendDisplayCount` 两者都排除。
- 软删除保留星盘星位；`createFriendshipBidirectional` / `restoreFriendBidirectional` 会在合适时把好友放回星座页，详见 [friendConstellationRepository](friend-constellation.md)。

## 示例

```js
const friends = api.db.friendshipRepository;
const list = await friends.getFriendStatuesData(userId, 150); // 雕像用有效好友
const blocked = await friends.getBlockedFriends(userId);
const ok = await friends.setFriendMute(userId, friendId, true);
const abilities = await friends.getAbilities(userId, friendId);
```
