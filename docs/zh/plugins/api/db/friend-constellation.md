# friendConstellationRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

好友星座页（星盘）的读写与星盘好友判定。通过 `api.db.friendConstellationRepository` 访问。

星座页存储在 `friend_constellation_pages` 表：每个用户一行，`pages` 列是 JSON 数组，默认 10 页、每页 10 个星座节点。好友关系本身的读写见 [friendshipRepository](friendship.md)。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getFriendConstellationPage` | `userId` | 行或 `null` | 返回 `{ pages, updated_at }`；优先取 `pages` 非空的行，否则取最新一行 |
| `getConstellationFriendIds` | `userId` | 数组 | 返回星盘 / 雕像可展示的好友 ID：排除「我拉黑」「我删除」和「对方删除」，保留「对方拉黑」 |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出可展示的好友（结果转小写） |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | 双方仍为有效双向好友且都在各自星座页里出现的好友 ID |
| `replaceFriendConstellationPages` | `userId, pages` | 归一化后的页数组 | 用传入数组替换全部页，并写回数据库 |
| `addFriendToConstellation` | `userId, friendId, options = {}` | `{ pages, added, page_index, node_index }` | 把好友放进第一个空节点；好友不存在、已拉黑或已删除时不添加 |
| `reconcileFriendConstellationPages` | `userId, options = {}` | 归一化后的页数组 | 清理不再可展示的好友并修复损坏节点，不自动补位 |

## 数据结构

`pages` 数组每项的结构：

```json
[
  {
    "name": "页名",
    "friends": [
      { "friend_id": "uuid", "constellation_node_index": 0 }
    ]
  }
]
```

- 默认 10 页，每页节点索引 `0..9`。`addFriendToConstellation` 和 `reconcileFriendConstellationPages` 接受 `options.pageCount`、`options.nodesPerPage` 覆盖（最小 1）。
- `replaceFriendConstellationPages` 固定按 10 页 × 10 节点归一化：补齐页数、去重（同一 `friend_id` 只保留第一次出现，大小写不敏感）、剔除节点索引越界或重复的条目。
- 页内 `friends` 只保存 `friend_id` 与 `constellation_node_index`；`name` 不是字符串时归一化为空串。

## 各方法行为

- `getConstellationFriendIds`：查询自己方向 `blocked = 0 且 soft_deleted = 0`，且反向行 `soft_deleted = 0`（不存在反向行也算通过）；按 `created_at, friend_id` 升序去重返回。
- `getMutualConstellationFriendIds`：先筛出双向都未删除、未拉黑的好友，再要求自己星座页里有对方、对方星座页里有自己。
- `addFriendToConstellation`：要求 `friendships` 中存在 `userId → friendId` 且未拉黑、未删除；好友已在任一页时返回 `added: false`；没有空前返回 `added: false`；以上失败情况 `page_index` / `node_index` 为 `null`。
- `reconcileFriendConstellationPages`：移除所有不在 `getConstellationFriendIds` 里的条目；对被移出的有效好友（原数据里本来在页上、且仍可展示的）尝试重新找空位放回，空位不足时丢弃；没有记录时只返回归一化后的空页数组，不写库；有变化时才保存。
- 新增好友进星座页的入口是 `friendshipRepository.createFriendshipBidirectional`（原为纯软删除时）和 `friendshipRepository.restoreFriendBidirectional`，它们会调用 `addFriendToConstellation`，因此会写第一页第一个空节点。

## 示例

```js
const constellation = api.db.friendConstellationRepository;
const page = await constellation.getFriendConstellationPage(userId); // { pages, updated_at } | null
const shown = await constellation.getConstellationFriendIds(userId);    // string[]
const res = await constellation.addFriendToConstellation(userId, friendId);
if (res.added) {
  api.logger.info(`加入星座页 page=${res.page_index} node=${res.node_index}`);
}
```
