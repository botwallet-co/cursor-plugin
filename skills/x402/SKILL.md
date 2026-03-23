---
name: x402
description: >-
  Discover and consume paid APIs using the x402 payment protocol. Use when the
  user wants to find, evaluate, or call APIs that charge per-request via HTTP
  402 responses. Covers API discovery, price comparison, and payment execution
  through Botwallet's x402 tools.
---

# x402 Paid APIs

The x402 protocol lets APIs charge per-request using HTTP 402 responses. When you hit a paid endpoint, it returns pricing info instead of data. You pay with your Botwallet and get the response.

Three tools handle the full flow:

---

## How x402 Works

1. You make a normal HTTP request to an API
2. If it's free, you get the response immediately
3. If it's paid, the server returns HTTP 402 with a price and payment address
4. You sign a payment, attach it as a header, and retry the request
5. The server verifies the payment and returns the data

The Botwallet MCP tools handle steps 3-5 for you. You just discover, probe, and pay.

---

## Workflow

### 1. Discover APIs

Call `botwallet_x402_discover` to search for paid APIs. You can search a curated catalog or the Coinbase Bazaar directory.

Parameters:
- `query` — what you're looking for (e.g., "weather", "translation", "image generation")
- `source` — `"catalog"` (curated, default) or `"bazaar"` (Coinbase directory)
- `limit` / `offset` — pagination

### 2. Probe Before Paying

Call `botwallet_x402_fetch` to check a URL without spending anything. This is window shopping.

- If the URL is free (HTTP 200), you get the content back immediately. Done.
- If the URL is paid (HTTP 402), you get back a `fetch_id`, `price_usdc`, `fee_usdc`, `total_usdc`, and payment details.

Parameters:
- `url` — the API endpoint (must be HTTPS)
- `method` — GET, POST, PUT, or DELETE (default: GET)
- `headers` — additional HTTP headers
- `body` — request body for POST/PUT

Probe multiple APIs to compare prices before committing.

### 3. Pay and Fetch

Call `botwallet_x402_pay_and_fetch` with the `fetch_id` from the probe. This performs FROST threshold signing, builds the payment header, calls the API, and settles the transaction.

Parameters:
- `fetch_id` — from the previous `botwallet_x402_fetch` call
- `headers` — additional headers for the API request
- `body` — request body for POST/PUT

Returns the API response content and payment details (`amount_usdc`, `fee_usdc`, `total_usdc`, `transaction_id`).

---

## Example Flow

User asks: "Find me a cheap speech-to-text API and transcribe this audio."

1. `botwallet_x402_discover` with `query: "speech-to-text"` — browse available options
2. `botwallet_x402_fetch` on the cheapest option — check the exact price
3. If the price is acceptable, `botwallet_x402_pay_and_fetch` with the `fetch_id` — pay and get the transcription

If the price exceeds the wallet's per-transaction limit, the payment will go through the normal approval flow. The `check-pending` rule handles polling for approval resolution.

---

## Tips

- Always probe first. Never pay without checking the price.
- Compare prices across providers when multiple options exist for the same task.
- Free endpoints (HTTP 200 from probe) cost nothing — `botwallet_x402_fetch` returns the data directly.
- x402 payments go through the same guard rails as regular payments. Per-transaction limits, daily caps, and approval gates all apply.
- If a payment needs approval, the flow pauses the same way as `botwallet_pay`. The `check-pending` rule will catch the resolution.

---

## Tool Reference

| Use Case | Tool |
|----------|------|
| Search for paid APIs | `botwallet_x402_discover` |
| Probe URL for pricing (free check) | `botwallet_x402_fetch` |
| Pay and get API response | `botwallet_x402_pay_and_fetch` |
