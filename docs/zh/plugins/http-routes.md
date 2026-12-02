# HTTP 路由

[插件](README.md) › HTTP 路由

插件可以用 `api.route` 注册自己的 HTTP 接口。

## 注册

```js
api.route('POST /plugin/report', async (req, res) => {
  res.json({ ok: true });
}, { public: true });
```

`routeStr` 格式是 `方法 路径`。方法支持 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS`。

## 路径规则

- 不以 `/` 开头会自动补上。
- 末尾的 `/` 会去掉，根路径 `/` 除外。
- 路径区分大小写。
- 支持 `:参数`：

```js
api.route('GET /plugin/user/:id', (req, res) => {
  res.json({ id: req.params.id });
});
```

匹配到的参数会合并进 `req.params`，并且做了 URL 解码。

## 请求对象

| 属性 | 说明 |
| --- | --- |
| `req.params` | 路径参数 |
| `req.body` | 已经解析好的请求体 |
| `req.pluginRoute` | `{ pluginName, method, path }` |
| `req.headers` | 原始请求头 |

## 响应

处理函数自己负责返回响应：

```js
res.json({ ok: true });
res.status(404).json({ error: 'not found' });
```

也可以调用 `next()` 交给后面的路由，但通常不需要。抛出的异常会交给全局错误处理。

## 冲突

- 不同插件注册同一个 `方法 + 路径`，后注册的失败，日志会报冲突。
- 同一个插件重复注册同一个路由，会覆盖。
- 参数路由之间不做冲突检查，匹配时按注册顺序取第一个。

## 认证

**插件路由不走内置的会话校验和封禁检查。** 内置中间件看到是插件路由就直接放行，所以插件要自己校验身份。

`{ public: true }` 目前只是记录下来，可以通过 `httpRegistry.isPublicPluginRoute()` 查询，内置中间件没有用它。

## 和内置接口的关系

插件中间件挂在内置路由之前。如果插件注册了和内置接口相同的 `方法 + 路径`，请求会先到插件，内置接口不会执行。

## 卸载

插件重载时会自动移除它注册的所有路由。
