# logger

[插件](../README.md) › [API](README.md) › logger

```js
api.logger.info('...');
api.logger.warn('...');
api.logger.error('...');
api.logger.success('...');
```

| 方法 | 说明 |
| --- | --- |
| `info(msg)` | 普通日志 |
| `warn(msg)` | 警告 |
| `error(msg)` | 错误 |
| `success(msg)` | 成功 |

输出带 `[Plugin:插件名]` 前缀。只接受字符串，传对象请先 `JSON.stringify`。
