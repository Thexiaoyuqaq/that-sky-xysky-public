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
| `iap_list.json` | In-app purchase definitions: product ID, type, unlocks, currency rewards and giftability |
| `product_info.json` | Product details |

A shop entry usually has an item name, `unlockid`, `unlock_cost`, `currency_type` and `listed`. The `currency_type` has to exist in `currency_defs.json`.

The rules for in-app purchases and gifts come from `iap_list.json`, not `shop.json`.

- `POST /account/commerce/friend_info` returns the friend's **owned** non-consumable product IDs in `purchased_non_consumables`. It matches the friend's `item_unlocks` against the product's `unlocks`, regardless of who placed the order or how the item was unlocked. Any matching unlock counts for a bundle. The client uses the list to hide products the friend already owns.
- `last_gift_time` is separate: it is the latest completed gift from the current player to that friend (Unix seconds, or `0` if none). `POST /account/iaplist` uses the current player's unlocks for its own list of owned products.
- Products with `type: "Consumable"`, such as candle and seasonal candle packs, do not appear in the owned list. Giftability depends separately on `giftable`; `PRODUCT_NOT_GIFTABLE` means the product cannot be sent to another player.

### Season configuration

`data/server/seasons.json` takes numeric IDs for the current and previous seasons:

```json
{
  "current": 32,
  "last": 31
}
```

- `current`: when a season pass product such as `SPASSR` or `SPASSP3` is fulfilled, the server resolves its `{{Seasons::iap_unlocks_*}}` template to `season_pass_<current>` in the recipient's `item_unlocks`. The product's configured currency rewards are still granted.
- `last`: the season settled when the client calls `POST /account/season_finalize`. The server converts remaining seasonal candles to regular candles at a 1:1 ratio and records `season_finish_<last>`. For example, `last: 31` produces `season_finish_31`.

When changing seasons, set `current` and `last` to the IDs expected by the client and check the dates in `data/events/season.yaml`. This JSON supplies IDs for unlocks and settlement; it does not switch the event schedule automatically.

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
| `relationship_abilities.json` | Friend interaction abilities, including daily heart gifts |

The server resets heart-gift abilities at midnight in [`game.dailyResetTimeZone`](configuration/config.md#game-settings). It selects entries in `relationship_defs` with `trust_activity: "player_heart_gift"` (currently `gift` and `gift_hearts`), plus any ability IDs listed in their `give_also` arrays. It removes those IDs from both `abilities` and `hints`, restoring the locked state without deleting friendships.

If there is no completion record for the current day at startup (for example, on the first upgrade or after an overnight shutdown), the task runs immediately. The server records completion in [`daily_reset_state`](plugins/api/db/daily-reset-state.md); a restart with a record for the current day skips the catch-up run.

### Pickups and emitters

| File | Purpose |
| --- | --- |
| `pickup_definitions.json` | Pickup definitions, including levels, currency and reset policy |
| `pickup_emitters.generated.json` | Emitter baseline generated from level assets; regenerate it with the tool |
| `pickup_emitters.official.json` | Emitter settings extracted from live `get_level_pickups` responses; excludes player collection state |
| `pickup_emitter_overrides.json` | Manual overrides, applied last |

The server applies `generated`, then `official`, then manual overrides. For a given `(emitterName, levelId)`, `official` replaces the entire set of events for that instance, and one instance can have multiple events. Instances not covered by `official` keep the baseline. Manual overrides apply `defaults` first, then matching `emitters` entries in file order. Rules match `emitterName` and optionally `levelId`, not an individual `eventName`. Restart the server after changing these files so it rebuilds the runtime catalog.

Pickups with `resetPeriod: "daily"`, including the daily season candle, reset at the server's day boundary. The same global pickup ID shares collection state across the levels where it appears. Event gating and reset policy are separate settings: an event gate does not imply a daily reset. Emitter fields `collected` and `last_chunk_seq` come from player state; do not put them in static config.

### Other

| File | Purpose |
| --- | --- |
| `build_version.json` | Client version, minimum GPU, maintenance mode, terms links |
| `vars.json` | Global tunables such as forge cost and AFK time |
| `motd.json` | Login message and buttons |
| `map_defs.json` | Map definitions |
| `device_capabilities.json` | Device capabilities |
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

Events, seasons and weekly rotations use schedules. The server merges the top-level `.yaml` and `.yml` files in `data/events/`, reading `events.yaml` first when present and appending each file's `collections`. Repeated global fields must agree; the loader does not silently override conflicts. For example:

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

- `timezone`: the zone used for event times without an explicit offset. Defaults to [`game.dailyResetTimeZone`](configuration/config.md#game-settings) when omitted.
- `validWindowSec`: seconds from `server_time` to the schedule's `valid_until`, not a tolerance for event activation.
- `defaults.duration`: used when an event does not set its own.
- `anchors`: reference points for recurring schedules, such as season starts.
- `collections`: a group of events. `enabled: false` disables the whole group.
- `select.mode`: `all` selects every entry in the group, `random` selects entries at random, and `rotation` rotates through them.

Common ways to set an event's start time:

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
