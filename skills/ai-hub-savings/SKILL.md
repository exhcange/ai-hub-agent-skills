---
name: ai-hub-savings
version: "0.1.32"
description: Query flexible and fixed Savings products, principal, positions, interest and history. Preview and confirm subscriptions and redemptions with the merchant spot credentials.
---

# Savings

Use the merchant's spot or unified profile. Reads require READ. Operations require a trading-enabled main account with READ and SAVINGS. Do not request API credentials in chat. Prefer MCP. Use CLI only if MCP was unavailable before dispatch.

| Intent | MCP | CLI |
| --- | --- | --- |
| Compare products | savings_products | `ai-hub earn savings products --coin USDT --type FIXED --duration-days 30` |
| Product terms | savings_product | `ai-hub earn savings product --product-id 10086` |
| Principal by coin | savings_account | `ai-hub earn savings account` |
| Holdings | savings_positions | `ai-hub earn savings positions --coin USDT` |
| One holding | savings_position | `ai-hub earn savings position --product-id 10086 --fixed-order-id 7301` |
| Income | savings_income | `ai-hub earn savings income --coin USDT` |
| Paid interest | savings_income_history | `ai-hub earn savings income-history` |
| Completed subscriptions | savings_subscription_history | `ai-hub earn savings subscription-history` |
| Completed redemptions | savings_redemption_history | `ai-hub earn savings redemption-history` |
| Review subscription | savings_prepare_subscribe | `ai-hub earn savings subscribe --product-id 10086 --amount 50` |
| Review redemption | savings_prepare_redeem | `ai-hub earn savings redeem --product-id 10086 --fixed-order-id 7301` |
| Check outcome | savings_order | `ai-hub earn savings order --operation REDEEM --client-order-id <id>` |

Use exact coin suffixes and IDs from the selected profile. Omit fixedOrderId for flexible positions. Page from 1 with pageSize up to 50. Never infer zero assets from unavailable results. Use milliseconds and a half-open interval for startTime and endTime. Interval income covers paid interest only. Cumulative net excludes pending interest and subtracts deductions. Flexible paidIncome includes earlier holdings of the product. Holding APR reflects the currently visible product and can differ from the historical rate. Never add individual redemption limits that may share one locked balance. Keep coins separate.

## Money movement

1. Confirm the user's choice of product and amount or exact fixed holding. Flexible redemption requires amount. Fixed redemption requires fixedOrderId alone alongside productId and redeems the entire holding. Never infer consent from a request to compare rates.
2. Prepare once. This saves a server quote without moving funds. Show profile, operation, IDs, coin, amount, clientOrderId, expiry and terms. Display APR as a decimal converted to percent. Include projected balance and income when available. Tiered estimates can be unavailable. Never treat missing estimates as zero or guaranteed returns. For redemption show deductions, net amount and estimated arrival.
3. Stop for a **new explicit user confirmation**. Only then use confirm_action with confirmationId and userConfirmation, or `ai-hub confirm --confirmation-id <id> --user-confirmation <new-message>`. Follow the returned expiry. A ten-minute quote allows up to 595 seconds for confirmation. Shorter quotes expire five seconds before the server deadline. Changed terms or an expired quote require a fresh preview and fresh consent.
4. Only SUCCESS means completed. On PROCESSING, timeout or unknown outcome use savings_order with the original clientOrderId and SUBSCRIBE or REDEEM. Never retry through another tool or profile. Do not create a new operation while unresolved. Report FAILED, REJECTED or EXPIRED explicitly. Savings reservations remain blocked until a terminal order lookup, even beyond the seven-day spot retention period.

See [preflight](references/preflight.md) and [error handling](references/openapi-error-diagnosis.md).
