# 示例插件

[插件](README.md) › 示例插件

`plugins/` 里有四个示例。文件名统一是 `名字.js`。仓库里的示例都带着 `.0` 后缀，也就是默认禁用；想启用就把末尾的 `.0` 去掉。

## chat-filter

`chat-filter.js` 处理聊天内容：含 `http://` 或 `https://` 的消息直接拦截；含“笨蛋”的替换成 `**`。

```js
api.on('onPlayerChat', async (event) => {
  const msg = event.getMessage() || '';

  if (msg.includes('http://') || msg.includes('https://')) {
    return event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
  }

  if (msg.includes('笨蛋')) {
    event.setMessage(msg.replace(/笨蛋/g, '**'));
  }
}, { priority: 10 });
```

- `cancel()` 会拦下这条消息，后面的插件不再处理。
- `setMessage()` 改写后，后面的插件和客户端看到的是新内容。
- 规则写死在代码里，想改关键词直接改这个文件。

## connection-logger

`connection-logger.js` 只做日志，不改任何数据。监听上线和下线：

```js
api.on('onPlayerConnect', async (event) => {
  api.logger.info(
    `玩家上线 uuid=${event.getUuid()} conn=${event.getConnectionId()} ip=${event.getRemoteAddress()}`
  );
});

api.on('onPlayerDisconnect', async (event) => {
  api.logger.info(
    `玩家下线 uuid=${event.getUuid()} code=${event.getCode()} 仍在线=${event.isStillOnline()}`
  );
});
```

这类事件是通知，插件之间并发执行。适合做审计、在线统计、封禁追踪。

## spam-scorer

`spam-scorer.js` 给聊天打分，不拦消息。priority 是 0，最先执行。

```js
let score = 0;
if (/(.)\1{4,}/.test(msg)) score += 3;                        // aaaaa
if ((msg.match(/[!！?？]/g) || []).length >= 5) score += 2;    // 大量感叹号
if (msg.length > 200) score += 2;                              // 超长
if (/加\s*群|微信|qq\s*群/i.test(msg)) score += 5;             // 拉群关键词

event.setMeta('spamScore', score);
event.setMeta('spamScoredBy', api.pluginName);
```

分数写到事件元数据里，不返回给客户端。`spamScoredBy` 记录是谁打的分，排查时有用。

## spam-blocker

`spam-blocker.js` 读上一步的分数，超过 5 分就拦截。priority 是 20，晚于 scorer。

```js
const score = event.getMeta('spamScore', 0);

if (score >= 5) {
  event.cancel({ result: 'invalid', reason: 'spam_detected', score });
}
```

如果 scorer 没加载，`getMeta` 返回默认值 0，不会报错。

## 两个插件怎么配合

```text
spam-scorer (priority 0)
  └─ setMeta('spamScore', 7)
        ↓
spam-blocker (priority 20)
  └─ getMeta('spamScore', 0) → 7 ≥ 5 → cancel
```

它们之间没有 `require`，只通过事件元数据通信。想换打分规则只改 scorer，想换阈值只改 blocker。

## 改哪个

- 只是不想让玩家发链接：改 `chat-filter`，或者删掉它。
- 想做敏感词表：把 `chat-filter` 里的 `if` 换成读文件。
- 想统计在线：留着 `connection-logger`。
- 想反垃圾：用 scorer + blocker 这一对，调阈值和规则。

## 关掉示例

把文件名改成 `.js.0` 就能禁用，重启服务生效。也可以直接删掉文件。不想全关就留 `connection-logger`，其余三个加上 `.0`。
