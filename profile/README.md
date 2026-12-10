<div align="center">

# SubRail (`subrail-ai`)

**Programmatic AI Subscription Fulfillment & Merchant-Locked Virtual Card Rail**  
**AI 自动充值插件 · 独角数卡/Digiseller/TG 货源 · 72h 可追充虚拟卡 MCP 与官方 SDK**  
**Автовыдача подписок ИИ и программируемые виртуальные карты Visa/Mastercard**

[![Website](https://img.shields.io/badge/Platform-subrailapi.com-0A0B0E?style=flat-square)](https://subrailapi.com)
[![Sandbox](https://img.shields.io/badge/Free_Sandbox-%24500_Credit-1D4ED8?style=flat-square)](https://subrailapi.com/login?ref=github_org)
[![USDT Fee](https://img.shields.io/badge/BEP20_%2F_TRC20-0%25_Fee-16A34A?style=flat-square)](https://subrailapi.com/docs)
[![License](https://img.shields.io/badge/Open_Source-MIT-475569?style=flat-square)](./LICENSE)

[Website & Live Sandbox](https://subrailapi.com) · [API Docs (`/docs`)](https://subrailapi.com/docs) · [OpenAPI 3.1](https://subrailapi.com/openapi.json) · [Agent `SKILL.md`](https://subrailapi.com/SKILL.md) · [`llms.txt`](https://subrailapi.com/llms.txt)

</div>

---

**SubRail** ([`https://subrailapi.com`](https://subrailapi.com)) is an open developer fulfillment infrastructure for automated AI subscription delivery and merchant-locked virtual cards. Through one idempotent REST & MCP interface, storefronts and AI agents access **60 catalog SKUs** across **7 direct top-up protocols** (ChatGPT, Claude, Gemini, Grok, Devin, Nous Hermes, plus sandbox X Premium), **19 write-locked instant inventory SKUs**, and **72h rechargeable Visa/Mastercard virtual cards** with **0% USDT (BEP20/TRC20) deposit fees** and a free **`$500` sandbox** on signup.

> **中文一句话定位**：**SubRail**（`https://subrailapi.com`）让发卡站长与 AI Agent 零自养卡池、零风控运维直接拥有 **60 款主流 AI 订阅自动直充/防超卖现货 + 72 小时可追充 Visa/Mastercard 虚拟卡**——活卡追充 **0 二次开卡费**（**1 张卡稳刷 5–6 个账号**均摊低至 **`$0.22/号`**），充前预检拒单 **`0 扣款`**，自带**零水印四语 `/r/:token` 买家提卡页**（`zh-CN` / `en` / `ru` / `es`）。

> **По-русски**: Платформа **SubRail** — готовая API/MCP-инфраструктура и open-source коннекторы для **Digiseller / Plati.Market / Telegram-ботов**: автовыдача **60 ИИ-подписок** и пополнение виртуальных карт **без повторной комиссии** (1 карта на **5–6 аккаунтов**), пополнение **USDT BEP20/TRC20 с комиссией 0%** и песочница **`$500`** без привязки карты.

---

## Official Open-Source Ecosystem (`subrail-ai`)

| Repository | Who It Serves | Core Capabilities | Quick Launch |
| :--- | :--- | :--- | :--- |
| [**`ai-auto-recharge-faka-plugin`**](https://github.com/subrail-ai/ai-auto-recharge-faka-plugin) | 独角数卡 / Dujiao-Next / ACG发卡 / Digiseller / Telegram 店主 | 原生 Webhook 自动发货、固定 SHA-256 幂等保护、3 分钟 Docker/Railway 一键部署 TG 发卡 Bot、免注册利润试算 | `git clone` / Docker |
| [**`mcp-virtual-card-ai-topup`**](https://github.com/subrail-ai/mcp-virtual-card-ai-topup) | Claude Code · Cursor · Codex · OpenClaw 开发者 | 标准 stdio MCP (`@subrail/mcp-server`) + `SKILL.md` (`skills.sh`) + `server.json`，自带防提示词注入金额硬顶 | `npx -y github:subrail-ai/mcp-virtual-card-ai-topup` |
| [**`ai-subscription-fulfillment-sdk`**](https://github.com/subrail-ai/ai-subscription-fulfillment-sdk) | Node.js / TypeScript / Python 后端工程师 | 官方双语言零依赖 SDK + `202` 安全对账轮询 + **3 秒免注册终端试单 CLI** | `npx -y github:subrail-ai/ai-subscription-fulfillment-sdk demo` |
| [**`ai-subscription-card-matrix`**](https://github.com/subrail-ai/ai-subscription-card-matrix) | 跨境运营 · AI 支付调研 · Agent 检索索引 | **2026 主流 AI 订阅支付与虚拟卡防拒付实测兼容矩阵**（英/中/俄 JSON & CSV 数据集 + `llms.txt`） | Open Dataset / `llms.txt` |

---

## Why Storefronts & Agents Switch to SubRail vs. Legacy Scripts

| Dimension | Legacy Self-Hosted Scripts | Single-Card Only MCP Tools | **SubRail Open-Source Connectors + Rail** |
| :--- | :--- | :--- | :--- |
| **Catalog Scope** | Often ChatGPT-only; breaks on web UI changes | Virtual card issuing only; no direct subscription protocols | **60 SKUs**: 37 direct top-ups (7 protocols) + 19 atomic inventory SKUs + 4 card scenes |
| **Risk & Maintenance** | Must maintain own card pools & residential proxies | Merchant absorbs full decline & pre-auth FX variance | **Zero card-pool ops**, 30d Wilson BIN routing, preflight checks with **$0 deduction on decline** |
| **Card Cost Efficiency** | Single-use burn on every account | Flat per-card fee on every subscription | **Zero second open fee recharge (`1 card -> 5–6 accounts`)**, SVIP drops to **`$1.10/card`** |
| **Merchant & Buyer UX** | Requires full storefront rewrite | Developer CLI only; no end-buyer pickup page | **Dujiao/ACG/Digiseller/TG plugins** + **4-language zero-watermark `/r/:token`** links |

---

## 30-Second Verification Without Signup

Run the public dry-run estimator in any terminal with Node.js 20+:

```bash
npx -y github:subrail-ai/ai-subscription-fulfillment-sdk demo
```

Claim your free **`$500` zero-deposit sandbox API key** (`sk_test_*`) at [`https://subrailapi.com/login?ref=github_org`](https://subrailapi.com/login?ref=github_org).

---

*Disclaimer: SubRail repositories are independent open-source integration clients and compatibility references for `https://subrailapi.com`. ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), Cursor, Midjourney, Windsurf, Suno, Devin, Dujiao-Next, Digiseller, Plati.Market, and Telegram are trademarks of their respective owners with no implied affiliation or endorsement.*
