# Public deployment

[Docs](../README.md) › Public deployment

Once `curl` works locally, letting real clients connect takes three more things: domains, a certificate and a reverse proxy. This page covers those. Multiplayer is in [UDP servers](udp.md).

## Two domains

The client uses one domain for HTTP and another for WebSocket. The WebSocket domain is not configured separately; the client derives it from the main domain by inserting `ws.` after `live`.

The official pair looks like this:

```text
HTTP   live.radiance.thatgamecompany.com
WS     live.ws.radiance.thatgamecompany.com
```

If your main domain is `live.abc.cn`, you also need `live.ws.abc.cn`. Both have to resolve to your server and both have to work over HTTPS.

With only the main domain, login may succeed but multiplayer will fail.

## Certificate

The client validates the certificate, so a self-signed one will not work. Use Let's Encrypt or a commercial certificate that covers both domains.

If Nginx terminates TLS, XYSky can keep running plain HTTP and does not need the certificate files. Only put them in `data/ssl/fullchain.pem` and `data/ssl/privkey.key` when XYSky handles HTTPS itself.

## Keep XYSky on localhost

With a reverse proxy, XYSky does not need to be exposed directly:

```yaml
server:
  host: "127.0.0.1"
  type: "http"
  http:
    port: 25565
```

Also change `game.socialFeed.uri` to your main domain, otherwise shared links still point at the default.

## Nginx

Both domains can share one server block and proxy to the same port:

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

WebSocket needs the `Upgrade` and `Connection` headers. Without them, HTTP endpoints work but WebSocket never connects.

With Caddy, certificate handling and WebSocket forwarding are automatic:

```caddyfile
live.abc.cn, live.ws.abc.cn {
    reverse_proxy 127.0.0.1:25565
}
```

## Verify

```bash
curl -I https://live.abc.cn/
curl -I https://live.ws.abc.cn/
```

Both should return normally. If the second one has a certificate error or returns 404, fix that before touching the client.

## Pointing the client at your server

### Windows

Edit `data/AppInfo.tgc` in the game folder. It is plain text, and line 2 is the server domain:

```text
live.radiance.thatgamecompany.com
```

Replace it with your main domain:

```text
live.abc.cn
```

Change only that line. Leave the WebSocket domain out; the client derives it. Fully quit the game and start it again.

### Android / iOS

Mobile clients cannot edit `AppInfo.tgc`. The usual options are a community launcher that redirects the domain, or repacking and re-signing the app. Follow the docs for whichever tool you use; this page does not cover the steps.

### Local testing

For local testing, an ssl-patch style client mod can point the domain at `127.0.0.1`, with a self-signed certificate or plain HTTP:

https://github.com/that-sky-project/that-sky-patch-ssl

This is for debugging only. Real deployments should use the domain and certificate setup above.

## Troubleshooting

**Chat messages do not send**

Chat goes over WebSocket. Check that `live.ws.abc.cn` resolves, that the certificate covers it, and that Nginx forwards `Upgrade` and `Connection`. If HTTP endpoints work but chat does not, this is almost always the cause.

**Login works, multiplayer does not**

Check that the `live.ws.` domain resolves and that the certificate covers it. This is the most common cause.

**WebSocket handshake returns 400 or 502**

Nginx is not forwarding `Upgrade` / `Connection`, or the `map` block is outside the `http` block.

**Client reports an SSL error**

The certificate is untrusted, or its domain does not match the one in the client. A self-signed certificate always fails.

**Client hangs**

Make sure the client was pointed at the HTTP domain, not the WebSocket domain. The client does the derivation itself.
