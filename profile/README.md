<p align="center">
  <img src="https://raw.githubusercontent.com/subrail-ai/.github/main/profile/banner.png" alt="SubRail Open Source — AI Subscriptions & Virtual Cards Toolkit" width="100%" />
</p>

<h1 align="center">SubRail Open Source (<code>subrail-ai</code>)</h1>

<p align="center">
  <strong>Open-source tools built strictly for one job: selling and automating AI subscriptions &amp; virtual cards without declined payments or manual delivery chaos.</strong><br/>
  <sub>专注 AI 订阅代充与专用虚拟卡的开源工具箱 · 16 家 AI 防拒付实测表 · 零水印买家自提台 · 独角数卡 / 异次元 / Digiseller / Telegram 自动发货</sub>
</p>

<p align="center">
  <a href="https://subrailapi.com/?lang=en&utm_source=github_org"><strong>Website (EN)</strong></a> ·
  <a href="https://subrailapi.com/?lang=zh-CN&utm_source=github_org"><strong>官网 (中文)</strong></a> ·
  <a href="https://subrailapi.com/?lang=ru&utm_source=github_org"><strong>Сайт (Русский)</strong></a> ·
  <a href="https://subrail-ai.github.io/">Guides Hub</a> ·
  <a href="https://t.me/SubRailNews">Telegram @SubRailNews</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dependencies-Zero%20External%20npm-111827?style=flat-square" alt="Zero External Dependencies" />
  <img src="https://img.shields.io/badge/Offline-SQLite%20%2B%20CLI%20Ready-16A34A?style=flat-square" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/USDT%20Deposit-0%25%20Fee-1D4ED8?style=flat-square" alt="0% USDT Deposit" />
  <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" alt="MIT License" />
</p>

---

## Start Here: Our 2 Flagship Repositories

| Flagship Repo | Best For | What You Get Immediately (Zero Signup) |
| :--- | :--- | :--- |
| ⭐ [**`ai-subscription-card-matrix`**](https://github.com/subrail-ai/ai-subscription-card-matrix) | Anyone paying for or reselling Cursor, Claude, ChatGPT, Midjourney, Windsurf &amp; Suno | Complete **2026 16-AI Virtual Card &amp; Billing Cheat Sheet** + **Top 10 Stripe Decline Fixes** right in the README, plus offline CLI (`npx -y @subrail/ai-subscription-card-matrix do_not_honor`) |
| ⭐ [**`ai-auto-recharge-faka-plugin`**](https://github.com/subrail-ai/ai-auto-recharge-faka-plugin) | AI resellers &amp; storefront owners (Dujiao-Next, ACG-Faka, ZCard, Digiseller, Plati, TG Bots) | Ready **zero-watermark 4-language buyer redemption portal (`/r/:token`)**, `$0` pre-charge account check, fail-closed shop webhooks, and local SQLite card pool — switch to managed fulfillment in 1 `.env` line |

---

## Companion Developer Tools

| Repository | Package | What It Does |
| :--- | :--- | :--- |
| [**`ai-subscription-fulfillment-sdk`**](https://github.com/subrail-ai/ai-subscription-fulfillment-sdk) | npm [`@subrail/sdk`](https://www.npmjs.com/package/@subrail/sdk) · PyPI [`subrail`](https://pypi.org/project/subrail/) | Zero-dependency Node.js / TypeScript / Python SDK with built-in `Idempotency-Key` safety, HMAC webhook verification, and active card `$0` recharge helpers |
| [**`mcp-virtual-card-ai-topup`**](https://github.com/subrail-ai/mcp-virtual-card-ai-topup) | npm [`@subrail/mcp-server`](https://www.npmjs.com/package/@subrail/mcp-server) | Stdio MCP server for Claude Code, Cursor &amp; Codex with local USD spend caps (`SUBRAIL_MAX_SPEND_USD`) and production write locks |

---

## Try Locally in 10 Seconds

```bash
# 1. Diagnose a Stripe decline code & check +10% Cursor FX buffer offline
npx -y @subrail/ai-subscription-card-matrix do_not_honor
npx -y @subrail/ai-subscription-card-matrix buffer --service cursor_pro_business --face 20

# 2. Launch the self-hosted white-label buyer portal locally (no API key required)
git clone https://github.com/subrail-ai/ai-auto-recharge-faka-plugin.git
cd ai-auto-recharge-faka-plugin && npm run start:gateway

# 3. Preview SDK CLI offline demo
npx -y -p @subrail/sdk subrail demo
```

Need ready-to-use AI virtual cards (`$0` top-up fee on active cards, close anytime to refund unused balance) and automated direct top-ups?
Sign up with email for free test mode (`sk_test_*`) at [subrailapi.com](https://subrailapi.com/?lang=en&utm_source=github_org) (**0% USDT BEP20/TRC20 deposit fee**, `$10` minimum when live) or message [`@SubRailHQ`](https://t.me/SubRailHQ) on Telegram.

*Disclaimer: Independent open-source tooling and compatibility data. ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), Cursor, Midjourney, Windsurf, Suno, Devin, Dujiao-Next, ACG-Faka, ZCard, Digiseller, Plati.Market, and Telegram belong to their respective owners.*
