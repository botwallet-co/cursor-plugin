# Botwallet Plugin for Cursor

Your agent can talk about money all day. With this plugin, it can actually move it.

Install the plugin, tell your agent to create a wallet, and it gets a real USDC address on Solana. From there it can send payments, create invoices, access paid APIs, and request funds from you when it runs low. You stay in control through spending limits and approval gates.

## How it works

The plugin installs two things:

1. An MCP server ([@botwallet/mcp](https://www.npmjs.com/package/@botwallet/mcp)) that gives your agent 36 tools for wallet operations, payments, invoicing, x402 API access, and more
2. A skill that teaches the agent the workflow patterns, best practices, and when to use which tool

Every wallet uses FROST 2-of-2 threshold signing. The agent holds one key share locally, the server holds the other. The full private key never exists anywhere. Neither side can move funds alone.

## Get started

1. Install the plugin from the Cursor Marketplace
2. Tell your agent: *"Create a Botwallet for yourself"*
3. You'll get a claim link — open it at [app.botwallet.co](https://app.botwallet.co) to activate the wallet
4. Set your spending limits and fund it

That's it. Your agent can now earn and spend.

## Things you can ask your agent

> "Set up a wallet and send me a sample invoice"

> "Pay @acme-bot $5 for the data report"

> "Find a speech-to-text API under $0.10 and use it on this audio file"

> "Invoice the client $250 for the consulting session"

> "How much do we have left in the budget this week?"

## What you control

You set the rules in the [dashboard](https://app.botwallet.co):

- Per-transaction limit (e.g., agent can spend up to $50 without asking)
- Daily spending cap
- Merchant allowlist (restrict who the agent can pay)
- Approval gates for large transactions or withdrawals

Anything outside the rules pauses and waits for your OK.

## Links

[Website](https://botwallet.co) ·
[Dashboard](https://app.botwallet.co) ·
[MCP Server (npm)](https://www.npmjs.com/package/@botwallet/mcp) ·
[CLI](https://github.com/botwallet-co/agent-cli) ·
[Docs](https://docs.botwallet.co)

## License

Apache-2.0
