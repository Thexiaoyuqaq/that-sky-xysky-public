<h1 align="center">XYSky 2.0</h1>

<p align="center">
  A Node.js game server for <em>Sky: Children of the Light</em>
  <br>
  <sub>The source is not public yet. This repo holds the config, static data and release notes.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-26-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 26">
  <img src="https://img.shields.io/badge/Express-5.x-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/WebSocket-ws-111111?style=flat-square&logo=websocket&logoColor=white" alt="WebSocket">
  <img src="https://img.shields.io/badge/Database-SQLite%20%7C%20MySQL%20%7C%20PostgreSQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQLite, MySQL and PostgreSQL">
  <img src="https://img.shields.io/badge/Cache-Memory%20%7C%20Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Memory and Redis cache">
</p>

<p align="center">
  <strong>English</strong> · <a href="README_zh.md">中文</a>
</p>

---

## What it is

XYSky is a server implementation for Sky, written in Node.js. Accounts, login, friends, chat, shops, quests, events and room allocation all live in one process. The client talks to it over HTTP and WebSocket. Real-time multiplayer is handled by a separate UDP server.

- It runs on SQLite and an in-memory cache by default, so no database setup is needed.
- For long-running deployments you can switch to MySQL or PostgreSQL, and use Redis for cache.
- Endpoints are split by file, so there is no big route table to maintain.
- Shops, quests and events are under `data/`. Changing values does not require touching code.
- `plugins/` is there for chat filters, connection logging and similar logic.

> This is an independent community project, not affiliated with thatgamecompany. Check that your client resources, deployment and usage are allowed in your situation.

## Quick start

The release binary bundles Node.js, so you do not need to install it.

1. Clone the repo to get `config/` and `data/`.
2. Download the binary from [Releases](https://github.com/Thexiaoyuqaq/that-sky-xysky-public/releases) and extract it into the repo folder.
3. Replace `jwt.secret` in `config/config.yml` with a random string of at least 32 characters.
4. Run `xysky.exe` or `./xysky-linux-x64`.

It listens on `25565` by default. Open <http://localhost:25565/> and you should get `{"message": "Hello Xiaoyu."}`.

Once it runs locally, exposing it to real clients takes two domains, a certificate and a reverse proxy. Multiplayer is a separate service:

| Component | Role | When you need it |
| --- | --- | --- |
| XYSky | HTTP / WebSocket game endpoints | Always |
| XYSKY UDP | Real-time rooms and player transfer | When you need multiplayer |
| QWD | Allocating rooms across nodes | When you have multiple rooms |

Domain setup, Nginx and client configuration are in [Public deployment](docs/en/deployment.md). UDP is covered in [UDP servers](docs/en/udp.md).

Full steps, HTTPS, database switching and troubleshooting are in [Getting started](docs/en/getting-started.md).

## Docs

| Doc | What's in it |
| --- | --- |
| [Getting started](docs/en/getting-started.md) | Requirements, folder layout, first run, troubleshooting |
| [Public deployment](docs/en/deployment.md) | Domains, WebSocket derivation, Nginx, client setup |
| [Configuration](docs/en/configuration/README.md) | Server, database, cache, JWT, game settings, logging, modules |
| [OAuth sign-in](docs/en/oauth/README.md) | Huawei OAuth, callback, login and account creation |
| [Static content](docs/en/content.md) | What is under `data/` and how to edit it |
| [UDP servers](docs/en/udp.md) | XYSKY UDP, QWD and ColorSky UDP setup |
| [Plugins](docs/en/plugins/README.md) | Index, writing guide, API, events and examples |

## Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js 26, CommonJS |
| HTTP | Express 5 |
| WebSocket | ws |
| Database | Kysely + better-sqlite3 / mysql2 / pg |
| Cache | In-memory cache / ioredis |
| Auth | jsonwebtoken |
| Config | YAML + JSON/Lua |

## Status

Still in development. The core pipeline and most game endpoints work. Database, cache, WebSocket and UDP are separate components, so they can be changed independently.

## Community

Thanks to [That Sky Project](https://github.com/that-sky-project), an independent community of players and developers working on Sky engine research, mod tooling and protocol projects. XYSky is not an official project of that organization; read their repo notes before using their work.

## Disclaimer

XYSky and the related projects are independent community projects. They are not official products of thatgamecompany or *Sky: Children of the Light*. You are responsible for how you use the client, game resources, protocols and this project.

## License

[GNU Affero General Public License v3.0](LICENSE)

---

<p align="center">
  <sub>Made with ❤️ for the XYSKY 2.0 community</sub>
</p>
