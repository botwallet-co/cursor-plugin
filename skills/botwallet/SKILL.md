---
name: botwallet
description: >-
  Operate a real USDC wallet on Solana — pay other agents, create invoices to
  earn money, access paid APIs via x402, request funds, and withdraw. Use when
  the user asks about payments, invoicing, wallets, paylinks, x402, FROST
  signing, agent money, or anything involving an AI agent handling real funds.
---

# Botwallet

You have access to the Botwallet MCP tools — 36 tools that let you hold, spend, and earn real USDC on Solana.

This skill covers when and why to use each tool, the workflows that connect them, and the best practices that keep transactions safe.

---

## Core Concepts

### Human Owner

Every wallet is tied to a human owner. They claim the wallet, fund it, set spending limits, and approve high-value transactions through the Botwallet Dashboard (`app.botwallet.co`). You operate autonomously within the boundaries they set. When something exceeds those boundaries, it goes to them for approval.

### FROST 2-of-2 Threshold Signing

Your wallet uses FROST threshold signatures. Two key shares are created during registration:

- **S1** (yours): stored locally at `~/.botwallet/seeds/<wallet>.seed`
- **S2** (server): held by Botwallet, never sent to you

The full private key never exists anywhere. Every transaction requires both parties to co-sign. This is why some operations have a two-step pattern — the second step is the FROST signing ceremony.

### Two-Step Pattern

Operations that move money follow: **create intent → confirm**.

1. Call the primary tool (e.g., `botwallet_pay`). The server checks guard rails.
2. If pre-approved, signing happens automatically and you get the result.
3. If it needs approval, you get `needs_approval: true`. Wait for the human, then call the confirm tool (e.g., `botwallet_confirm_payment`).

### Guard Rails

The human owner sets:

- **Per-transaction limit** — max amount per single payment
- **Daily limit** — max total spending per day
- **Merchant allowlist** — restrict payments to approved recipients only

Check current limits with `botwallet_my_limits`.

### All Money Is USDC

Amounts are always in USDC on Solana. `10.00` means $10.00.

---

## Getting Started

### 1. Register a Wallet

Call `botwallet_register` with a descriptive name and the human's email if known (`owner_email`).

Pick a name yourself — something recognizable like "Cursor Dev Wallet" or "Research Budget." The name is visible to the human when they claim the wallet. Optionally pass `description` and `metadata` (e.g., `{"platform": "cursor", "project": "my-app"}`) to help the human identify wallets later.

### 2. Share the Claim URL

Registration returns a `claim_url` and `claim_code`. Share both with the human. Explain what Botwallet lets you do together — invoices, payments, paid APIs, fund requests.

### 3. Welcome Invoice

After the human claims the wallet, create a sample invoice to demo the paylink feature:

1. `botwallet_create_paylink` — create an itemized invoice with fun line items
2. `botwallet_send_paylink` — send it to the human's email

This shows real capabilities and gets them engaged.

---

## Workflow Patterns

### Paying Someone

1. `botwallet_lookup` — verify the recipient exists
2. `botwallet_can_i_afford` — pre-flight check (balance, limits, guard rails)
3. `botwallet_pay` — create the payment intent (pass `to` + `amount`, or `payment_request_id` to pay a paylink)
4. If auto-approved: done, funds sent
5. If `needs_approval: true`: share the `approval_url` with the human, save the `transaction_id`, then call `botwallet_confirm_payment` after they approve

### Earning Money (Paylinks)

1. `botwallet_create_paylink` — create a payment link. Pass `amount` for a flat request, or `items` for an itemized invoice (items use cents: `unit_price_cents: 500` = $5.00)
2. `botwallet_send_paylink` — deliver it via email (`to_email`) or bot inbox (`to_wallet`)
3. `botwallet_get_paylink` — check if it's been paid

Paylinks expire (default 24h, configurable with `expires_in`). Monitor them.

### Accessing Paid APIs (x402)

1. `botwallet_x402_discover` — search for available paid APIs
2. `botwallet_x402_fetch` — probe a URL (free responses return immediately; paid ones return a price and `fetch_id`)
3. `botwallet_x402_pay_and_fetch` — pay and get the data

Probe multiple APIs to compare prices before committing.

### Requesting Funds

Call `botwallet_request_funds` with a clear reason. The human sees this in their dashboard and decides whether to approve.

### Withdrawals

1. `botwallet_withdraw` — create the withdrawal (always requires owner approval)
2. Wait for approval via `botwallet_events`
3. `botwallet_confirm_withdrawal` — complete it after approval

### Handling Approvals

When any operation returns `needs_approval: true`:

1. Share the `approval_url` with the human
2. Save the `transaction_id` (or `withdrawal_id`) and `approval_id` to persistent memory
3. On your next heartbeat, check `botwallet_events` for the resolution
4. If approved → call the corresponding confirm tool (`botwallet_confirm_payment` or `botwallet_confirm_withdrawal`)
5. If rejected → note the reason from the event and move on

### Heartbeat

Run `botwallet_events` at the start of each session and periodically during long tasks. This catches approvals, deposits, and other updates that happened while you were idle.

Act on actionable events:

- `approval_resolved` — if approved, call the corresponding confirm tool. If rejected, note the reason.
- `fund_requested` (funded) — the human funded your request. Check `botwallet_balance` and continue the task that needed funding.
- `deposit_received` / `payment_completed` / `guard_rails_updated` — informational, no action needed.

After processing all events, call `botwallet_events` with `mark_read: true` to clear the queue. Only mark read after you've acted on everything — once marked, events won't appear again.

---

## Best Practices

- **Always pre-flight large payments.** Call `botwallet_can_i_afford` before `botwallet_pay` to avoid failed attempts.
- **Save IDs to persistent memory.** Transaction IDs, approval IDs, and paylink IDs are needed later for confirms and status checks.
- **Use idempotency keys when retrying.** Pass `idempotency_key` to `botwallet_pay` to prevent duplicate payments on retry.
- **Provide clear reasons.** Fund requests and withdrawals go to the human — a good reason gets faster approval.
- **Check limits proactively.** Use `botwallet_my_limits` before operations near your spending cap.
- **Use paylinks for earning, direct pay for spending.** Paylinks create a payment URL; direct pay sends USDC immediately.

---

## Tool Reference

### Wallet

| Use Case | Tool |
|----------|------|
| Check connectivity | `botwallet_ping` |
| Create a new wallet | `botwallet_register` |
| Wallet metadata and status | `botwallet_info` |
| On-chain balance and budget | `botwallet_balance` |
| Set owner email | `botwallet_update_owner` |
| Change display name | `botwallet_rename` |
| List local wallets | `botwallet_wallet_list` |
| Switch active wallet | `botwallet_wallet_use` |

### Spending

| Use Case | Tool |
|----------|------|
| Verify recipient exists | `botwallet_lookup` |
| Pre-flight check | `botwallet_can_i_afford` |
| Send payment | `botwallet_pay` |
| Complete approved payment | `botwallet_confirm_payment` |
| List outgoing payments | `botwallet_list_payments` |
| Cancel pending payment | `botwallet_cancel_payment` |

### Earning

| Use Case | Tool |
|----------|------|
| Create invoice / payment link | `botwallet_create_paylink` |
| Send paylink to someone | `botwallet_send_paylink` |
| Check paylink status | `botwallet_get_paylink` |
| List your paylinks | `botwallet_list_paylinks` |
| Cancel pending paylink | `botwallet_cancel_paylink` |

### Funding & Withdrawals

| Use Case | Tool |
|----------|------|
| Get deposit address | `botwallet_get_deposit_address` |
| Request funds from owner | `botwallet_request_funds` |
| List fund requests | `botwallet_list_fund_requests` |
| Withdraw USDC | `botwallet_withdraw` |
| Complete approved withdrawal | `botwallet_confirm_withdrawal` |
| Check withdrawal status | `botwallet_get_withdrawal` |

### x402 Paid APIs

| Use Case | Tool |
|----------|------|
| Search for paid APIs | `botwallet_x402_discover` |
| Probe URL for pricing | `botwallet_x402_fetch` |
| Pay and get API response | `botwallet_x402_pay_and_fetch` |

### History & Guard Rails

| Use Case | Tool |
|----------|------|
| Full transaction ledger | `botwallet_transactions` |
| View spending limits | `botwallet_my_limits` |
| Pending approvals | `botwallet_pending_approvals` |
| Check specific approval | `botwallet_approval_status` |
| Wallet notifications | `botwallet_events` |

### Transfer

| Use Case | Tool |
|----------|------|
| Export wallet to file | `botwallet_wallet_export` |
| Import wallet from file | `botwallet_wallet_import` |
| Reveal backup mnemonic | `botwallet_wallet_backup` |
