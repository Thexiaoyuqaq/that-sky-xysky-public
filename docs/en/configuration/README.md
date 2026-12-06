# Configuration

[Docs](../../README.md) › Configuration

The server reads four config files at startup:

| File | Contents | Reference |
| --- | --- | --- |
| `config/config.yml` | Server, database, JWT, game settings | [config.yml](config.md) |
| `config/cache.yml` | Cache | [cache.yml](cache.md) |
| `config/module.yml` | `udp`, `cdn`, `mqtt`, `contentModeration` | [module.yml](module.md) |
| `config/oauth.yml` | Huawei / Steam sign-in and linking | [oauth.yml](oauth.md) |

## Applying changes

- **Settings read per request**, such as OAuth, CDN, and UDP addresses: save the YAML, then [reload from a plugin](../plugins/api/config.md#reloading) or restart the server. Saving the file alone does not apply changes.
- **Resources initialized at startup**, such as listeners, database connections, and Redis: restart the server. Reload rereads the configuration but does not recreate these resources.

## Upgrading from an older version

At startup the server fills in missing `udp`, `cdn`, `mqtt`, and `contentModeration` keys in `config/module.yml` from the old `config.yml`. Values already in `module.yml` take precedence. Existing files are backed up before being rewritten, and legacy sections are removed from `config.yml` only after the migration is on disk. Default `module.yml` and `oauth.yml` files are also generated only at startup.

## Before going public

- Replace `jwt.secret`.
- Enable HTTPS, or put the server behind a trusted reverse proxy.
- Do not expose MySQL, PostgreSQL or Redis to the internet.
- Use a dedicated database account with a strong password.
- Enable content moderation if you need it, and deploy the moderation service.
- Do not leave `udp.fallback` at `127.0.0.1`.
- If you use Huawei sign-in, replace `clientSecret` and `redirectUri` in `config/oauth.yml`; do not keep the official capture domain.
- If you use Steam sign-in, `steam.realm` / `steam.redirectUri` derive from the request Host by default; set both explicitly when the public domain differs from the request Host.
