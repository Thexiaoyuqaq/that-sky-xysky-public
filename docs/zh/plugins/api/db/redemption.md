# redemptionRepository

[插件](../../README.md) › [API](../README.md) › [数据库](README.md)

兑换码。通过 `api.db.redemptionRepository` 访问。数据在 `redemption_codes`（码定义）与 `code_redemptions`（兑换记录）两张表。

## 方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getRedemptionCode` | `code` | 行或 `null` | 按兑换码查询**启用中**（`is_active = 1`）的定义 |
| `hasRedeemed` | `userId, code` | `boolean` | 该用户是否已兑换过这个码 |
| `redeemCode` | `userId, code, rewardGiven` | 无 | 写入兑换记录（忽略重复，`reward_given` 存 JSON）并把码的 `current_uses` 加 1 |
| `getRedemptionHistory` | `userId, limit = 50` | 数组 | 返回兑换历史（`code_redemptions.*` 加 `code_type, reward_type`），按 `redeemed_at` 倒序 |

## 字段说明

- `redemption_codes`：`code, code_type, reward_type, reward_data, max_uses, current_uses, is_active, expires_at, created_at`。
- `code_redemptions`：`id, user_id, code, redeemed_at, reward_given`。
- 重复兑换时 `redeemCode` 仍会把 `current_uses` 加 1；请先用 `hasRedeemed` 判断，或把调用放在同一事务中。
