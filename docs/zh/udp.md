# UDP 服务器

[文档](../README.md) › UDP 服务器

XYSky 本体只处理 HTTP 和 WebSocket。游戏里的实时联机、房间、串线走 UDP，由单独的服务处理。

这一页涉及三个东西，先分清楚：

- **XYSky**：本仓库这套服务，负责账号、HTTP 接口和 WebSocket。
- **XYSKY UDP**：UDP 房间服务器，一个节点提供一个房间，独立模式最多 8 人。
- **QWD**：房间分配器，管理多个 XYSKY UDP 节点，按需分配房间。

另外还有一个 **ColorSky UDP**，是另一套用 Rust 写的实现，定位不太一样，后面单独说。

## 两种部署方式

### 有 QWD

适合多房间、多节点。流程是：

1. XYSKY UDP 节点启动，通过 WebSocket 连上 QWD，注册自己的公网 UDP 地址。
2. XYSky 需要房间时，请求 QWD 的 `/allocate`。
3. QWD 返回一个可用节点的地址。
4. 客户端连那个节点。

### 没有 QWD

只跑一个 XYSKY UDP 节点，它自己就是房间服务器，最多 8 人。XYSky 直接把客户端指向这个 UDP 地址。

小规模用这个就够了，配置也简单。

## XYSky 这边怎么配

`config/module.yml`：

```yaml
udp:
  uri: "https://thatroom.thatskyproject.cn/allocate"
  fallback: "203.0.113.42:19133"
```

`udp.uri` 填什么取决于有没有 QWD：

| 部署方式 | `udp.uri` |
| --- | --- |
| 有 QWD | QWD 的 HTTP(S) `/allocate` 地址 |
| 没有 QWD | XYSKY UDP 节点的公网 `IP:端口` |

`fallback` 是 QWD 没房间或者连不上时返回给客户端的地址。填一个真实能连的节点。本机测试可以写 `127.0.0.1:201`，线上别这么写。

## XYSKY UDP 怎么配

XYSKY UDP 是独立项目：

https://github.com/that-sky-project/that-sky-xysky-udp-team

它用 Node.js 写，基于 ENet，面向 Sky 34.5 客户端协议。房间管理、串线（`MoveGame`）、房间迁移、快照这些逻辑比较完整。

### 安装和启动

需要 Node.js 20 以上、npm，以及 C++ 编译环境。ENet 是原生模块，Linux 装 `build-essential` 和 Python 3，Windows 装 Visual Studio Build Tools 里的“使用 C++ 的桌面开发”。

```bash
git clone https://github.com/that-sky-project/that-sky-xysky-udp-team.git
cd that-sky-xysky-udp-team
npm install
npm start
```

### 有 QWD

UDP 节点的 `config.yml`：

```yaml
qwd:
  url: "wss://thatroom.thatskyproject.cc"

room:
  public_uri: "203.0.113.42:19133"
```

- `qwd.url`：QWD 的 WebSocket 地址，注意不是 `/allocate` 的 HTTP 地址。
- `room.public_uri`：这个节点给客户端用的 UDP 地址。不一定是本地监听地址，填客户端实际能连上的那个。

节点启动后会自己连 QWD 并注册。之后 XYSky 从 `/allocate` 拿到的就是这些注册过的地址。

### 没有 QWD

把 `qwd.url` 留空：

```yaml
qwd:
  url: ""

room:
  public_uri: "203.0.113.42:19133"
```

这样节点不再连 QWD，直接作为独立房间服务器运行。XYSky 那边把 `udp.uri` 填成同一个公网地址：

```yaml
udp:
  uri: "203.0.113.42:19133"
```

不用 `/allocate`，也不用注册。

`room.public_uri` 是最容易填错的一项，它必须是客户端能连上的地址：

| 填什么 | 结果 |
| --- | --- |
| `0.0.0.0:19133` | 客户端连不上 |
| `127.0.0.1:19133` | 只有本机能连 |
| `192.168.1.5:19133` | 内网地址，公网客户端连不上 |
| `203.0.113.42:19133` | 正确：公网 IP + 端口 |

有 NAT 或云主机时填公网 IP，不是本地监听地址。

## 两个容易搞混的地址

| 配置 | 在哪 | 是什么 |
| --- | --- | --- |
| `udp.uri` | XYSky 的 `config/module.yml` | 有 QWD 时是 `/allocate` 的 HTTP 地址；没有 QWD 时是 UDP 地址 |
| `qwd.url` | XYSKY UDP 的 `config.yml` | QWD 的 WebSocket 地址 |
| `room.public_uri` | XYSKY UDP 的 `config.yml` | 节点对客户端开放的公网 UDP 地址 |

最常见的问题就是 `udp.uri` 和 `qwd.url` 填反了。一个走 HTTP，一个走 WebSocket，不能混。

## QWD 怎么部署

QWD 也是独立项目：

https://github.com/that-sky-project/that-sky-xysky-udp-room-authority

它负责记录哪些 UDP 节点在线、每个节点还有没有空位，以及把新玩家分到哪个房间。

QWD 也是 Node 项目，装好依赖编译后启动：

```bash
git clone https://github.com/that-sky-project/that-sky-xysky-udp-room-authority.git
cd that-sky-xysky-udp-room-authority
npm install
npm run build
npm start
```

默认监听 `1131`，分配接口是 `/allocate`。房间数、超时、并发这些参数在它自己的 `config.yml` 里，按仓库说明调。

QWD 的 WebSocket 如果走域名，反向代理时同样要转发 `Upgrade` 和 `Connection` 头，和 XYSky 的配置一样。

## ColorSky UDP

仓库：

https://github.com/that-sky-project/that-sky-colorsky-udp

ColorSky UDP 用 Rust 写，也是 ENet，带 CRC32 校验。它的思路更偏中继/转发，没有完整解析 Sky 的协议字段。

也就是说，它能用，但和当前客户端的兼容性、房间行为可能和 XYSKY UDP 不一样。需要完整的房间逻辑和协议校验时用 XYSKY UDP；只是想要一个轻量的 Rust 转发层，可以看看它。

默认监听 `0.0.0.0:5413`，监听地址和端口可以用命令行参数或 `config.toml` 改。

## 对比

| | 有 QWD | 没有 QWD |
| --- | --- | --- |
| 需要 QWD | 是 | 否 |
| XYSky `udp.uri` | `https://.../allocate` | `IP:端口` |
| UDP 节点 `qwd.url` | `wss://...` | `""` |
| UDP 节点 `room.public_uri` | 公网 UDP `IP:端口` | 公网 UDP `IP:端口` |
| 房间数 | 多节点，动态分配 | 一个节点一个房间，最多 8 人 |
| 适合 | 正式服、多房间 | 测试、小规模 |

## 看节点状态

XYSKY UDP 节点自带只读 HTTP 接口：

```text
/health   /rooms   /players   /levels
/move/targets   /move/pending
/metrics
```

`/metrics` 是 Prometheus 格式。这些接口没有鉴权，不要暴露到公网，只给本机或内网访问。

## 排查

**客户端一直连不上房间**

先看 XYSky 日志里 `/allocate` 有没有返回地址。没有的话检查 `udp.uri` 和 QWD 是否可达。

**QWD 里看不到节点**

检查 UDP 节点的 `qwd.url` 是不是 WebSocket 地址，以及节点到 QWD 的网络通不通。

**分配到了地址但连不上**

`room.public_uri` 填错了。它必须是客户端能访问的地址，不是容器内网或者本机回环。防火墙也要放行对应的 UDP 端口。
