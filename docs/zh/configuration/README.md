# 配置

[文档](../../README.md) › 配置

服务启动时会读取四个配置文件：

| 文件 | 内容 | 说明 |
| --- | --- | --- |
| `config/config.yml` | 服务、数据库、JWT、游戏参数 | [config.yml](config.md) |
| `config/cache.yml` | 缓存 | [cache.yml](cache.md) |
| `config/module.yml` | `udp`、`cdn`、`mqtt`、`contentModeration` | [module.yml](module.md) |
| `config/oauth.yml` | 第三方 OAuth 登录 | [oauth.yml](oauth.md) |

改完重启生效。如果 `config/module.yml` 或 `config/oauth.yml` 不存在，启动时会按默认值生成。

> 旧版本的 `udp`、`cdn`、`mqtt`、`contentModeration` 写在 `config.yml` 里。新版本启动时会把这些段自动迁移到 `config/module.yml`，然后从 `config.yml` 删除（写入前分别生成 `module.yml.bak` / `config.yml.bak`）；之后以 `module.yml` 为准。

## 上线前检查

- 换掉 `jwt.secret`。
- 公网部署开 HTTPS，或者放在可信反向代理后面。
- MySQL、PostgreSQL、Redis 不要直接暴露到公网。
- 数据库用单独的账号，密码别用默认的。
- 按需打开内容审核，并部署对应的审核服务。
- `udp.fallback` 别留 `127.0.0.1`。
- 要用华为登录时，`config/oauth.yml` 的 `clientSecret` 和 `redirectUri` 必须换成自己的，不要沿用官方抓包里的域名。
