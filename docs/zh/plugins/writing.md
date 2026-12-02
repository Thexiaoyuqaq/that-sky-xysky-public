# 编写插件

[插件](README.md) › 编写插件

`api` 上可用的属性和方法见 [API 参考](api/README.md)。

## 模块格式

```js
module.exports = {
  name: 'my-plugin',
  version: '1.0.0',

  init(api) {
    api.logger.info('loaded');
  },

  dispose() {
    // 重载或卸载时调用
  },
};
```

- `init(api)` 必须是函数，否则跳过。
- `init` 是同步调用，返回 Promise 不会被等待。异步任务自己管好。
- `init` 抛异常，插件不启用，注册过的监听器和路由会清掉。
- `dispose()` 在重载时调用，也是同步调用，不等待 Promise。
- `name` 不写就用文件名。

## 订阅事件

```js
api.on('onPlayerChat', async (event) => {
  // ...
}, { priority: 10 });
```

- 事件名必须是内置的，写错会警告并忽略。
- `priority` 默认 0，越小越先执行；相同按注册顺序。
- `on()` 返回 `api`，可以连着写。
- 事件列表见 [事件](events/README.md)。

## 注册 HTTP 路由

```js
api.route('GET /plugin/hello', (req, res) => {
  res.json({ ok: true });
});
```

详细规则见 [HTTP 路由](http-routes.md)。

## 事件对象

所有事件都继承 `BaseEvent`：

| 成员 | 说明 |
| --- | --- |
| `event.req` / `event.res` | Express 的请求和响应对象；非 HTTP 事件为 null |
| `event.userId` | 玩家 ID；HTTP 事件从 `req.ctx.userId` 取，连接事件从连接信息取 |
| `cancel(response?)` | 取消事件。传了 `response` 就用它作为响应 |
| `isCancelled()` | 是否已取消 |
| `setResponse(payload)` / `getResponse()` | 设置或读取响应 |
| `setMeta` / `getMeta` / `hasMeta` / `mergeMeta` / `getAllMeta` | 事件内的临时数据 |

## 执行顺序和取消

- `sequential` 事件按 `priority` 一个一个执行，`cancel()` 后后面的插件不再执行。
- `parallel` 事件并发执行，`cancel()` 不生效。
- 处理函数抛异常会被捕获并记日志，不会影响其他插件。

## 元数据

插件之间不要互相 `require`，用元数据传值：

```js
event.setMeta('spamScore', 7);
const score = event.getMeta('spamScore', 0);
```

元数据只在本次事件分发里有效，不会写进请求或响应，也不会带到下一条消息。

## 日志

```js
api.logger.info('...');
api.logger.warn('...');
api.logger.error('...');
api.logger.success('...');
```

输出会带 `[Plugin:插件名]` 前缀。
