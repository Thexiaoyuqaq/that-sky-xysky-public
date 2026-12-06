# 部署与启动

[文档](../README.md) › 部署与启动

## 需要什么

- Windows 10 以上，或 Linux x64
- 用发行版程序，不需要装 Node.js
- 可选：MySQL 8+、PostgreSQL 14+、Redis 6+

默认配置用 SQLite 和内存缓存，上面这些都可以不装。

## 目录结构

程序需要和 `config/`、`data/` 放在同一层：

```text
that-sky-xysky-public/
├── xysky.exe              # Windows
├── xysky-linux-x64        # Linux
├── config/
│   ├── config.yml
│   ├── cache.yml
│   ├── module.yml         # udp / cdn / mqtt / 内容审核
│   └── oauth.yml          # 华为 / Steam 登录与绑定
├── data/
│   ├── db/                # SQLite 数据库，第一次启动时生成
│   ├── server/            # 商店、任务、Buff 等
│   ├── events/            # 活动时间表
│   ├── clients/           # 客户端定义
│   └── ssl/               # HTTPS 证书
└── plugins/
```

`data/db/` 一开始可能不存在，SQLite 会在启动时自己建。

## 下载和放置

1. 克隆仓库，主要是为了拿到 `config/` 和 `data/`：

   ```bash
   git clone https://github.com/Thexiaoyuqaq/that-sky-xysky-public.git
   ```

2. 到 [Releases](https://github.com/Thexiaoyuqaq/that-sky-xysky-public/releases) 下载对应平台的压缩包。

3. 解压到仓库目录里。最后应该是 `xysky.exe` 和 `config/` 并排，而不是套一层文件夹。

## 启动前先改 JWT 密钥

`config/config.yml` 里的 `jwt.secret` 现在是仓库自带的示例值，必须换掉。随便生成一个至少 32 位的字符串：

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

没装 Node.js 的话，用别的方式生成十六进制随机串也行。

```yaml
jwt:
  secret: "换成你自己的随机串"
  expiresIn: "7d"
```

`expiresIn` 是登录令牌有效期，默认 7 天。想改就按 `1h`、`30d` 这种格式写。

## 启动

Linux：

```bash
chmod +x xysky-linux-x64
./xysky-linux-x64
```

Windows：

```bat
xysky.exe
```

也可以直接双击。想看日志的话还是在命令行里运行比较方便。

## 确认起来了

默认监听 `0.0.0.0:25565`，用浏览器或 curl 访问：

```bash
curl http://localhost:25565/
```

返回：

```json
{ "message": "Hello Xiaoyu." }
```

能看到这个就说明 HTTP 服务正常，数据库和静态数据也加载完了。

## 默认端口和地址

| 项目 | 默认值 |
| --- | --- |
| HTTP | `0.0.0.0:25565` |
| HTTPS | `0.0.0.0:25566` |
| 玩家 WebSocket | `ws://localhost:25565/account/ws` |
| SQLite 文件 | `data/db/sky.db` |
| UDP | `config/module.yml` 里的 `udp.uri` |

## 开 HTTPS

1. 把证书放到 `data/ssl/fullchain.pem`，私钥放到 `data/ssl/privkey.key`。路径可以在配置里改。
2. 把 `server.type` 改成 `https`。想同时开 HTTP 和 HTTPS 就写 `"http,https"`。

具体键见 [配置](configuration/README.md) 里的服务部分。公网部署建议交给反向代理，域名和 Nginx 配置见 [公网部署](deployment.md)。

## 换数据库或缓存

默认不用动。要换 MySQL、PostgreSQL 或 Redis，见 [配置](configuration/README.md)。

## 常见问题

**端口被占用**

改 `server.http.port`，或者先找出占用 25565 的程序。Linux 下可以 `ss -ltnp | grep 25565`。

**启动后立刻退出**

先在命令行里跑，看输出的报错。常见原因是配置 YAML 格式错了、数据库连不上、证书路径不对。

**客户端连不上**

确认客户端填的地址和端口跟服务端一致。公网部署还要确认防火墙放行了 HTTP 端口和 UDP 端口。UDP 是单独的服务器，见 [UDP 服务器](udp.md)。

**SQLite 报错说数据库被锁**

同一个 `sky.db` 不要同时开多个服务实例。要多实例就用 MySQL 或 PostgreSQL。
