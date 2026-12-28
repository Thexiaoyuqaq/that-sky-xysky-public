# redemptionRepository

[Plugins](../../README.md) › [API](../README.md) › [Database](README.md)

Redemption codes. Access with `api.db.redemptionRepository`. Data in `redemption_codes` (definitions) and `code_redemptions` (history).

## Methods

| Method | Parameters | Returns | Description |
| --- | --- | --- | --- |
| `getRedemptionCode` | `code` | Row or `null` | Look up an **active** (`is_active = 1`) code definition |
| `hasRedeemed` | `userId, code` | `boolean` | Whether the user already redeemed the code |
| `redeemCode` | `userId, code, rewardGiven` | Nothing | Insert a redemption row (ignore duplicate, `reward_given` as JSON) and increment `current_uses` by 1 |
| `getRedemptionHistory` | `userId, limit = 50` | Array | Redemption history (`code_redemptions.*` plus `code_type, reward_type`), newest first by `redeemed_at` |

## Fields

- `redemption_codes`: `code, code_type, reward_type, reward_data, max_uses, current_uses, is_active, expires_at, created_at`.
- `code_redemptions`: `id, user_id, code, redeemed_at, reward_given`.
- A duplicate `redeemCode` call still increments `current_uses`; check `hasRedeemed` first or run both in one transaction.
