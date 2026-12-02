# eventEngine

[插件](../README.md) › [API](README.md) › eventEngine

| 方法 | 说明 |
| --- | --- |
| `getSchedule(serverTime)` | 取某个时间的活动安排 |
| `validate()` | 校验活动配置 |
| `reload()` | 重新加载 |
| `getDoc()` | 读取内存中的文档 |
| `readDoc()` | 从磁盘读文档 |
| `writeDoc(doc)` | 写文档 |
| `validateDoc(doc)` | 校验文档 |
| `previewDoc(doc, at)` | 预览某个时间点的结果 |
| `meta()` | 文档元信息 |

示例：

```js
const schedule = api.eventEngine.getSchedule(Date.now());
const doc = api.eventEngine.readDoc();
api.eventEngine.writeDoc(doc);
```
