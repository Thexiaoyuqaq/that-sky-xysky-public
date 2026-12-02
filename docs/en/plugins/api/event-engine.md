# eventEngine

[Plugins](../README.md) › [API](README.md) › eventEngine

| Method | Description |
| --- | --- |
| `getSchedule(serverTime)` | Event schedule at a point in time |
| `validate()` | Validate the event config |
| `reload()` | Reload |
| `getDoc()` | In-memory document |
| `readDoc()` | Read the document from disk |
| `writeDoc(doc)` | Write the document |
| `validateDoc(doc)` | Validate a document |
| `previewDoc(doc, at)` | Preview results at a time |
| `meta()` | Document metadata |

Example:

```js
const schedule = api.eventEngine.getSchedule(Date.now());
const doc = api.eventEngine.readDoc();
api.eventEngine.writeDoc(doc);
```
