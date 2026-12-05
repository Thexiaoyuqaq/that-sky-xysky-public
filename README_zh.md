<h1 align="center">XYSky 2.0</h1>

<p align="center">
  面向《Sky: Children of the Light》的 Node.js 游戏服务端
  <br>
  <sub>源码暂不公开。这个仓库放配置、静态数据和发行版说明。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-26-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 26">
  <img src="https://img.shields.io/badge/Express-5.x-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/WebSocket-ws-111111?style=flat-square&logo=websocket&logoColor=white" alt="WebSocket">
  <img src="https://img.shields.io/badge/Database-SQLite%20%7C%20MySQL%20%7C%20PostgreSQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQLite, MySQL and PostgreSQL">
  <img src="https://img.shields.io/badge/Cache-Memory%20%7C%20Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Memory and Redis cache">
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>中文</strong>
</p>

---

## 这是什么

XYSky 是一个 Sky 的服务端实现，跑在 Node.js 上。账号、登录、好友、聊天、商店、任务、活动、房间分配这些逻辑都在里面。客户端通过 HTTP 和 WebSocket 连它，实时联机交给单独的 UDP 服务。

- 默认 SQLite + 内存缓存，不用装数据库也能启动。
- 要长期跑可以换 MySQL 或 PostgreSQL，缓存换 Redis。
- 接口按文件拆开写，加功能不用维护一张大路由表。
- 商店、任务、活动这些内容在 `data/` 下，改数值不用碰代码。
- `plugins/` 可以挂自己的聊天过滤、连接日志之类的逻辑。

> 这是独立社区项目，和 thatgamecompany 没有隶属关系。客户端资源、部署方式和用途请自行确认是否合规。

## 快速开始

发行版已经打包了 Node.js，运行不需要另外安装。

1. 克隆仓库，拿到 `config/` 和 `data/`。
2. 从 [Releases](https://github.com/Thexiaoyuqaq/that-sky-xysky-public/releases) 下载对应平台的程序，解压到仓库目录。
3. 改掉 `config/config.yml` 里的 `jwt.secret`，换成至少 32 位的随机字符串。
4. 运行 `xysky.exe` 或 `./xysky-linux-x64`。

默认监听 `25565`。打开 <http://localhost:25565/> 返回 `{"message": "Hello Xiaoyu."}` 就说明正常。

本机跑通之后，要让外网客户端连进来，还需要准备两个域名、证书和反向代理。联机是另一套服务：

| 组件 | 作用 | 什么时候需要 |
| --- | --- | --- |
| XYSky | HTTP / WebSocket 业务接口 | 始终 |
| XYSKY UDP | 实时联机、房间、串线 | 要联机时 |
| QWD | 多房间分配和管理 | 有多个房间时 |

域名、Nginx 和客户端接入见 [公网部署](docs/zh/deployment.md)。UDP 部分见 [UDP 服务器](docs/zh/udp.md)。

详细步骤、HTTPS、数据库切换和排查见 [部署与启动](docs/zh/getting-started.md)。

## 文档

| 文档 | 内容 |
| --- | --- |
| [部署与启动](docs/zh/getting-started.md) | 环境要求、目录结构、第一次启动、排查 |
| [公网部署](docs/zh/deployment.md) | 域名、WebSocket 派生、Nginx、客户端接入 |
| [配置](docs/zh/configuration/README.md) | 服务、数据库、缓存、JWT、游戏参数、日志、模块配置 |
| [OAuth 登录](docs/zh/oauth/README.md) | 华为 OAuth、回调地址、登录与建号流程 |
| [静态内容](docs/zh/content.md) | `data/` 下改什么、怎么改 |
| [UDP 服务器](docs/zh/udp.md) | XYSKY UDP、QWD、ColorSky UDP 怎么配 |
| [插件](docs/zh/plugins/README.md) | 插件索引、编写指南、API、事件和示例 |

## 技术栈

| 用途 | 用的东西 |
| --- | --- |
| 运行时 | Node.js 26，CommonJS |
| HTTP | Express 5 |
| WebSocket | ws |
| 数据库 | Kysely + better-sqlite3 / mysql2 / pg |
| 缓存 | 内存缓存 / ioredis |
| 认证 | jsonwebtoken |
| 配置 | YAML + JSON/Lua |

## 当前状态

还在开发中。核心链路和大部分业务接口能用了。数据库、缓存、WebSocket、UDP 是分开的组件，可以各自改。

## 社区

感谢 [That Sky Project](https://github.com/that-sky-project)。这是玩家和开发者组成的独立社区，做 Sky 相关的引擎研究、Mod 工具和协议项目。XYSky 不是它的官方项目，用之前看一下对方仓库里的说明。

## 免责声明

XYSky 和相关项目都是独立社区项目，不是 thatgamecompany 或《Sky: Children of the Light》的官方产品。使用客户端、游戏资源、协议和本项目的风险由使用者自己承担。

## 许可证

[GNU Affero General Public License v3.0](LICENSE)

---

<p align="center">
  <sub>Made with ❤️ for the XYSKY 2.0 community</sub>
</p>
