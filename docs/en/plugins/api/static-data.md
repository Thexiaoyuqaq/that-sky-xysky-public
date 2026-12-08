# staticData

[Plugins](../README.md) › [API](README.md) › staticData

`api.staticData` reads the game's static data: the JSON and Lua files under `data/`. Use it for shop prices, quest definitions, item lookups and similar.

Data is cached in memory after the first read; later reads do not touch the disk. `writeDataFile` updates the cache when it writes.

## How this page is organized

The methods come in four layers, getting more low-level as you go down. **Day-to-day plugin code only needs layers 1 and 2.**

```text
Layer 1  Whole files by name          getShop(), getQuestDefs(), getvars() ...
Layer 2  One definition by ID / name  getItemById(id), getBuffDefByName(name) ...
Layer 3  Generic file access          loadDataFile(), writeDataFile() ...
Layer 4  Low-level classes            store, StaticDataCache, StaticDataIndexes ...
```

- Layers 1 and 2 are synchronous. Use the return value directly, no `await`.
- In layer 3, `loadDataFile` / `loadClientDataFile` / `loadClientTextFile` are async and need `await`; so do the writes.
- Layer 4 is rarely needed and is at the bottom of the page.

---

## Layer 1: whole files by name

Returns the parsed file contents. A missing file returns `null`.

### Server data (`data/server/`)

| Method | File | Contents |
| --- | --- | --- |
| `getShop()` | `shop.json` | Main shop shelves |
| `getGenericShops()` | `generic_shops.json` | Generic shops |
| `getQuestDefs()` | `quest_defs.json` | Quest definitions |
| `getBuffDefs()` | `buff_defs.json` | Buff definitions |
| `getConsumableDefs()` | `consumable_defs.json` | Consumable definitions |
| `getCurrencyDefs()` | `currency_defs.json` | Currency definitions |
| `getEventCurrencyDefs()` | `event_currency_defs.json` | Event currencies |
| `getTrustActivityDefs()` | `trust_activity_defs.json` | Trust activities |
| `getTrustGroupDefs()` | `trust_group_defs.json` | Trust groups |
| `getTrustTierDefs()` | `trust_tier_defs.json` | Trust tiers |
| `getRelationshipAbilities()` | `relationship_abilities.json` | Friend interaction abilities |
| `getMapDefs()` | `map_defs.json` | Map definitions |
| `getVideoDefs()` | `video_defs.json` | Video definitions |
| `getRadianceSpawnDefs()` | `radiance_spawn_defs.json` | Radiance spawns |
| `getStarTagDefs()` | `star_tag_defs.json` | Star tags |
| `getMotd()` | `motd.json` | Login message |
| `getIapList()` | `iap_list.json` | In-app purchase list |
| `getProductInfo()` | `product_info.json` | Product info |
| `getvars()` | `vars.json` | Global tunables, such as forge cost |
| `getDeviceCapabilities()` | `device_capabilities.json` | Device capabilities |
| `getLatestBuildVersion()` | `build_version.json` | Client version, maintenance mode |
| `getPenpalNicknames()` | `penpal_nicknames.json` | Pen pal nicknames |
| `getPickupDefinitions()` | `pickup_definitions.json` | Pickup definitions |
| `getPickupEmitters()` | `pickup_emitters.generated.json` | Emitter baseline generated from level assets |
| `getPickupEmittersOfficial()` | `pickup_emitters.official.json` | Emitter settings extracted from live server responses |
| `getPickupEmitterOverrides()` | `pickup_emitter_overrides.json` | Manual emitter overrides |
| `getVoteGroups()` | `vote_groups.json` | Vote groups |
| `getSeasons()` | `seasons.json` | Current (`current`) and previous (`last`) season IDs |
| `getRewardRotationDefs()` | `reward_rotation_defs.json` | Reward rotations |

Each emitter getter returns its own file, not the server's merged configuration. See [Static content](../../content.md#pickups-and-emitters) for precedence and update instructions. `getIapList()` also reads only the static file; it does not calculate which products the current player owns.

`getSpiritShops(num)` additionally reads `data/server/spirit_shops/<num>.json`. The current IDs are `0`, `1000` and `2000`.

### Client data (`data/clients/`)

| Method | File | Contents |
| --- | --- | --- |
| `getDailyQuestDefs()` | `DailyQuestDefs.json` | Daily quest definitions |
| `getItem()` | `all_items.json` | All items |
| `getWorldQuestDefs()` | `WorldQuestDefs.json` | World quest definitions |
| `getCollectibleDefs()` | `CollectibleDefs.json` | Collectible definitions |
| `getLevelSelectLua()` | `LevelSelect.lua` | Level select (Lua text) |
| `getAllLevelListLua()` | `AllLevelList.lua` | All levels (Lua text) |

### Example

```js
// All currency definitions
const currencies = api.staticData.getCurrencyDefs();

// The main shop
const shop = api.staticData.getShop();

// One spirit's shop file
const shop0 = api.staticData.getSpiritShops(0);
```

## Layer 2: one definition by ID or name

Convenience over layer 1: no manual array scanning. Lookups go through an index, so repeated queries are cheap. Missing entries return `null`.

These methods are synchronous and load the underlying file and index on demand.

### Items

| Method | Parameters | Matches | Notes |
| --- | --- | --- | --- |
| `getItemById(id)` | Item ID | ID | |
| `getItemByName(name)` | Item name | `name` or `nm` | Both fields are matched |
| `getItemByTypeAndName(type, name)` | Type + name | Combined key | Case-insensitive, format `type:name` |

### Buffs / consumables / generic shops

| Method | Parameters | Source |
| --- | --- | --- |
| `getBuffDefById(id)` / `getBuffDefByName(name)` | ID / name | `buff_defs.json` |
| `getConsumableDefById(id)` / `getConsumableDefByName(name)` | ID / name | `consumable_defs.json` |
| `getGenericShopDefById(id)` / `getGenericShopDefByName(name)` | ID / name | `generic_shops.json` |

### Quests / collectibles / levels

| Method | Parameters | Description |
| --- | --- | --- |
| `getWorldQuestDef(id)` | Quest ID | World quest definition, synchronous |
| `loadWorldQuestDef(id)` | Quest ID | Same, but requires `await` |
| `getCollectibleDefByName(name)` | Collectible name | Collectible definition |
| `getLevelName(levelName)` | Level name | Returns the name if the level exists |
| `getArcLevelNameById(levelId)` | Level ID | ID to name |
| `getArcLevelIndexById(levelId)` | Level ID | ID to index |
| `getAllLevelList()` | — | Array of all level names |

### Trust / abilities / spirit shops

| Method | Parameters | Description |
| --- | --- | --- |
| `getTrustActivityDef(name)` | Activity name | Trust activity definition |
| `getTrustGroupDef(group)` | Group name | Trust group definition |
| `getRelationshipAbilityById(id)` | Ability ID | Friend interaction ability |
| `getRelationshipAbilityByAbility(ability)` | Ability value | Same, matched on the `ability` field |
| `getSpiritShopItem(unlockName, unlockId?)` | Item name / ID | Searches all spirit shops; tries the name first, then the ID |

### Example

```js
// One item by name
const item = api.staticData.getItemByName('dayhub_body');

// One buff by name
const buff = api.staticData.getBuffDefByName('some-buff');

// One item across all spirit shops
const spiritItem = api.staticData.getSpiritShopItem('dayhub_body');
```

## Layer 3: generic file access

For files the first two layers do not cover. **All async; use `await`.**

| Method | Description |
| --- | --- |
| `await loadDataFile(filename, subDir?)` | Read a JSON file under `data/server/` |
| `await writeDataFile(filename, data, subDir?)` | Write JSON under `data/server/`; creates directories and updates the cache |
| `await loadClientDataFile(filename)` | Read a JSON file under `data/clients/` |
| `await loadClientTextFile(filename)` | Read a text file under `data/clients/` |
| `await loadLangStrings(lang)` | Read language strings, merging the `tgc` and `163` sets; default `zh_cn` |
| `await preloadAllData()` | Load every file above into the cache |
| `clearCache()` | Clear the whole static data cache |
| `clearCacheByFile(filename)` | Clear one file's cache (after changing it on disk) |

### Example

```js
// Read a file layer 1 does not expose
const data = await api.staticData.loadDataFile('motd.json');

// Change a shop price and save it
const shop = api.staticData.getShop();
shop.get_shop[0][0].unlock_cost = 99;
await api.staticData.writeDataFile('shop.json', shop);

// The file was edited on disk; clear and re-read
api.staticData.clearCacheByFile('shop.json');
const fresh = await api.staticData.loadDataFile('shop.json');
```

`writeDataFile` updates the cache after writing, so no manual clear is needed.

## Layer 4: low-level objects

Rarely needed. Read this only when the first three layers are not enough.

`api.staticData` also exposes:

| Property | What it is |
| --- | --- |
| `store` | The `StaticDataStore` instance; layers 1-3 live on it |
| `StaticDataPaths` | Path computation class |
| `StaticDataCache` | In-memory cache class |
| `StaticDataFileIO` | File IO class |
| `StaticDataIndexes` | Index maintenance class |
| `StaticDataStore` | The store class itself |

### store

`api.staticData.store` is the `StaticDataStore` instance. It has every method from layers 1-3, plus the raw sync/async pairs:

| Method | Description |
| --- | --- |
| `getServerJsonSync(filename, subDir?)` / `getServerJson(...)` | Sync / async read of a server JSON |
| `getClientJsonSync(filename)` / `getClientJson(filename)` | Sync / async read of a client JSON |
| `getClientTextSync(filename)` / `getClientText(filename)` | Sync / async read of a client text file |

```js
const shop = api.staticData.store.getShop();
```

### StaticDataPaths

Computes paths without touching the disk.

| Member | Description |
| --- | --- |
| `new StaticDataPaths(dataDir?)` | Defaults to the runtime `data/` directory |
| `dataDir` / `serverDir` / `clientsDir` | The data root and its two subdirectories |
| `serverFile(filename, subDir = '')` | Full path of a server file |
| `clientFile(filename)` | Full path of a client file |
| `langFile(provider, lang)` | Full path of a language file |

### StaticDataCache

| Member | Description |
| --- | --- |
| `new StaticDataCache()` | |
| `data` / `lang` | Two `Map`s |
| `has(key)` / `get(key)` / `set(key, value)` / `delete(key)` | Regular cache operations; `set` returns the value |
| `clear()` | Clear both maps |
| `hasLang(lang)` / `getLang(lang)` / `setLang(lang, value)` | Language cache operations |

### StaticDataFileIO

| Method | Description |
| --- | --- |
| `readJsonSync(filePath, label)` | Read JSON synchronously; logs and returns `null` on failure |
| `readTextSync(filePath, label)` | Read text synchronously; same |
| `readJson(filePath, label)` | Async version |
| `readText(filePath, label)` | Async version |
| `writeJson(filePath, data)` | Write JSON asynchronously; creates directories, 2-space indent |

`label` only appears in the error log, to identify which file failed.

### StaticDataIndexes

Maintains the ID → definition indexes. Layer 2 methods are fast because of them.

| Member | Description |
| --- | --- |
| `new StaticDataIndexes(cache)` | Requires a `StaticDataCache` |
| `indexes` | The index `Map` |
| `get(indexName)` / `getItem(indexName, key)` | Whole index / one entry; `null` when missing |
| `clear()` / `clearForCacheKey(cacheKey)` | Clear all / clear one file's indexes |
| `rebuild(cacheKey, data)` | Rebuild indexes for a file |
| `rebuildSpiritShopIndexes()` | Rebuild spirit shop indexes |
| `rebuildAllLevelListIndexes(content)` | Rebuild the level list index |
| `rebuildLevelSelectIndexes(content)` | Rebuild the level select index |
| `getIndexedArray(data, pathParts)` | Follow a path to an array; `[]` when missing |

## FAQ

**Is the data I read cached or live?**

Cached. After the first read, editing the file on disk is not reflected. Call `clearCacheByFile(filename)` and read again.

**I used `writeDataFile`. Do I still need to clear the cache?**

No. It updates the cache after writing.

**Do I need to restart after changing static data?**

A restart is recommended. Clearing the static file cache affects later file reads but does not necessarily rebuild runtime caches, such as the merged emitter catalog.
