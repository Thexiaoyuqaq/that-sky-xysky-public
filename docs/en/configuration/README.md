# Configuration

[Docs](../../README.md) › Configuration

The server reads four config files at startup:

| File | Contents | Reference |
| --- | --- | --- |
| `config/config.yml` | Server, database, JWT, game settings | [config.yml](config.md) |
| `config/cache.yml` | Cache | [cache.yml](cache.md) |
| `config/module.yml` | `udp`, `cdn`, `mqtt`, `contentModeration` | [module.yml](module.md) |
| `config/oauth.yml` | Third-party OAuth sign-in | [oauth.yml](oauth.md) |

Restart after changing any of them. If `config/module.yml` or `config/oauth.yml` is missing, it is generated with the defaults at startup.

> Older versions kept `udp`, `cdn`, `mqtt` and `contentModeration` in `config.yml`. On startup they are migrated into `config/module.yml` and then removed from `config.yml` (a `module.yml.bak` / `config.yml.bak` backup is written first); `module.yml` wins from then on.

## Before going public

- Replace `jwt.secret`.
- Enable HTTPS, or put the server behind a trusted reverse proxy.
- Do not expose MySQL, PostgreSQL or Redis to the internet.
- Use a dedicated database account with a strong password.
- Enable content moderation if you need it, and deploy the moderation service.
- Do not leave `udp.fallback` at `127.0.0.1`.
- If you use Huawei sign-in, replace `clientSecret` and `redirectUri` in `config/oauth.yml`; do not keep the official capture domain.
