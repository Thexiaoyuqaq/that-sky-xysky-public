# 静态内容

[文档](../README.md) › 静态内容

游戏里的数值大多放在 `data/` 下，不用改代码。

文件都是 JSON 或 YAML，编辑时注意：JSON 不能写注释，YAML 缩进要用空格，别用 Tab。

## data/server/

### 商店和商品

| 文件 | 作用 |
| --- | --- |
| `shop.json` | 主商店的货架和价格 |
| `generic_shops.json` | 通用商店 |
| `spirit_shops/*.json` | 先祖商店，一个文件对应一个先祖 |
| `iap_list.json` | 内购商品列表 |
| `product_info.json` | 商品信息 |

商店条目一般包含物品名、`unlockid`、价格 `unlock_cost`、货币类型 `currency_type`、是否上架 `listed`。`currency_type` 要能在 `currency_defs.json` 里找到。

### 任务和奖励

| 文件 | 作用 |
| --- | --- |
| `quest_defs.json` | 任务定义：ID、前置任务、完成方式、冷却时间 |
| `reward_rotation_defs.json` | 奖励轮换 |

`quest_defs.json` 里常见的字段：

- `id`：任务 ID，客户端和服务端都按它认任务。
- `prereq_quests`：前置任务，填任务 ID 数组。
- `repeatable`：能不能重复做。
- `repeat_cooldown_seconds`：重复冷却，单位秒。
- `schedule_type`：按什么调度，`event` 表示跟着活动走。
- `completion_type`：完成条件类型。

### 货币、Buff 和消耗品

| 文件 | 作用 |
| --- | --- |
| `currency_defs.json` | 货币定义：数据库字段、显示名、类型 ID、默认值 |
| `event_currency_defs.json` | 活动货币 |
| `buff_defs.json` | Buff 定义 |
| `consumable_defs.json` | 消耗品定义 |

`currency_defs.json` 里的 `dbField` 对应数据库列名，改之前先确认数据库里有这一列，不然读写会出问题。`typeIds` 是客户端协议里的货币类型 ID。

### 信任和关系

| 文件 | 作用 |
| --- | --- |
| `trust_activity_defs.json` | 信任活动 |
| `trust_group_defs.json` | 信任分组 |
| `trust_tier_defs.json` | 信任等级 |
| `relationship_abilities.json` | 好友互动能力 |

### 其他

| 文件 | 作用 |
| --- | --- |
| `build_version.json` | 客户端版本、最低 GPU、维护模式、服务条款链接 |
| `vars.json` | 一大堆全局参数，比如锻造消耗、AFK 时间 |
| `motd.json` | 登录公告、按钮链接 |
| `map_defs.json` | 地图定义 |
| `device_capabilities.json` | 设备能力 |
| `pickup_definitions.json` | 拾取物定义 |
| `pickup_emitters.generated.json` | 拾取物生成点，标了 generated，最好用工具生成别手改 |
| `pickup_emitter_overrides.json` | 对生成点的覆盖 |
| `radiance_spawn_defs.json` | 光芒刷新 |
| `star_tag_defs.json` | 星标 |
| `video_defs.json` | 视频 |
| `vote_groups.json` | 投票分组 |
| `penpal_nicknames.json` | 笔友昵称 |

`vars.json` 里参数很多，常用的比如 `candle_forge_cost`（锻造一根蜡烛要多少光）、`afk_time`（挂机判定秒数）。改之前先搜一下键名，确认没写错。

### 设备能力

`device_capabilities.json` 对应客户端的 `POST /account/device_capabilities/lookup`（需要游戏会话，请求带 `device_desc`）：

```json
{ "device_capabilities": null }
```

- `null`：不覆盖，客户端使用本地计算的 GPU 评分。
- 对象：服务端覆盖，格式为 `{ "hash_id": 1, "gpu_rating": 10003 }`。
- `hash_id` 必须非 0，客户端才会应用；改 `hash_id` 会让客户端重新应用这套能力。
- `gpu_rating` 按整数评分处理，客户端的本地默认值是 `10003`。

## data/events/

活动、季节、每周轮换都按时间表配。每个文件结构差不多：

```yaml
version: 3
baseTime: 1587366000
timezone: Asia/Shanghai
validWindowSec: 1800
defaults:
  duration: 9999999

anchors:
  seasons: '2020-04-20T15:00:00'

collections:
  - id: dusk
    title: Dusk
    enabled: true
    select:
      mode: all
    events:
      - id: dusk_embersanctuary_on
        at: '2025-08-29T15:00:00'
        duration: 99999999
      - id: dusk_darkstone_0
        daily: '00:00'
        duration: 1440
```

字段含义：

- `timezone`：下面所有时间按这个时区算。
- `validWindowSec`：时间窗口的容差。
- `defaults.duration`：没写 `duration` 时用这个。
- `anchors`：给周期计算用的基准时间点，比如赛季起点。
- `collections`：一组活动。`enabled: false` 整组不生效。
- `select.mode`：`all` 全开，`random` 从组里随机挑。

单个活动的开始时间有三种写法：

- `at: '2025-08-29T15:00:00'`：固定时间点。
- `daily: '00:00'`：每天这个时刻开始。
- `window: { count: 4, every: 720, phase: 0 }`：周期窗口，`every` 和 `phase` 单位是秒。

`duration` 单位是分钟。`1440` 就是一天，`10080` 是一周。想永久开着就写个很大的数，比如 `99999999`。

文件分工：

| 文件 | 内容 |
| --- | --- |
| `events.yaml` | 活动总表 |
| `season.yaml` | 赛季和赛季锚点 |
| `weekly.yml` | 每周轮换 |
| `candle.yml` | 蜡烛位置轮换 |
| `collectibles.yaml` | 收集品 |
| `daysoffortune.yml` | 好运日 |
| `grandmatable.yml` | 圆桌 |
| `ritual_cycle.yml` | 仪式周期 |
| `realm.yml` | 地图天气和场景周期 |
| `spiritshopitem.yml` | 先祖商店物品轮换 |
| `stormy.yml` | 风暴 |
| `tgc.yml` | 官方活动 |
| `global_events.yml` | 全局事件 |
| `projectors.yml` | 投影 |

## data/clients/

这部分是给客户端用的定义，不是服务端自己的业务表。

| 文件 | 内容 |
| --- | --- |
| `AllLevelList.lua` | 全部关卡 |
| `LevelSelect.lua` | 关卡选择 |
| `CollectibleDefs.json` | 收集品 |
| `DailyQuestDefs.json` | 每日任务 |
| `WorldQuestDefs.json` | 世界任务 |
| `PlaceableDefs.json` | 可放置物品 |
| `all_items.json` | 全部物品 |
| `lang/` | 语言文件 |

Lua 文件是数据表，不是逻辑代码。改的时候保持原有结构。

## 改完之后

1. 用 JSON 校验工具检查一遍改过的文件。JSON 多一个逗号整个文件就加载不了。
2. 重启服务。
3. 看启动日志有没有报加载失败。

如果只是改数值，建议改之前备份。有些内容互相引用，比如任务引用了不存在的前置任务、商店引用了不存在的货币，服务可能能启动，但玩家触发到才会出错。
