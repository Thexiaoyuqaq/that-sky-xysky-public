# staticData

[插件](../README.md) › [API](README.md) › staticData

`api.staticData` 用来读游戏静态数据，也就是仓库 `data/` 目录下的那些 JSON 和 Lua 文件。改商店价格、查任务定义、取物品信息都用它。

数据在第一次读取后进内存缓存，之后再读不会碰磁盘。自己用 `writeDataFile` 写入时会同步更新缓存。

## 这一页怎么读

staticData 的方法分四层，从上往下越来越底层。**日常写插件只用第一、二层。**

```text
第一层  按名字取整份文件        getShop()、getQuestDefs()、getvars() ...
第二层  按 ID / 名字取单条定义  getItemById(id)、getBuffDefByName(name) ...
第三层  通用文件读写            loadDataFile()、writeDataFile() ...
第四层  底层类和实例            store、StaticDataCache、StaticDataIndexes ...
```

- 第一、二层是同步的，直接拿返回值，不用 `await`。
- 第三层 `loadDataFile` / `loadClientDataFile` / `loadClientTextFile` 是异步的，要 `await`；写文件也是异步。
- 第四层一般用不到，放在页面最后。

---

## 第一层：按名字取整份文件

返回的是整个文件解析后的内容。文件不存在返回 `null`。

### 取服务端数据（`data/server/`）

| 方法 | 读的文件 | 内容 |
| --- | --- | --- |
| `getShop()` | `shop.json` | 主商店货架 |
| `getGenericShops()` | `generic_shops.json` | 通用商店 |
| `getQuestDefs()` | `quest_defs.json` | 任务定义 |
| `getBuffDefs()` | `buff_defs.json` | Buff 定义 |
| `getConsumableDefs()` | `consumable_defs.json` | 消耗品定义 |
| `getCurrencyDefs()` | `currency_defs.json` | 货币定义 |
| `getEventCurrencyDefs()` | `event_currency_defs.json` | 活动货币 |
| `getTrustActivityDefs()` | `trust_activity_defs.json` | 信任活动 |
| `getTrustGroupDefs()` | `trust_group_defs.json` | 信任分组 |
| `getTrustTierDefs()` | `trust_tier_defs.json` | 信任等级 |
| `getRelationshipAbilities()` | `relationship_abilities.json` | 好友互动能力 |
| `getMapDefs()` | `map_defs.json` | 地图定义 |
| `getVideoDefs()` | `video_defs.json` | 视频定义 |
| `getRadianceSpawnDefs()` | `radiance_spawn_defs.json` | 光芒刷新 |
| `getStarTagDefs()` | `star_tag_defs.json` | 星标 |
| `getMotd()` | `motd.json` | 登录公告 |
| `getIapList()` | `iap_list.json` | 内购列表 |
| `getProductInfo()` | `product_info.json` | 商品信息 |
| `getvars()` | `vars.json` | 全局参数，比如锻造消耗 |
| `getDeviceCapabilities()` | `device_capabilities.json` | 设备能力 |
| `getLatestBuildVersion()` | `build_version.json` | 客户端版本、维护模式 |
| `getPenpalNicknames()` | `penpal_nicknames.json` | 笔友昵称 |
| `getPickupDefinitions()` | `pickup_definitions.json` | 拾取物定义 |
| `getPickupEmitters()` | `pickup_emitters.generated.json` | 从关卡资源生成的发射器基线 |
| `getPickupEmittersOfficial()` | `pickup_emitters.official.json` | 从官服响应提取的发射器配置 |
| `getPickupEmitterOverrides()` | `pickup_emitter_overrides.json` | 人工覆盖的发射器配置 |
| `getVoteGroups()` | `vote_groups.json` | 投票分组 |
| `getSeasons()` | `seasons.json` | 当前赛季 `current` 和上一赛季 `last` 的 ID |
| `getRewardRotationDefs()` | `reward_rotation_defs.json` | 奖励轮换 |

三个发射器读取方法各自返回原文件，不返回服务端合并后的配置。覆盖顺序和更新步骤见[静态内容](../../content.md#拾取物与发射器)。`getIapList()` 同样只读静态文件，不计算当前玩家已拥有的商品。

另外 `getSpiritShops(num)` 按先祖编号取 `data/server/spirit_shops/<num>.json`，目前编号是 `0`、`1000`、`2000`。

### 取客户端数据（`data/clients/`）

| 方法 | 读的文件 | 内容 |
| --- | --- | --- |
| `getDailyQuestDefs()` | `DailyQuestDefs.json` | 每日任务定义 |
| `getItem()` | `all_items.json` | 全部物品 |
| `getWorldQuestDefs()` | `WorldQuestDefs.json` | 世界任务定义 |
| `getCollectibleDefs()` | `CollectibleDefs.json` | 收集品定义 |
| `getLevelSelectLua()` | `LevelSelect.lua` | 关卡选择（Lua 文本） |
| `getAllLevelListLua()` | `AllLevelList.lua` | 全部关卡（Lua 文本） |

### 示例

```js
// 取全部货币定义
const currencies = api.staticData.getCurrencyDefs();

// 取主商店
const shop = api.staticData.getShop();

// 取某个先祖的商店文件
const shop0 = api.staticData.getSpiritShops(0);
```

## 第二层：按 ID 或名字取单条定义

比第一层方便的地方是不用自己遍历数组。内部走索引，同一份数据反复查也不慢。查不到返回 `null`。

这些方法都是同步的，会先确保对应文件和索引已加载。

### 物品

| 方法 | 参数 | 按 | 说明 |
| --- | --- | --- | --- |
| `getItemById(id)` | 物品 ID | ID | |
| `getItemByName(name)` | 物品名 | `name` 或 `nm` | 两个字段都会匹配 |
| `getItemByTypeAndName(type, name)` | 类型 + 名字 | 组合键 | 大小写不敏感，格式 `type:name` |

### Buff / 消耗品 / 通用商店

| 方法 | 参数 | 按 |
| --- | --- | --- |
| `getBuffDefById(id)` / `getBuffDefByName(name)` | ID / 名字 | `buff_defs.json` |
| `getConsumableDefById(id)` / `getConsumableDefByName(name)` | ID / 名字 | `consumable_defs.json` |
| `getGenericShopDefById(id)` / `getGenericShopDefByName(name)` | ID / 名字 | `generic_shops.json` |

### 任务 / 收集品 / 关卡

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `getWorldQuestDef(id)` | 任务 ID | 世界任务定义，同步 |
| `loadWorldQuestDef(id)` | 任务 ID | 同上，但要 `await` |
| `getCollectibleDefByName(name)` | 收集品名 | 收集品定义 |
| `getLevelName(levelName)` | 关卡名 | 关卡是否存在，存在返回名字本身 |
| `getArcLevelNameById(levelId)` | 关卡 ID | ID 转名字 |
| `getArcLevelIndexById(levelId)` | 关卡 ID | ID 转序号 |
| `getAllLevelList()` | — | 全部关卡名数组 |

### 信任 / 好友能力 / 先祖商店

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `getTrustActivityDef(name)` | 活动名 | 信任活动定义 |
| `getTrustGroupDef(group)` | 组名 | 信任分组定义 |
| `getRelationshipAbilityById(id)` | 能力 ID | 好友互动能力 |
| `getRelationshipAbilityByAbility(ability)` | 能力值 | 同上，按 ability 字段查 |
| `getSpiritShopItem(unlockName, unlockId?)` | 物品名 / ID | 从全部先祖商店里找一件商品；先按名字找，找不到再按 ID |

### 示例

```js
// 按名字取物品
const item = api.staticData.getItemByName('dayhub_body');

// 按名字取 Buff
const buff = api.staticData.getBuffDefByName('some-buff');

// 在全部先祖商店里找一件商品
const spiritItem = api.staticData.getSpiritShopItem('dayhub_body');
```

## 第三层：通用文件读写

前两层没覆盖到的文件，用这几个方法直接读写。**都是异步的，要 `await`。**

| 方法 | 说明 |
| --- | --- |
| `await loadDataFile(filename, subDir?)` | 读 `data/server/` 下的 JSON |
| `await writeDataFile(filename, data, subDir?)` | 写 JSON 到 `data/server/`，自动建目录，写完更新缓存 |
| `await loadClientDataFile(filename)` | 读 `data/clients/` 下的 JSON |
| `await loadClientTextFile(filename)` | 读 `data/clients/` 下的文本 |
| `await loadLangStrings(lang)` | 读语言文件，`tgc` 和 `163` 两套合并，默认 `zh_cn` |
| `await preloadAllData()` | 把上面所有文件全部加载进缓存 |
| `clearCache()` | 清空全部静态数据缓存 |
| `clearCacheByFile(filename)` | 清空某个文件的缓存（写完外部修改的文件后用） |

### 示例

```js
// 读一个第一层没暴露的文件
const data = await api.staticData.loadDataFile('motd.json');

// 改商店价格并保存
const shop = api.staticData.getShop();
shop.get_shop[0][0].unlock_cost = 99;
await api.staticData.writeDataFile('shop.json', shop);

// 读了服务器上被别人改过的文件，清缓存重读
api.staticData.clearCacheByFile('shop.json');
const fresh = await api.staticData.loadDataFile('shop.json');
```

`writeDataFile` 写完会同步更新缓存，不用再手动清。

## 第四层：底层对象

一般用不到。前三层满足不了、需要直接操作缓存或索引时再看。

`api.staticData` 上还挂着这些：

| 属性 | 是什么 |
| --- | --- |
| `store` | `StaticDataStore` 实例，第一、二、三层的方法都在它上面 |
| `StaticDataPaths` | 路径计算类 |
| `StaticDataCache` | 内存缓存类 |
| `StaticDataFileIO` | 文件读写类 |
| `StaticDataIndexes` | 索引维护类 |
| `StaticDataStore` | 数据仓库类本身 |

### store

`api.staticData.store` 是 `StaticDataStore` 的实例。第一、二、三层的方法它都有，另加几个同步/异步成对的原始方法：

| 方法 | 说明 |
| --- | --- |
| `getServerJsonSync(filename, subDir?)` / `getServerJson(...)` | 同步 / 异步读服务端 JSON |
| `getClientJsonSync(filename)` / `getClientJson(filename)` | 同步 / 异步读客户端 JSON |
| `getClientTextSync(filename)` / `getClientText(filename)` | 同步 / 异步读客户端文本 |

```js
const shop = api.staticData.store.getShop();
```

### StaticDataPaths

算文件路径，不碰磁盘。

| 成员 | 说明 |
| --- | --- |
| `new StaticDataPaths(dataDir?)` | 默认指向运行时的 `data/` 目录 |
| `dataDir` / `serverDir` / `clientsDir` | 数据根目录及两个子目录 |
| `serverFile(filename, subDir = '')` | 服务端文件的完整路径 |
| `clientFile(filename)` | 客户端文件的完整路径 |
| `langFile(provider, lang)` | 语言文件完整路径 |

### StaticDataCache

| 成员 | 说明 |
| --- | --- |
| `new StaticDataCache()` | |
| `data` / `lang` | 两个 `Map` |
| `has(key)` / `get(key)` / `set(key, value)` / `delete(key)` | 普通缓存操作，`set` 返回写入的值 |
| `clear()` | 清空两个 Map |
| `hasLang(lang)` / `getLang(lang)` / `setLang(lang, value)` | 语言缓存操作 |

### StaticDataFileIO

| 方法 | 说明 |
| --- | --- |
| `readJsonSync(filePath, label)` | 同步读 JSON，失败记日志返回 `null` |
| `readTextSync(filePath, label)` | 同步读文本，同上 |
| `readJson(filePath, label)` | 异步版 |
| `readText(filePath, label)` | 异步版 |
| `writeJson(filePath, data)` | 异步写 JSON，自动建目录，2 空格缩进 |

`label` 只出现在错误日志里，方便定位是哪个文件读失败了。

### StaticDataIndexes

维护「ID → 定义」的索引。第二层的方法就是靠它加速的。

| 成员 | 说明 |
| --- | --- |
| `new StaticDataIndexes(cache)` | 要传 `StaticDataCache` |
| `indexes` | 索引 `Map` |
| `get(indexName)` / `getItem(indexName, key)` | 取整个索引 / 取一项，没有返回 `null` |
| `clear()` / `clearForCacheKey(cacheKey)` | 清全部 / 清一个文件的索引 |
| `rebuild(cacheKey, data)` | 按文件重建索引 |
| `rebuildSpiritShopIndexes()` | 重建先祖商店索引 |
| `rebuildAllLevelListIndexes(content)` | 重建关卡列表索引 |
| `rebuildLevelSelectIndexes(content)` | 重建关卡选择索引 |
| `getIndexedArray(data, pathParts)` | 按路径取数组，取不到返回 `[]` |

## 常见问题

**读到的数据是缓存还是实时的？**

是缓存。第一次读之后，改磁盘上的文件不会反映到返回值。手动改过文件就 `clearCacheByFile(filename)` 再读。

**我用 `writeDataFile` 写了，还要清缓存吗？**

不用，它写完会同步更新缓存。

**改完静态数据要重启吗？**

建议重启。清理静态文件缓存只影响后续文件读取，不保证模块的运行时缓存也已重建（例如合并后的发射器目录）。
