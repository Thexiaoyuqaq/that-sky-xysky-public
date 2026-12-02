# 公网部署

[文档](../README.md) › 公网部署

本机 `curl` 能通之后，要让外面的客户端连进来，还差三件事：域名、证书、反向代理。这一页只讲这些。联机部分在 [UDP 服务器](udp.md)。

## 先准备两个域名

游戏客户端访问 HTTP 用主域名，访问 WebSocket 用另一个域名。WebSocket 域名不需要单独配置，客户端会从主域名派生出来：在 `live` 后面插入 `ws.`。

官方的对应关系是：

```text
HTTP   live.radiance.thatgamecompany.com
WS     live.ws.radiance.thatgamecompany.com
```

假设你的主域名是 `live.abc.cn`，那还需要准备 `live.ws.abc.cn`。两个域名都要解析到服务器，都要能走 HTTPS。

只配主域名的话，登录可能成功，但联机会失败。

## 证书

客户端会校验证书，自签证书不行。用 Let's Encrypt 或商业证书，覆盖两个域名。

如果证书交给 Nginx，XYSky 本身继续跑 HTTP 就行，证书文件放不放 `data/ssl/` 都无所谓。只有让 XYSky 自己处理 HTTPS 时，才需要把证书放到 `data/ssl/fullchain.pem` 和 `data/ssl/privkey.key`。

## 让 XYSky 只监听本机

有反向代理时，XYSky 不用直接暴露到公网：

```yaml
server:
  host: "127.0.0.1"
  type: "http"
  http:
    port: 25565
```

顺便把 `game.socialFeed.uri` 改成你的主域名，不然分享出去的地址还是默认值。

## Nginx 反向代理

两个域名可以放在同一个 server 块里，转发到同一个端口：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name live.abc.cn live.ws.abc.cn;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name live.abc.cn live.ws.abc.cn;

    ssl_certificate     /etc/letsencrypt/live/live.abc.cn/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/live.abc.cn/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:25565;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 600s;
    }
}
```

WebSocket 靠 `Upgrade` 和 `Connection` 两个头转发。漏掉这两个，HTTP 接口正常，但 WebSocket 一直连不上。

用 Caddy 的话不用写这么长，它会自动处理证书和 WebSocket 转发：

```caddyfile
live.abc.cn, live.ws.abc.cn {
    reverse_proxy 127.0.0.1:25565
}
```

## 验证

```bash
curl -I https://live.abc.cn/
curl -I https://live.ws.abc.cn/
```

两个都要能正常返回。如果第二个报证书错误或 404，先别急着开客户端。

## 客户端怎么连过来

### Windows

改游戏目录下的 `data/AppInfo.tgc`。这是纯文本文件，第 2 行是服务器域名：

```text
live.radiance.thatgamecompany.com
```

改成你的主域名，比如：

```text
live.abc.cn
```

只改这一行。WebSocket 域名不用填，客户端自己派生。改完把游戏完全退出再启动。

### Android / iOS

移动端改不了 `AppInfo.tgc`，一般用社区的启动器重定向域名，或者改包后重新签名。具体操作看对应工具的文档，这里不展开。

### 本地调试

只想在本机试的时候，可以用 ssl-patch 这类客户端 mod 把域名指到 `127.0.0.1`，配合自签证书或者明文 HTTP：

https://github.com/that-sky-project/that-sky-patch-ssl

这个只适合调试。正式部署还是走上面的域名加证书方案。

## 常见问题

**聊天发不出去**

聊天走 WebSocket。先确认 `live.ws.abc.cn` 能访问、证书覆盖了它，Nginx 也转发了 `Upgrade` 和 `Connection`。HTTP 接口正常但聊天失败，基本都是这里的问题。

**登录能过，进不了联机**

先查 `live.ws.` 域名有没有解析、证书是不是也覆盖了它。这是最常见的原因。

**WebSocket 握手返回 400 或 502**

Nginx 没转发 `Upgrade` / `Connection` 头，或者 `map` 没写在 `http` 块里。

**客户端报 SSL 错误**

证书不受信任，或者证书上的域名和客户端填的域名对不上。自签证书一定会报。

**客户端一直转圈**

确认客户端改的是 HTTP 域名，不是 WebSocket 域名。派生是客户端自己做的。
