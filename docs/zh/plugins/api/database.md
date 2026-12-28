# database

[插件](../README.md) › [API](README.md) › database

`api.database` 直接操作已经连接的数据库，用于 Repository 没有覆盖的查询。常规业务优先用 `api.db` 的仓库。

## 方法

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `api.database.db()` | 无 | `object` | 当前数据库句柄；处于事务中时返回该事务。 |
| `api.database.prepare()` | `sql: string` | `{ get, all, run }` | 预编译一条语句，参数按顺序传入。 |
| `api.database.exec()` | `sql: string` | `Promise<void>` | 执行多条语句，用 `;` 分隔。 |
| `api.database.transaction()` | `callback: (tx) => Promise<any>` | `Promise<any>` | 在事务中执行，回调参数是同样带 `prepare` / `exec` 的句柄。 |
| `api.database.type()` | 无 | `string` | `sqlite`、`mysql` 或 `postgres`。 |
| `api.database.ready()` | 无 | `boolean` | 数据库是否已初始化。 |

示例：

```js
const row = await api.database.prepare('SELECT * FROM users WHERE user_id = ?').get(userId);
const rows = await api.database.prepare('SELECT * FROM users WHERE created_at > ?').all(ts);
await api.database.prepare('INSERT INTO logs (msg) VALUES (?)').run('hello');

await api.database.transaction(async (tx) => {
  await tx.prepare('INSERT INTO logs (msg) VALUES (?)').run('a');
  await tx.prepare('INSERT INTO logs (msg) VALUES (?)').run('b');
});
```

- `get()` 返回一行或 `null`；`all()` 返回行数组；`run()` 返回 `{ changes, lastInsertRowid }`。
- 参数用 `?` 占位，不要拼接字符串。BigInt 与超过安全整数的数字会按十进制字符串传参。
- `db()`、`prepare()`、`exec()` 会优先使用当前事务，不会另开连接；需要回滚时请用 `transaction()`。
- `exec(sql)` 会按 `;` 切分语句并逐条执行，**单条失败会被忽略**，需要感知错误时请用 `prepare(...).run()`。
- 这是绕过 Repository 的逃生口，表结构变更要自己保证兼容；常规读写仍应优先使用 `api.db` 仓库，这样事务、时间字段和 ID 规整都由仓库统一处理。

## 示例：读取多张表

```js
const repo = api.db.currencyRepository;
await api.database.transaction(async (tx) => {
  const row = await tx.prepare('SELECT user_id, candles FROM currency WHERE user_id = ?').get(userId);
  const ok = await tx.prepare('UPDATE currency SET candles = candles - ? WHERE user_id = ? AND candles >= ?').run(5, userId, 5);
  if (!(ok.changes > 0)) throw new Error('insufficient candles');
  await repo.addCurrency(userId, 'hearts', 1); // 仓库自动复用当前事务
});
```