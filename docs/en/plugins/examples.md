# Example plugins

[Plugins](README.md) › Example plugins

There are four examples in `plugins/`. Files follow the `name.js` naming pattern. The bundled ones all end in `.0`, which means they are disabled by default; remove the trailing `.0` to enable one.

## chat-filter

`chat-filter.js` works on chat content: messages containing `http://` or `https://` are blocked, and one banned word is replaced with `**`.

```js
api.on('onPlayerChat', async (event) => {
  const msg = event.getMessage() || '';

  if (msg.includes('http://') || msg.includes('https://')) {
    return event.cancel({ result: 'invalid', reason: 'link_not_allowed' });
  }

  if (msg.includes('badword')) {
    event.setMessage(msg.replace(/badword/g, '**'));
  }
}, { priority: 10 });
```

- `cancel()` blocks the message; later plugins do not run.
- `setMessage()` changes what later plugins and the client see.
- The rules are hard-coded. Edit the file to change keywords.

## connection-logger

`connection-logger.js` only writes logs and does not change data. It listens for connects and disconnects:

```js
api.on('onPlayerConnect', async (event) => {
  api.logger.info(
    `connected uuid=${event.getUuid()} conn=${event.getConnectionId()} ip=${event.getRemoteAddress()}`
  );
});

api.on('onPlayerDisconnect', async (event) => {
  api.logger.info(
    `disconnected uuid=${event.getUuid()} code=${event.getCode()} stillOnline=${event.isStillOnline()}`
  );
});
```

These are notification events, so handlers run in parallel. Good for auditing, online counts and ban tracking.

## spam-scorer

`spam-scorer.js` scores chat messages without blocking them. Its priority is 0, so it runs first.

```js
let score = 0;
if (/(.)\1{4,}/.test(msg)) score += 3;                        // aaaaa
if ((msg.match(/[!！?？]/g) || []).length >= 5) score += 2;    // many exclamation marks
if (msg.length > 200) score += 2;                              // too long
if (/join\s*group|wechat|qq\s*group/i.test(msg)) score += 5;   // group invites

event.setMeta('spamScore', score);
event.setMeta('spamScoredBy', api.pluginName);
```

The score goes into event metadata and is not returned to the client. `spamScoredBy` records which plugin produced it, which helps when debugging.

## spam-blocker

`spam-blocker.js` reads the score and blocks anything at 5 or above. Its priority is 20, so it runs after the scorer.

```js
const score = event.getMeta('spamScore', 0);

if (score >= 5) {
  event.cancel({ result: 'invalid', reason: 'spam_detected', score });
}
```

If the scorer is not loaded, `getMeta` returns the default 0 and nothing breaks.

## How the pair works together

```text
spam-scorer (priority 0)
  └─ setMeta('spamScore', 7)
        ↓
spam-blocker (priority 20)
  └─ getMeta('spamScore', 0) → 7 ≥ 5 → cancel
```

They do not `require` each other. All communication goes through event metadata. To change scoring, edit the scorer; to change the threshold, edit the blocker.

## Which one to change

- Just do not want links in chat: edit `chat-filter`, or delete it.
- Want a word list: replace the `if` checks in `chat-filter` with a file lookup.
- Want online counts: keep `connection-logger`.
- Want anti-spam: use the scorer and blocker pair, then tune the rules and threshold.

## Turning examples off

Rename the file to `.js.0` to disable it, then restart. Deleting the file works too. To keep only logging, disable the other three and leave `connection-logger`.
