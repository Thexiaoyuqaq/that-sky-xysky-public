# friendConstellationRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

好友星座页（星盘）的读写与星盘好友判定。通过 `api.db.friendConstellationRepository` 访问。

星座页存储在 `friend_constellation_pages` 表：每个用户一行，`pages` 列是 JSON 数组，默认 10 页、每页 10 个星座节点。好友关系本身的读写见 [friendshipRepository](friendship.md)。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getFriendConstellationPage` | `userId` | 行或 `null` | 返回 `{ pages, updated_at }`；优先取 `pages` 非空的行，否则取最新一行 |
| `getConstellationFriendIds` | `userId` | 数组 | 星盘可展示的好友 ID：只排除「我拉黑」和「我软删除」，保留「对方删除」和「对方拉黑」 |
| `getConstellationFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出星盘可展示的好友（排除「我拉黑」「我软删除」，结果转小写） |
| `getConstellationStorableFriendIdsAmong` | `userId, playerIds` | `Set` | 在给定 ID 里筛出仍可写入星盘页的好友（只要求好友关系行存在；拉黑/软删除仍保留位置，结果转小写） |
| `filterConstellationPagesForDisplay` | `pages, displayableIds` | 页数组 | 把星盘页按可展示 ID 过滤后输出给客户端（不写库）；拉黑 / 我删除的不显示 |
| `getMutualConstellationFriendIds` | `userId, friendIds` | `Set` | 双方仍为有效双向好友（均未删除、未拉黑）且都在各自星座页里出现的好友 ID |
| `replaceFriendConstellationPages` | `userId, pages, { preserveHidden = false } = {}` | 归一化后的存储页数组 | 替换并保存布局；`preserveHidden: true` 时保留已存储的拉黑／软删除星位。原位置被占用时改放空位，满盘时没有空位的条目不会保存 |
| `addFriendToConstellation` | `userId, friendId, options = {}` | `{ pages, added, page_index, node_index }` | 把好友放进第一个空节点；好友不存在或已被我拉黑时不添加（已删除的好友允许放回） |
| `reconcileFriendConstellationPages` | `userId, options = {}` | 归一化后的页数组 | 只清理已不存在好友关系行的条目并修复损坏节点；拉黑/软删除的好友保留原节点，不自动补位 |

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

- `getConstellationFriendIds`：查询自己方向 `blocked = 0 且 soft_deleted = 0` 的行；按 `created_at, friend_id` 升序去重返回。
- `getConstellationStorableFriendIdsAmong` 只检查关系行是否存在。`update_friend_constellation_pages` 用它校验提交的 ID，并在保存时启用 `preserveHidden`，保留客户端未提交的隐藏星位。
- `filterConstellationPagesForDisplay`：按传入的可展示 ID 集合过滤每页的 `friends`，空页输出为 `{}`，不修改数据库；`get_friend_statues` 用它输出 `constellation_friend_pages`。
- `getMutualConstellationFriendIds`：先筛出双向都未删除、未拉黑的好友，再要求自己星座页里有对方、对方星座页里有自己。
- `addFriendToConstellation`：要求 `friendships` 中存在 `userId → friendId` 且未被拉黑（`soft_deleted` 不影响）；好友已在任一页时返回 `added: false`；没有空位时返回 `added: false`；以上失败情况 `page_index` / `node_index` 为 `null`。
- `reconcileFriendConstellationPages`：只移除已不存在好友关系行的条目；被拉黑或我软删除的好友保留在原节点（输出时由 `filterConstellationPagesForDisplay` 过滤），取消拉黑或恢复后自动回到原节点；没有记录时只返回归一化后的空页数组，不写库；有变化时才保存。
- 官服行为：拉黑或软删除好友时，`get_friend_statues` 的 `set_friend_statues` 和 `constellation_friend_pages` 都不再包含该好友；取消拉黑或恢复后回到原星座节点；`set_friend_statues` 先按星座页节点顺序排列，未上星盘的好友排在后面。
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
