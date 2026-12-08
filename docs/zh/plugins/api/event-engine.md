# eventEngine

[插件](../README.md) › [API](README.md) › eventEngine

| 方法 | 说明 |
| --- | --- |
| `getSchedule(serverTime?)` | 计算指定时刻的活动时间表；传 Unix 秒，省略则用当前时间。配置无效时抛出错误 |
| `validate()` | 校验当前合并文档，返回错误字符串数组，无错误时返回 `[]` |
| `reload()` | 清缓存、重新加载各 YAML 文件，返回合并文档 |
| `getDoc()` | 读取当前合并文档，有缓存时不重读磁盘 |
| `readDoc()` | 同 `getDoc()`，不是强制刷新；要重读用 `reload()` |
| `writeDoc(doc)` | 校验后保存单文件配置。已有文件会先备份为 `.bak`，写入后重载；多文件配置不写入，返回 `{ ok: false, errors }` |
| `validateDoc(doc)` | 校验传入文档，返回错误字符串数组，不替换当前配置 |
| `previewDoc(doc, at?)` | 用传入文档预览。`at` 为 Unix 秒，省略则用当前时间；不保存、不替换当前配置 |
| `meta()` | 返回支持的 `whenKinds`、`selectModes`、`weekdays` |

`getSchedule()` 返回 `{ event_schedule: { server_time, valid_until, base_time, events } }`。每条活动的 `when` 是相对 `base_time` 的秒偏移，`duration` 用分钟。时间表可能包含未来场次，活动出现在 `events` 中不代表它当前已开启。

`previewDoc()` 校验失败时返回 `{ ok: false, errors }`，成功时返回 `{ ok: true, errors: [], event_schedule }`。如果在计算时遇到无效引用（例如不存在的活动锚点），计算仍可能抛出错误。多文件配置请编辑对应的 YAML 再调用 `reload()`。

示例：

```js
const { event_schedule } = api.eventEngine.getSchedule();
const doc = api.eventEngine.readDoc();
const preview = api.eventEngine.previewDoc(doc, event_schedule.server_time);
```
