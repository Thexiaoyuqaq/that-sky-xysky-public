# 配置

[文档](../../README.md) › 配置

服务启动时会读取四个配置文件：

| 文件 | 内容 | 说明 |
| --- | --- | --- |
| `config/config.yml` | 服务、数据库、JWT、游戏参数 | [config.yml](config.md) |
| `config/cache.yml` | 缓存 | [cache.yml](cache.md) |
| `config/module.yml` | `udp`、`cdn`、`mqtt`、`contentModeration` | [module.yml](module.md) |
| `config/oauth.yml` | Huawei / Steam 登录与绑定 | [oauth.yml](oauth.md) |

## 修改后如何生效

- **按请求读取的设置**，例如 OAuth、CDN 和 UDP 地址：保存 YAML 后，可由插件[重载配置](../plugins/api/config.md#重新加载)，也可以重启服务。仅保存文件不会自动生效。
- **启动时初始化的资源**，例如监听器、数据库连接和 Redis：改完需要重启。重载会重新读取配置，但不会重建这些资源。

## 从旧版本升级

启动时会把旧 `config.yml` 中的 `udp`、`cdn`、`mqtt`、`contentModeration` 补到 `config/module.yml`。已有的 `module.yml` 键优先，只回填缺失的键。改写现有文件前会备份；确认迁移结果已落盘后，才从 `config.yml` 移除旧段。`module.yml` 和 `oauth.yml` 的默认文件也只在启动时生成。

## 上线前检查

- 换掉 `jwt.secret`。
- 公网部署开 HTTPS，或者放在可信反向代理后面。
- MySQL、PostgreSQL、Redis 不要直接暴露到公网。
- 数据库用单独的账号，密码别用默认的。
- 按需打开内容审核，并部署对应的审核服务。
- `udp.fallback` 别留 `127.0.0.1`。
- 要用华为登录时，`config/oauth.yml` 的 `clientSecret` 和 `redirectUri` 必须换成自己的，不要沿用官方抓包里的域名。
- 要用 Steam 登录时，`steam.realm` / `steam.redirectUri` 默认按请求 Host 推导；公网域名和请求 Host 不一致时两项一起填写。
