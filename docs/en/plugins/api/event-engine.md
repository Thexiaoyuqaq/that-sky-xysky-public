# eventEngine

[Plugins](../README.md) › [API](README.md) › eventEngine

| Method | Description |
| --- | --- |
| `getSchedule(serverTime?)` | Calculate the event schedule at the given Unix time in seconds; defaults to now. Throws if the config is invalid |
| `validate()` | Validate the current merged document; returns an array of error strings or `[]` |
| `reload()` | Clear the cache, reload the YAML files and return the merged document |
| `getDoc()` | Read the current merged document, using the cache when available |
| `readDoc()` | Same as `getDoc()`. Use `reload()` to force a read from disk |
| `writeDoc(doc)` | Validate and save a single-file config. Backs up an existing file as `.bak` and reloads after writing. For a multi-file config, returns `{ ok: false, errors }` without writing |
| `validateDoc(doc)` | Validate the supplied document and return an array of error strings, without replacing the current config |
| `previewDoc(doc, at?)` | Preview the supplied document at a Unix time in seconds, defaulting to now. Does not save or replace the current config |
| `meta()` | Return the supported `whenKinds`, `selectModes` and `weekdays` |

`getSchedule()` returns `{ event_schedule: { server_time, valid_until, base_time, events } }`. Each event's `when` contains offsets in seconds from `base_time`, and `duration` is in minutes. The schedule can include future occurrences; being listed in `events` does not mean an event is currently active.

`previewDoc()` returns `{ ok: false, errors }` if validation fails, or `{ ok: true, errors: [], event_schedule }` on success. Calculation can still throw, for example when an event references a missing anchor. For multi-file configs, edit the relevant YAML files and call `reload()`.

Example:

```js
const { event_schedule } = api.eventEngine.getSchedule();
const doc = api.eventEngine.readDoc();
const preview = api.eventEngine.previewDoc(doc, event_schedule.server_time);
```
