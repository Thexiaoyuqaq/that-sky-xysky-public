# Static content

[Docs](../README.md) › Static content

Most game values live under `data/`. You can change them without touching code.

The files are JSON or YAML. Keep in mind that JSON does not allow comments, and YAML needs spaces for indentation, not tabs.

## data/server/

### Shops and products

| File | Purpose |
| --- | --- |
| `shop.json` | Main shop shelves and prices |
| `generic_shops.json` | Generic shops |
| `spirit_shops/*.json` | Spirit shops, one file per spirit |
| `iap_list.json` | In-app purchase list |
| `product_info.json` | Product details |

A shop entry usually has an item name, `unlockid`, `unlock_cost`, `currency_type` and `listed`. The `currency_type` has to exist in `currency_defs.json`.

### Quests and rewards

| File | Purpose |
| --- | --- |
| `quest_defs.json` | Quest definitions: ID, prerequisites, completion type, cooldown |
| `reward_rotation_defs.json` | Reward rotations |

Common fields in `quest_defs.json`:

- `id`: the quest ID used by both client and server.
- `prereq_quests`: array of quest IDs that must be done first.
- `repeatable`: whether it can be repeated.
- `repeat_cooldown_seconds`: cooldown between repeats, in seconds.
- `schedule_type`: `event` means it follows the event schedule.
- `completion_type`: how completion is detected.

### Currency, buffs and consumables

| File | Purpose |
| --- | --- |
| `currency_defs.json` | Currency definitions: DB field, display name, type IDs, default |
| `event_currency_defs.json` | Event currencies |
| `buff_defs.json` | Buff definitions |
| `consumable_defs.json` | Consumable definitions |

`dbField` in `currency_defs.json` maps to a database column. Make sure the column exists before changing it, or reads and writes will fail. `typeIds` are the currency type IDs used in the client protocol.

### Trust and relationships

| File | Purpose |
| --- | --- |
| `trust_activity_defs.json` | Trust activities |
| `trust_group_defs.json` | Trust groups |
| `trust_tier_defs.json` | Trust tiers |
| `relationship_abilities.json` | Friend interaction abilities |

### Other

| File | Purpose |
| --- | --- |
| `build_version.json` | Client version, minimum GPU, maintenance mode, terms links |
| `vars.json` | Global tunables such as forge cost and AFK time |
| `motd.json` | Login message and buttons |
| `map_defs.json` | Map definitions |
| `device_capabilities.json` | Device capabilities |
| `pickup_definitions.json` | Pickup definitions |
| `pickup_emitters.generated.json` | Pickup spawn points; the name says generated, so prefer a tool over hand edits |
| `pickup_emitter_overrides.json` | Overrides for spawn points |
| `radiance_spawn_defs.json` | Radiance spawns |
| `star_tag_defs.json` | Star tags |
| `video_defs.json` | Videos |
| `vote_groups.json` | Vote groups |
| `penpal_nicknames.json` | Pen pal nicknames |

`vars.json` has a lot of keys. Common ones include `candle_forge_cost` (light needed per candle) and `afk_time` (seconds before a player counts as AFK). Search for the key before editing so you do not mistype it.

### Device capabilities

`device_capabilities.json` backs the client's `POST /account/device_capabilities/lookup` (session-authenticated; the request carries `device_desc`):

```json
{ "device_capabilities": null }
```

- `null`: no override; the client keeps its locally computed GPU rating.
- Object: server override in the form `{ "hash_id": 1, "gpu_rating": 10003 }`.
- `hash_id` must be non-zero or the client ignores the override. Changing it makes the client re-apply the capability set.
- `gpu_rating` is an integer rating; the client's local default is `10003`.

## data/events/

Events, seasons and weekly rotations are configured as schedules. The files share the same shape:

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

What the fields mean:

- `timezone`: all times below are interpreted in this zone.
- `validWindowSec`: tolerance for time windows.
- `defaults.duration`: used when an event does not set its own.
- `anchors`: reference points for recurring schedules, such as season starts.
- `collections`: a group of events. `enabled: false` disables the whole group.
- `select.mode`: `all` enables everything, `random` picks from the group.

An event start can be written in three ways:

- `at: '2025-08-29T15:00:00'`: a fixed point in time.
- `daily: '00:00'`: starts at this time every day.
- `window: { count: 4, every: 720, phase: 0 }`: a repeating window. `every` and `phase` are in seconds.

`duration` is in minutes. `1440` is one day, `10080` is one week. Use a very large number such as `99999999` to keep something on permanently.

File overview:

| File | Content |
| --- | --- |
| `events.yaml` | Main event list |
| `season.yaml` | Seasons and season anchors |
| `weekly.yml` | Weekly rotations |
| `candle.yml` | Candle location rotations |
| `collectibles.yaml` | Collectibles |
| `daysoffortune.yml` | Days of Fortune |
| `grandmatable.yml` | Grandmatable |
| `ritual_cycle.yml` | Ritual cycle |
| `realm.yml` | Realm weather and scene cycles |
| `spiritshopitem.yml` | Spirit shop item rotations |
| `stormy.yml` | Storm events |
| `tgc.yml` | Official events |
| `global_events.yml` | Global events |
| `projectors.yml` | Projectors |

## data/clients/

These are definitions used by the client, not server-side business tables.

| File | Content |
| --- | --- |
| `AllLevelList.lua` | All levels |
| `LevelSelect.lua` | Level select |
| `CollectibleDefs.json` | Collectibles |
| `DailyQuestDefs.json` | Daily quests |
| `WorldQuestDefs.json` | World quests |
| `PlaceableDefs.json` | Placeables |
| `all_items.json` | All items |
| `lang/` | Language files |

The Lua files are data tables, not logic. Keep the existing structure when editing.

## After editing

1. Validate the files you changed. One extra comma breaks a whole JSON file.
2. Restart the server.
3. Check the startup log for load errors.

Back up before editing, especially when changing values. Some data references other data. A quest can point at a missing prerequisite, or a shop can use an unknown currency; the server may still start, and the error only shows up when a player triggers that content.
