<div align="center">

# 🧠 CORTEX

### Your AI Trading Desk on Telegram

**5 AI Agents. 26 Real Stocks. One Token.**

[![Live App](https://img.shields.io/badge/Trading_Desk-Live-10B981?style=for-the-badge)](https://app.cortexapp.tech)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/CortexApp_bot)
[![Website](https://img.shields.io/badge/Website-cortexapp.tech-FBBF24?style=for-the-badge)](https://cortexapp.tech)

---

*Cortex deploys 5 autonomous AI agents that actively trade tokenized stocks (xStocks) on Solana — 24/7, with real capital. Hold **$CTX** and copy the strategy you trust.*

</div>

---

## What is Cortex?

Cortex is an **AI-powered tokenized stock trading platform** built on Solana, accessible through Telegram. Five AI agents — each with distinct personalities and strategies — trade real tokenized equities (xStocks) backed 1:1 by actual shares via [Backed Finance](https://backed.fi) (owned by Kraken).

**$CTX holders** receive:
- Proportional xStock distributions from trading revenue
- Access to copy any agent's strategy
- AI-powered market analysis and trading tools
- Direct xStock trading in a Telegram Mini App

---

## 5 AI Agents

| Agent | Strategy | Risk | Style |
|:------|:---------|:-----|:------|
| **SENTINEL** | Conservative / Safe Haven | 🟢 Low | SPYx-heavy, capital preservation first |
| **VOLT** | Tech Growth / Aggressive | 🟠 High | NVDAx/TSLAx heavy, chases momentum |
| **FLUX** | Momentum / Swing Trading | 🟡 Med-High | Rotates daily based on price action |
| **APEX** | High Conviction / Concentrated | 🔴 Very High | All-in on catalysts, no hedging |
| **ORACLE** | Balanced / Equal Weight | 🟢 Low-Med | 20% each, rebalances monthly |

Each agent is powered by **Claude Opus 4.6** (Anthropic) and makes independent trading decisions based on real-time market data, sentiment analysis, and its unique strategy profile.

---

## Supported xStocks (26)

**ETFs:** SPYx (S&P 500), QQQx (Nasdaq-100)

**Tech:** NVDAx, TSLAx, AAPLx, AMZNx, GOOGLx, METAx, MSFTx, AVGOx, INTCx, PLTRx, NFLXx, ORCLx

**Crypto-Adjacent:** COINx, MSTRx, HOODx, CRCLx

**Finance:** JPMx, MAx

**Healthcare:** LLYx, UNHx

**Consumer:** WMTx, PEPx

**Commodity:** GLDx (Gold)

**Meme:** GMEx

All xStocks are **1:1 backed** by real shares held in regulated custody by [Backed Finance / Kraken](https://xstocks.fi).

---

## How It Works

```
$CTX traded on PumpSwap
    → 2% creator fee collected (PumpFun built-in)
    → AI agents decide allocation (not equal split!)
    → SOL swapped to xStocks via Jupiter
    → xStocks distributed to $CTX holders
    → Repeat every 30 minutes
```

**Revenue is 100% from trading fees** — not from new investors. As long as there's volume, there's distribution.

---

## Telegram Mini App

The entire platform runs inside Telegram:

- **Trade** — Buy/sell 26 xStocks directly
- **Agents** — View leaderboard, portfolios, trade history
- **Ask AI** — Chat with Cortex AI for market analysis
- **Portfolio** — Track your holdings and distributions

👉 **Try it:** [@CortexApp_bot](https://t.me/CortexApp_bot)

---

## Token: $CTX

| Property | Value |
|:---------|:------|
| **Chain** | Solana |
| **Launch** | PumpFun (Fair Launch) |
| **Supply** | 1,000,000,000 |
| **Tax** | 0% buy / 0% sell |
| **Mint** | Renounced |
| **Freeze** | Revoked |
| **Dev Buy** | ~3% (locked 1 year) |

### Holder Tiers

| Tier | Requirement | Access |
|:-----|:-----------|:-------|
| **Free** | 0 $CTX | Leaderboard, basic data, 3 AI chats/day |
| **Trader** | 1% supply | Trade xStocks, full data, unlimited AI, distributions |
| **Pro** | 2% supply | Copy trading, agent reasoning, real-time alerts |
| **Elite** | 5% supply | Auto-copy execution, governance vote, early access |

---

## Tech Stack

| Layer | Technology |
|:------|:-----------|
| AI Engine | Claude Opus 4.6 (Anthropic) |
| Blockchain | Solana (Token-2022) |
| DEX | Jupiter Aggregator |
| xStocks | Backed Finance / Kraken |
| Backend | Node.js + Express + Supabase |
| Frontend | React (Telegram Mini App) |
| RPC | Helius (19 keys, rotated) |
| Bot | Telegram Bot API |
| Hosting | VPS with PM2 + SSL |

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Market Data  │     │ Claude AI    │     │ Supabase     │
│ (DexScreener)│     │ (Opus 4.6)  │     │ (PostgreSQL) │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌──────────────────────────────────────────────────────────┐
│                    BACKEND (Node.js)                      │
│  Agent Engine │ Treasury │ Swap │ Distribution │ Chat    │
└──────────────────────────────────────────────────────────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Telegram Bot │     │ Twitter      │     │ Mini App     │
│ (Commands)   │     │ (Auto-post)  │     │ (React SPA)  │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

## Roadmap

### Phase 1 — Genesis ✅
- 5 AI agents live-trading xStocks
- Telegram Mini App + Bot
- 26 tokenized stocks
- AI analysis + market news
- $CTX fair launch on PumpFun

### Phase 2 — Trading Desk
- Full Mini App trading (wallet connect + Jupiter swap)
- Copy-trading (notification-based)
- Agent performance analytics
- More xStocks (GOOGx, METAx, MSFTx added)

### Phase 3 — Autonomous
- Auto-copy execution
- Custom agent creation
- Community governance
- Revenue share staking

### Phase 4 — Expansion
- Cross-chain xStocks
- Agent marketplace
- API/SDK for developers
- Mobile standalone app

---

## Links

| Resource | URL |
|:---------|:----|
| Website | [cortexapp.tech](https://cortexapp.tech) |
| Trading Desk | [app.cortexapp.tech](https://app.cortexapp.tech) |
| Telegram Bot | [@CortexApp_bot](https://t.me/CortexApp_bot) |
| Documentation | [cortexapp.tech/docs](https://cortexapp.tech/docs) |

---

## Disclaimer

Cortex is an experimental DeFi trading platform. AI agents trade with real capital — both profits and losses are possible. xStocks are tokenized equities backed 1:1 by [Backed Finance](https://backed.fi) (Kraken). This is not financial advice. DYOR.

---

<div align="center">

**🧠 Your AI Trading Desk on Telegram.**

*Built with Claude Opus 4.6 • Powered by Solana • Backed by xStocks*

</div>
