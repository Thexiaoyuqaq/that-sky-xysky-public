# friendshipRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

好友关系、好友能力、星座页和拉黑。通过 `api.db.friendshipRepository` 访问。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getFriends` | `userId` | 数组 | 返回好友列表，带用户名，`abilities` / `hints` 自动解析成数组 |
| `getFriendship` | `userId, friendId` | 行或 `null` | 返回单向好友记录 |
| `getFriendCount` | `userId` | 数字 | 好友总数，包含软删除 |
| `getActiveFriendCount` | `userId` | 数字 | 未软删除的好友数 |
| `getOnlineFriends` | `userId` | 数组 | 5 分钟内在线的好友及所在地图 |
| `isOnline` | `userId` | `boolean` | 玩家 5 分钟内是否在线 |
| `addFriend` | `userId, friendId, customName?` | 无 | 插入或更新好友记录和备注 |
| `setFriendName` | `userId, friendId, customName` | 无 | 设置好友备注 |
| `softDeleteFriend` | `userId, friendId` | 无 | 软删除好友（保留星盘星位，statue 带 `local_soft_deleted`） |
| `restoreFriend` | `userId, friendId` | 无 | 恢复好友并加回星座页 |
| `areFriends` | `userId1, userId2` | `boolean` | 双向都未删除且未拉黑才算好友 |
| `hasMutualFriendship` | `userId1, userId2` | `boolean` | 只检查双向好友记录是否存在，不检查软删除或拉黑状态 |
| `getBlockedFriends` | `userId` | 数组 | 只返回 `userId` 主动拉黑的好友，每项为 `{ blocked_user_id, created_at }` |
| `getBlockedRelationIds` | `userId` | 数组 | 返回任一方拉黑的对方 ID；双方互相拉黑时同一 ID 可能出现两次 |
| `getReverseFriendship` | `userId, friendId` | 行或 `null` | 返回对方到玩家的好友记录 |
| `getFriendedBy` | `userId` | 数组 | 返回把玩家加为好友的人 |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | 返回双方互相在星座页里的好友 ID |
| `setAbilities` | `userId, friendId, abilities = [1, 2, 9, 10, 19]` | 无 | 设置好友能力，排序后存 JSON |
| `setRelationshipLevel` | `userId, friendId, level` | 无 | 设置关系等级，最小 0 |
| `getAbilities` | `userId, friendId` | 数组 | 返回能力列表 |
| `getHints` | `userId, friendId` | 数组 | 返回这个方向尚未确认的能力小红点，不等同于已解锁能力 |
| `addAbility` | `userId, friendId, ability` | 无 | 给 `userId → friendId` 追加一个指定能力，仅为新增能力添加小红点 |
| `addAbilities` | `userId, friendId, abilities` | 无 | 给 `userId → friendId` 追加指定能力列表，仅为新增能力添加小红点 |
| `checkAbilityUnlock` | `userId, friendId, ability` | `boolean` | 是否拥有某个能力 |
| `removeAbilitiesEverywhere` | `abilityIds`（ID 数组） | 数字 | 从所有好友记录的 `abilities` 和 `hints` 中移除给定 ID，返回修改的行数，双向各算一行。没有有效 ID 时返回 `0` |
| `deleteRelationshipHint` | `userId, friendId, hintType` | 无 | 删除一个提示 |
| `getFriendIds` | `userId` | 数组 | 返回好友 ID |
| `getFriendsByIds` | `userId, playerIds` | 数组 | 按 ID 批量查好友，包含双方的拉黑和软删除状态及好友用户名 |
| `getActiveFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出自己未软删除、未拉黑的好友（ID 转小写） |
| `getMutualActiveFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出双方都未软删除、未拉黑的好友 |
| `getFriendStatuesData` | `userId, maxFriends` | 数组 | 返回好友雕像需要的关系数据；排除自己拉黑的好友，保留对方拉黑自己的记录；不查询外观 |
| `getFriendStatueRow` | `userId, friendId` | 行或 `null` | 查询单个好友的关系详情，包含双方状态，不按拉黑或软删除过滤，也不查询外观 |
| `checkExistingFriendship` | `userId, friendId` | 行或 `null` | 查询 `userId → friendId` 的记录，不查反向 |
| `createFriendshipBidirectional` | `userId, friendId, nickname1, nickname2` | 无 | 双向建立好友关系，不授予默认能力或生成小红点；已有的能力和小红点不变 |
| `softDeleteFriendBidirectional` | `userId, friendId` | 无 | 双向软删除 |
| `restoreFriendBidirectional` | `userId, friendId` | 无 | 双向恢复 |
| `getAllFriendships` | `userId` | 数组 | 返回与玩家相关且未软删除的好友关系（双向） |
| `getAllFriendships2` | `userId` | 数组 | 返回玩家自己方向且未软删除的好友关系（ID、备注） |
| `getFriendConstellationPage` | `userId` | 行或 `null` | 返回好友星座页 |
| `upsertFriendConstellationPage` | `userId, pageData` | 无 | 插入或更新星座页 |
| `replaceFriendConstellationPages` | `userId, pages` | 无 | 替换全部星座页 |
| `addFriendToConstellation` | `userId, friendId, options?` | 无 | 把好友加入星座页 |
| `removeFriendFromConstellation` | `userId, friendId, options?` | 无 | 从星座页移除好友 |
| `setHints` | `userId, friendId, hints` | 无 | 设置提示列表 |
| `setAbilitiesAndHints` | `userId, friendId, abilities, hints` | 无 | 同时设置能力和提示 |
| `getMutualFriends` | `userId` | 数组 | 返回共同好友 |
| `getFriendshipWithUsername` | `userId, friendId` | 行或 `null` | 返回好友记录和用户名 |
| `setFriendBlocked` | `userId, friendId, blocked` | `boolean` | 只修改 `userId → friendId` 的拉黑状态，关系不存在时返回 `false` |
| `isUserBlocked` | `userId, targetId` | `boolean` | `userId` 是否拉黑了 `targetId` |
| `getActiveFriendIds` | `userId` | 数组 | 返回未软删除且未拉黑的好友 ID |
| `getConstellationFriendIds` | `userId` | 数组 | 返回星盘 / 雕像可展示的好友 ID：只排除“我拉黑”的，删除与被拉黑/删除关系保留 |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出可展示的好友（小写匹配） |
| `getFriendDisplayCount` | `userId` | 数字 | 客户端显示的好友总数：排除“我拉黑”，包含已删除 |
| `getFriendGistRows` | `userId` | 数组 | 返回好友 gist 行（排除“我拉黑”，包含已删除），供 `get_all_friend_gist` 使用 |
| `getChatSuppressedRelationIds` | `userId, candidateIds` | `Set` | 返回不能互相看到聊天的用户：任一方拉黑 / 删除 / 禁聊即命中 |
| `setFriendMute` | `userId, friendId, muted` | `boolean` | 设置好友禁聊开关；关系不存在返回 `false` |
| `clearFriendshipBlockAndDeleteBidirectional` | `userId, friendId` | 无 | 双向清空拉黑和软删除标记（邀请重新加好友时使用） |
| `reconcileFriendConstellationPages` | `userId, options?` | 数组 | 清理星座页：移除已解除好友 / 拉黑的条目，修复损坏节点，不自动补位 |

## 建交与授予能力

`createFriendshipBidirectional` 不再接受第五个能力参数。只建交时，调用这一个方法即可。旧插件如果还要授予能力，应在同一事务中按方向显式调用 `addAbilities`：

```js
const friendships = api.db.friendshipRepository;
const abilityIds = [1, 2, 9, 10, 19];

await api.database.transaction(async () => {
  await friendships.createFriendshipBidirectional(userId, friendId, nicknameForFriend, nicknameForUser);
  await friendships.addAbilities(userId, friendId, abilityIds);
  await friendships.addAbilities(friendId, userId, abilityIds);
});
```

`api.db.friendshipRepository.addAbility` / `addAbilities` 不读取 `give_also`，也不会自动写入反向记录。递归展开 `give_also` 是游戏业务层 `Friend.addAbilities` 的行为，不属于插件的仓库 API。插件若要同样的行为，可用 `api.staticData.getRelationshipAbilityById(id)` 读取定义，先展开并去重，再把最终 ID 列表交给仓库。重复授予已拥有的能力，不会恢复已确认的小红点。

## 拉黑方向与在线状态

- `getFriendsByIds`、`getFriendStatuesData` 和 `getFriendStatueRow` 返回的 `blocked` 表示自己拉黑对方，`they_blocked` 表示对方拉黑自己。没有反向好友记录时，`they_blocked` 为 `null`。`local_blocked` 是客户端好友列表和雕像回包里的字段名，不是仓库字段。
- `getOnlineFriends` 是基于数据库最近活跃时间的查询，不是 `/account/get_online_friends` 的 WebSocket 在线列表。插件如果需要过滤双向拉黑，可以用 `getBlockedRelationIds` 构建一个 `Set`，再过滤查询结果。
