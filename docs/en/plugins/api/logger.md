# logger

[Plugins](../README.md) › [API](README.md) › logger

```js
api.logger.info('...');
api.logger.warn('...');
api.logger.error('...');
api.logger.success('...');
```

| Method | Description |
| --- | --- |
| `info(msg)` | Normal log |
| `warn(msg)` | Warning |
| `error(msg)` | Error |
| `success(msg)` | Success |

Output is prefixed with `[Plugin:pluginName]`. Only strings are accepted; use `JSON.stringify` for objects.
