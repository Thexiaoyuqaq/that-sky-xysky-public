# 插件

[文档](../../README.md) › 插件

插件放在 `plugins/` 目录，服务启动时加载。可以加聊天过滤、连接日志、HTTP 接口，也能直接调用数据库和静态数据。

## 最短示例

在 `plugins/` 下放一个 `hello.js`：

```js
module.exports = {
  name: 'hello',
  version: '1.0.0',

  init(api) {
    api.logger.info('hello loaded');

    api.on('onPlayerChat', async (event) => {
      if ((event.getMessage() || '').includes('hello')) {
        event.setMessage('hi');
      }
    });

    api.route('GET /plugin/hello', (req, res) => {
      res.json({ ok: true });
    });
  },
};
```

重启后：

- 聊天里带 `hello` 会被改成 `hi`
- `GET /plugin/hello` 返回 `{ "ok": true }`

## 文档

| 文档 | 内容 |
| --- | --- |
| [编写插件](writing.md) | 模块格式、`init` / `dispose`、优先级、元数据 |
| [API 参考](api/README.md) | 数据库、静态数据、每日任务、活动、WebSocket、配置 |
| [HTTP 路由](http-routes.md) | 用 `api.route` 加接口 |
| [事件](events/README.md) | 事件索引，一个事件一篇 |
| [示例插件](examples.md) | 四个内置示例 |
| [实现说明](internals.md) | 加载、分发、重载的内部流程 |

## 目录位置

启动时按顺序找：

1. 进程工作目录下的 `plugins/`
2. 运行时目录下的 `plugins/`

都没有会在运行时目录创建。发行版一般就是程序旁边的 `plugins/`。

## 插件形态

单文件：

```text
plugins/
└── my-plugin.js
```

目录：

```text
plugins/
└── my-plugin/
    ├── index.js
    └── plugin.json
```

单文件直接写模块，目录形式的入口是 `index.js`。两者都必须导出 `init(api)`。

`plugin.json` 可选：

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "enabled": false
}
```

- 插件名按「模块导出的 `name` → `plugin.json` 的 `name` → 入口文件名」取；目录插件的入口是 `index.js`，所以兜底名是 `index`。版本按「模块导出的 `version` → `plugin.json` 的 `version` → `0.0.0`」取。
- `enabled: false` 不加载这个插件。
- 单文件插件读的是 `plugins/plugin.json`，会同时影响所有单文件插件。要单独控制就用目录形式。

## 发现规则

- 跳过 `.` 和 `_` 开头的文件、目录。
- 加载 `*.js` 文件和包含 `index.js` 的目录。
- `.js.0` 不加载，这是禁用插件的方式。
- 插件名重复时只加载第一个，后面的跳过。
- 加载顺序由文件系统决定，不要依赖插件之间的先后。

## 加载和重载

启动时在 WebSocket 初始化之后、HTTP 开始监听之前加载。

运行中修改 `plugins/` 下的 `.js` 或 `.json` 会自动重载：先调用所有插件的 `dispose()`，清空监听器和路由，再重新加载并执行 `init()`。多次修改会在 200ms 内合并成一次。

把 `x.js` 改名成 `x.js.0` 有时不会触发重载，因为监听器看到的是新文件名。没生效就重启，或者改一下任意 `.js` 文件。

重载会重新执行 `init()`，插件里不要存跨重载必须保留的状态，需要保留就写数据库。

## 出错时

- `init()` 抛异常：这个插件不启用，已经注册的监听器和路由会被清掉。
- 事件处理函数抛异常：记日志，不影响其他插件，也不会让请求崩掉。
- HTTP 路由处理函数抛异常：交给全局错误处理。
- 监听未知事件：警告并忽略。
