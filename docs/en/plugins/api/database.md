# database

[Plugins](../README.md) › [API](README.md) › database

`api.database` runs queries on the live connection for cases the repositories do not cover. Prefer `api.db` repositories for normal business logic.

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `api.database.db()` | None | `object` | The active database handle; returns the current transaction when inside one. |
| `api.database.prepare()` | `sql: string` | `{ get, all, run }` | Compiles one statement; pass parameters in order. |
| `api.database.exec()` | `sql: string` | `Promise<void>` | Executes multiple statements separated by `;`. |
| `api.database.transaction()` | `callback: (tx) => Promise<any>` | `Promise<any>` | Runs the callback in a transaction; `tx` exposes the same `prepare` / `exec`. |
| `api.database.type()` | None | `string` | `sqlite`, `mysql`, or `postgres`. |
| `api.database.ready()` | None | `boolean` | Whether the database is initialized. |

Example:

```js
const row = await api.database.prepare('SELECT * FROM users WHERE user_id = ?').get(userId);
const rows = await api.database.prepare('SELECT * FROM users WHERE created_at > ?').all(ts);
await api.database.prepare('INSERT INTO logs (msg) VALUES (?)').run('hello');

await api.database.transaction(async (tx) => {
  await tx.prepare('INSERT INTO logs (msg) VALUES (?)').run('a');
  await tx.prepare('INSERT INTO logs (msg) VALUES (?)').run('b');
});
```

- `get()` returns one row or `null`; `all()` returns an array; `run()` returns `{ changes, lastInsertRowid }`.
- Use `?` placeholders instead of string concatenation. BigInt and unsafe integers are passed as decimal strings.
- `db()`, `prepare()`, and `exec()` reuse the ambient transaction instead of opening another connection. Use `transaction()` when you need rollback.
- `exec(sql)` splits by `;` and runs each statement, **ignoring individual failures**; use `prepare(...).run()` when you need to see errors.
- This is an escape hatch around the repositories; keep your schema changes compatible. Prefer `api.db` repositories for regular reads and writes so transactions, time fields and ID normalization stay consistent.

## Example: reading several tables

```js
const repo = api.db.currencyRepository;
await api.database.transaction(async (tx) => {
  const row = await tx.prepare('SELECT user_id, candles FROM currency WHERE user_id = ?').get(userId);
  const ok = await tx.prepare('UPDATE currency SET candles = candles - ? WHERE user_id = ? AND candles >= ?').run(5, userId, 5);
  if (!(ok.changes > 0)) throw new Error('insufficient candles');
  await repo.addCurrency(userId, 'hearts', 1); // repositories reuse the current transaction
});
```