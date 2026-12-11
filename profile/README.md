<p align="center">
  <img src="./profile/logo.svg" width="84" alt="SubRail" />
</p>

<h1 align="center">SubRail (`subrail-ai`)</h1>

<p align="center">
  <strong>Open-Source Self-Hosted Fulfillment Gateways, Virtual Card Matrices, SDKs & MCP Tooling for AI Subscriptions</strong><br/>
  <sub>AI 协议充值与卡台自动发货网关 · 虚拟卡自动开卡对接 · 独角数卡 / Dujiao-Next / 异次元发卡 / ZCard / 彩虹易支付 / any-auto-register 桥接</sub>
</p>

<p align="center">
  <a href="https://subrailapi.com">Main Platform (subrailapi.com)</a> ·
  <a href="https://subrail-ai.github.io/">Technical Guides Hub (subrail-ai.github.io)</a> ·
  <a href="https://subrail-ai.github.io/dujiao-acg-faka-ai-recharge-guide.html">Dujiao-Next &amp; ACG-Faka Guide</a> ·
  <a href="https://subrail-ai.github.io/ai-virtual-card-billing-compatibility-2026.html">2026 Virtual Card Matrix</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dependencies-Zero%20External%20npm-111827?style=flat-square" alt="Zero External Dependencies" />
  <img src="https://img.shields.io/badge/Offline-SQLite%20%2B%20CLI%20Diagnostics-16A34A?style=flat-square" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" alt="MIT License" />
</p>

---

## Architecture Principles

The **`subrail-ai`** repositories are built around two non-negotiable engineering goals:

1. **Run Locally Without Vendor Lock-In**: Core workflows — including the storefront fulfillment gateway, 4-language buyer redemption portal, Stripe `decline_code` offline diagnostician, billing FX/tax buffer calculator, and local SQLite virtual card bridge — run 100% offline with zero mandatory cloud API key.
2. **Optional Managed Rail Switch**: Storefronts that want external virtual card pools or direct protocol runners can enable managed fulfillment later via one environment variable (`FULFILLMENT_PROVIDER=subrail`) without rewriting webhooks, idempotency locks, or buyer redemption links.

---

## Repositories

| Repository | Focus | Key Capabilities |
| :--- | :--- | :--- |
| [**`ai-auto-recharge-faka-plugin`**](https://github.com/subrail-ai/ai-auto-recharge-faka-plugin) | Self-Hosted Storefront Gateway & Redemption UI | Standalone Node 20+ SQLite gateway, `/r/:token` 4-language buyer portal, **DujiaoKA / Dujiao-Next / ACG-Faka / ZCard / EPay / Digiseller** fail-closed webhooks, `any-auto-register` `cards.db` feeder bridge, and TG bot starter |
| [**`ai-subscription-card-matrix`**](https://github.com/subrail-ai/ai-subscription-card-matrix) | AI Billing Matrix & Offline CLI Diagnostics | Structured 2026 JSON/CSV billing dataset for 16 AI platforms + offline **`subrail-diagnose`** CLI for Stripe `decline_code` troubleshooting and +8%–10% FX/tax cushion calculations |
| [**`ai-subscription-fulfillment-sdk`**](https://github.com/subrail-ai/ai-subscription-fulfillment-sdk) | Node.js, TypeScript & Python SDK | Zero-dependency REST SDKs, `verifyWebhookSignature` HMAC validation, strict `Idempotency-Key` enforcement, and `HTTP 202 reconciling_uncertain` safe polling helpers |
| [**`mcp-virtual-card-ai-topup`**](https://github.com/subrail-ai/mcp-virtual-card-ai-topup) | Agent MCP Server with Local Guardrails | Standard stdio MCP server for Claude Code, Cursor, Codex, and Antigravity; enforces `SUBRAIL_MAX_SPEND_USD` ceiling and `SUBRAIL_ALLOW_LIVE_SPEND=true` write lock |

---

## Quick Local Verification & Published Packages

Official packages: npm [`@subrail/mcp-server`](https://www.npmjs.com/package/@subrail/mcp-server) · [`@subrail/sdk`](https://www.npmjs.com/package/@subrail/sdk) · [`@subrail/ai-subscription-card-matrix`](https://www.npmjs.com/package/@subrail/ai-subscription-card-matrix) · PyPI [`subrail`](https://pypi.org/project/subrail/)

```bash
# Launch the self-hosted storefront gateway & buyer portal locally (no API key needed)
git clone https://github.com/subrail-ai/ai-auto-recharge-faka-plugin.git
cd ai-auto-recharge-faka-plugin
npm run start:gateway

# Run offline Stripe decline_code diagnostics & Cursor FX buffer calculation
npx -y @subrail/ai-subscription-card-matrix do_not_honor
npx -y @subrail/ai-subscription-card-matrix buffer --service cursor_pro_business --face 20

# Run zero-signup SDK CLI demo or launch MCP server
npx -y -p @subrail/sdk subrail demo
npx -y -p @subrail/mcp-server subrail-mcp --help
```

Claim **$500 free sandbox credits** (`sk_test_*`, no card required) at [subrailapi.com](https://subrailapi.com/login?lang=en&utm_source=github_org).

*Disclaimer: Independent open-source fulfillment tooling and compatibility datasets. ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), Cursor, Midjourney, Windsurf, Suno, Devin, Dujiao-Next, ACG-Faka, ZCard, Digiseller, Plati.Market, and Telegram belong to their respective owners.*
