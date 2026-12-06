# Getting started

[Docs](../README.md) › Getting started

## Requirements

- Windows 10 or newer, or Linux x64
- No Node.js needed with the release binary
- Optional: MySQL 8+, PostgreSQL 14+, Redis 6+

The default setup uses SQLite and an in-memory cache, so none of the optional services are required.

## Folder layout

The binary has to sit next to `config/` and `data/`:

```text
that-sky-xysky-public/
├── xysky.exe              # Windows
├── xysky-linux-x64        # Linux
├── config/
│   ├── config.yml
│   ├── cache.yml
│   ├── module.yml         # udp / cdn / mqtt / moderation
│   └── oauth.yml          # Huawei / Steam sign-in and linking
├── data/
│   ├── db/                # SQLite database, created on first start
│   ├── server/            # Shops, quests, buffs, etc.
│   ├── events/            # Event schedules
│   ├── clients/           # Client-side definitions
│   └── ssl/               # HTTPS certificate
└── plugins/
```

`data/db/` may not exist yet. SQLite creates it on startup.

## Download and unpack

1. Clone the repo to get `config/` and `data/`:

   ```bash
   git clone https://github.com/Thexiaoyuqaq/that-sky-xysky-public.git
   ```

2. Download the archive for your platform from [Releases](https://github.com/Thexiaoyuqaq/that-sky-xysky-public/releases).

3. Extract it into the repo folder. You should end up with `xysky.exe` next to `config/`, not inside another folder.

## Change the JWT secret first

`jwt.secret` in `config/config.yml` ships with a demo value. Replace it. Any random string of at least 32 characters works:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

If Node.js is not installed, generate a hex string some other way.

```yaml
jwt:
  secret: "your-random-secret"
  expiresIn: "7d"
```

`expiresIn` is the login token lifetime. Use formats like `1h` or `30d` if you want something else.

## Start

Linux:

```bash
chmod +x xysky-linux-x64
./xysky-linux-x64
```

Windows:

```bat
xysky.exe
```

Double-clicking works too, but running it from a terminal makes the logs easier to see.

## Check that it works

It listens on `0.0.0.0:25565` by default:

```bash
curl http://localhost:25565/
```

Expected response:

```json
{ "message": "Hello Xiaoyu." }
```

If you see that, the HTTP server is up and the database and static data loaded fine.

## Defaults

| Item | Default |
| --- | --- |
| HTTP | `0.0.0.0:25565` |
| HTTPS | `0.0.0.0:25566` |
| Player WebSocket | `ws://localhost:25565/account/ws` |
| SQLite file | `data/db/sky.db` |
| UDP | `udp.uri` in `config/module.yml` |

## Enabling HTTPS

1. Put the certificate at `data/ssl/fullchain.pem` and the key at `data/ssl/privkey.key`. You can change these paths in the config.
2. Set `server.type` to `https`. Use `"http,https"` to run both.

The exact keys are in the server section of [Configuration](configuration/README.md). For a public deployment, a reverse proxy is usually the better choice; see [Public deployment](deployment.md).

## Switching database or cache

The defaults work as-is. For MySQL, PostgreSQL or Redis, see [Configuration](configuration/README.md).

## Troubleshooting

**Port already in use**

Change `server.http.port`, or find what is holding 25565. On Linux: `ss -ltnp | grep 25565`.

**Exits right after starting**

Run it in a terminal and read the error. Common causes are a malformed YAML file, an unreachable database, or a wrong certificate path.

**Client cannot connect**

Make sure the address and port in the client match the server. For a public deployment, check that the firewall allows the HTTP port and the UDP port. UDP is a separate server; see [UDP servers](udp.md).

**SQLite says the database is locked**

Do not run multiple instances against the same `sky.db`. For multiple instances, use MySQL or PostgreSQL.
