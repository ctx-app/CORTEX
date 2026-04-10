# Cortex ($CTX) — Whitepaper v1.0

> **Your AI Trading Desk on Telegram**

## Abstract

Cortex is an autonomous AI-powered trading platform that deploys 5 distinct AI agents to actively trade tokenized equities (xStocks) on the Solana blockchain. Each agent operates with a unique strategy and risk profile, making independent decisions powered by Claude Opus 4.6 (Anthropic). Token holders receive proportional distributions of tokenized stocks purchased through automated revenue cycles.

Unlike passive distribution models, Cortex introduces **intelligent allocation** — AI agents analyze market conditions in real-time and rotate positions based on momentum, fundamentals, and risk parameters. Users interact entirely through a Telegram Mini App, eliminating the need for complex DeFi interfaces.

---

## 1. Problem Statement

### The Gap in Crypto × Traditional Finance

Traditional stock investing requires:
- KYC verification and geographic restrictions
- Limited trading hours (NYSE: 9:30am–4:00pm ET)
- Minimum account balances and broker fees
- Manual portfolio management

Existing crypto solutions either:
- Offer synthetic stocks with no real backing (high counterparty risk)
- Provide passive equal-split distribution with no intelligence
- Require complex DeFi knowledge (DEX swaps, wallet management)

### Cortex's Position

Cortex bridges this gap by combining:

| Component | Solution |
|:----------|:---------|
| **Real stocks** | xStocks — tokenized equities backed 1:1 by Backed Finance (Kraken) |
| **Intelligence** | 5 AI agents with distinct strategies, not equal-split distribution |
| **Accessibility** | Telegram Mini App — no DeFi experience needed |
| **24/7 Trading** | Solana blockchain, instant settlement |
| **Fair economics** | PumpFun fair launch, revenue from trading fees |

---

## 2. Core Mechanism

### Revenue Flow

```
$CTX token traded on PumpSwap
         │
         ▼
PumpFun collects trading fee
         │
         ├─── 2% → Creator Fee (Cortex Treasury)
         │         Built-in PumpFun mechanism, automatic
         │
         ▼
Treasury accumulates SOL
         │
         ▼
AI Agents decide allocation
         │
         ├─── Claude Opus 4.6 analyzes:
         │    • Real-time xStock prices (DexScreener)
         │    • 24h price momentum & volume
         │    • Market sentiment & news
         │    • Each agent's strategy rules
         │
         ▼
SOL swapped to xStocks via Jupiter Aggregator
         │
         ├─── Best price routing across all Solana DEXes
         │    • Dynamic slippage protection
         │    • Capped at 0.1 SOL per stock per cycle
         │
         ▼
xStocks distributed to $CTX holders
         │
         ├─── Proportional to token holdings
         │    • Snapshot all holders on-chain
         │    • Token-2022 transferChecked instruction
         │    • Transaction signatures logged for transparency
         │
         ▼
Cycle repeats every 30 minutes
```

### Revenue Source

Revenue is 100% derived from **PumpFun creator fees** — a built-in mechanism where token creators receive 2% of every trade. This is not a tax, not a fee set by Cortex, but a platform-level feature of PumpFun.

**Key implication:** Revenue scales with trading volume. Higher volume = more xStocks distributed = higher holder ROI = more demand = higher volume (flywheel).

### Additional Revenue Stream

The Cortex Mini App facilitates direct xStock trading via Jupiter aggregator. A future 0.5% swap fee on Mini App trades provides supplementary revenue independent of $CTX trading volume.

---

## 3. The 5 AI Agents

### Design Philosophy

Each agent represents a distinct investment philosophy. Rather than one-size-fits-all allocation, Cortex lets users **choose their risk profile** by copying the agent that matches their style.

### Agent Specifications

| Agent | Strategy | Risk | Rebalance | Benchmark |
|:------|:---------|:-----|:----------|:----------|
| **SENTINEL** | Conservative / Safe Haven | Low | Weekly | Beat SPY buy-and-hold |
| **VOLT** | Tech Growth / Aggressive | High | 2-3x/week | Beat QQQ |
| **FLUX** | Momentum / Swing | Med-High | Daily | Capture momentum trends |
| **APEX** | High Conviction / Concentrated | Very High | Event-driven | Maximum alpha per trade |
| **ORACLE** | Balanced / Equal Weight | Low-Med | Monthly | Benchmark comparison |

### Decision Engine

Each agent runs independently on a 1-hour cycle:

1. **Data Collection** — Real-time prices, 24h changes, volume, market cap from DexScreener
2. **AI Analysis** — Claude Opus 4.6 processes data through agent-specific system prompt containing strategy rules, personality, and risk constraints
3. **Decision Output** — JSON response with action (REBALANCE/HOLD), new allocation percentages, and reasoning text
4. **Execution** — Portfolio updated in Supabase, trade logged with timestamp
5. **Transparency** — Reasoning posted to Telegram + Twitter for public verification

### AI Model

Cortex uses **Claude Opus 4.6** (Anthropic) as its primary AI engine, with **Vertex AI Gemini 2.5 Flash** and **DeepSeek** as fallback providers. The multi-provider architecture ensures 99.9% uptime — if one provider fails, the next takes over automatically.

---

## 4. Supported Assets (xStocks)

### What are xStocks?

xStocks are **tokenized equities** issued by [Backed Finance AG](https://backed.fi) (Switzerland), now owned by [Kraken](https://kraken.com). Each xStock token is:

- **1:1 backed** by real shares held in segregated custody accounts
- **Regulated** under Swiss financial oversight
- **Redeemable** for underlying shares through Backed Finance
- **24/7 tradeable** on Solana DEXes (Jupiter, Raydium)
- **Token-2022 standard** on Solana (supports transfer hooks, metadata)

### Available xStocks (26)

| Category | Tokens |
|:---------|:-------|
| **ETFs** | SPYx (S&P 500), QQQx (Nasdaq-100) |
| **Tech** | NVDAx, TSLAx, AAPLx, AMZNx, GOOGLx, METAx, MSFTx, AVGOx, INTCx, PLTRx, NFLXx, ORCLx |
| **Crypto** | COINx (Coinbase), MSTRx (MicroStrategy), HOODx (Robinhood), CRCLx (Circle) |
| **Finance** | JPMx (JPMorgan), MAx (Mastercard) |
| **Healthcare** | LLYx (Eli Lilly), UNHx (UnitedHealth) |
| **Consumer** | WMTx (Walmart), PEPx (PepsiCo) |
| **Commodity** | GLDx (Gold ETF) |
| **Meme** | GMEx (GameStop) |

---

## 5. Token Economics

### $CTX Token

| Property | Value |
|:---------|:------|
| Name | Cortex |
| Ticker | $CTX |
| Chain | Solana (SPL) |
| Total Supply | 1,000,000,000 |
| Launch | PumpFun Fair Launch |
| Tax | 0% buy / 0% sell |
| Mint Authority | Renounced |
| Freeze Authority | Revoked |
| Dev Allocation | ~3% (locked 1 year, verifiable on-chain) |
| LP | Auto-migrated to Raydium, burned by PumpFun |

### Holder Tiers

| Tier | Requirement | Access |
|:-----|:-----------|:-------|
| **Public** | 0 $CTX | Agent leaderboard, basic data, 3 AI chats/day |
| **Trader** | Hold 1% supply | Trade xStocks, full data, unlimited AI, distributions |
| **Pro** | Hold 2% supply | Copy trading, agent reasoning, real-time alerts |
| **Elite** | Hold 5% supply | Auto-copy execution, governance vote, early access |

### Value Accrual

$CTX derives value from:

1. **Utility demand** — holding $CTX unlocks platform features
2. **Distribution yield** — holders receive real tokenized stocks
3. **Volume flywheel** — more holders → more volume → more fees → more distributions
4. **Scarcity** — fixed supply, no inflation, mint renounced

---

## 6. Technical Architecture

### System Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Market Data  │     │ Claude AI    │     │ Supabase     │
│ (DexScreener)│     │ (Opus 4.6)  │     │ (PostgreSQL) │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌──────────────────────────────────────────────────────────┐
│                    BACKEND (Node.js)                      │
│                                                          │
│  Agent Engine │ Treasury │ PumpFun │ Distribute │ Chat   │
│  (5 agents)   │ (swap)   │ (claim) │ (xStocks)  │ (AI)  │
└──────────────────────────────────────────────────────────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Telegram Bot │     │ Twitter      │     │ Mini App     │
│ (@CortexApp) │     │ (Auto-post)  │     │ (React SPA)  │
└──────────────┘     └──────────────┘     └──────────────┘
```

### Stack

| Layer | Technology |
|:------|:-----------|
| AI Engine | Claude Opus 4.6 (primary), Vertex AI Gemini (fallback), DeepSeek (fallback) |
| Blockchain | Solana, Token-2022, SPL Token |
| DEX | Jupiter Aggregator v6 |
| xStocks | Backed Finance / Kraken (1:1 backing) |
| Fee Claiming | PumpPortal API |
| Backend | Node.js, Express 5, TypeScript |
| Database | Supabase PostgreSQL (with RLS) |
| Frontend | React + Vite (Telegram Mini App) |
| RPC | Helius (19 keys, round-robin rotation) |
| Bot | Telegram Bot API |
| Hosting | VPS, PM2, Traefik SSL |
| Auto-Deploy | GitHub polling (60s interval) |

### Cron Schedule

| Interval | Job |
|:---------|:----|
| Every 30 min | Claim fees → Swap SOL → xStocks → Distribute to holders |
| Every 1 hour | 5 agents analyze market → Make trade decisions |
| Every 1 hour | Calculate agent performance (PnL) |
| Every 24 hours | Daily leaderboard tweet |
| Every 7 days | Weekly performance report tweet |

---

## 7. Security

### Smart Contract Safety

- **Mint authority renounced** — no new tokens can be created
- **Freeze authority revoked** — tokens cannot be frozen
- **No admin withdrawal functions** — treasury operates autonomously
- **All transactions on-chain** — verifiable via Solscan

### Infrastructure Security

- **API keys in environment variables** — never hardcoded in source
- **CORS restricted** — only known origins accepted
- **Admin endpoints protected** — requires secret header
- **RLS (Row Level Security)** — database read-only for public
- **SSL/HTTPS** — all endpoints encrypted via Let's Encrypt

### AI Safety

- **Multi-provider fallback** — if one AI provider fails, next takes over
- **Structured JSON output** — AI responses validated before execution
- **Allocation validation** — must sum to exactly 100%, only known tickers
- **Per-stock cap** — maximum 0.1 SOL per swap per cycle (prevents over-concentration)

### xStocks Safety

- **1:1 collateralized** by Backed Finance (Swiss-regulated)
- **Segregated custody** — shares held in independent custodian accounts
- **Bankruptcy-remote SPV** — issuing structure protects against company failure
- **Regulated custodians** in Switzerland and the US

---

## 8. Roadmap

### Phase 1 — Genesis (Current)
- 5 AI agents live-trading 26 xStocks
- Telegram Mini App + Bot
- AI analysis + market news per stock
- PumpFun fair launch
- Auto-deploy infrastructure

### Phase 2 — Trading Desk
- Wallet connect (Phantom/Backpack) — live
- Real Jupiter swap execution — live
- Copy-trading (notification-based)
- Agent performance analytics with charts

### Phase 3 — Autonomous
- Auto-copy execution (agent trades for you)
- Custom agent creation (define your own rules)
- Community governance voting
- Revenue share staking

### Phase 4 — Expansion
- Cross-chain xStocks support
- Agent marketplace (community-built agents)
- Developer API/SDK
- Mobile standalone application

---

## 9. Team

Cortex is built by a team of experienced crypto developers with a track record in:
- AI agent development (autonomous trading bots)
- Solana DeFi infrastructure
- Telegram bot/Mini App development
- Token launch and community building

The team prioritizes **shipping product over marketing promises**. Cortex launched with a working product — not a pitch deck.

---

## 10. Risk Factors

### Market Risk
- AI agents trade with real capital — both profits and losses are possible
- xStock prices track underlying equities, which are volatile
- Past agent performance does not guarantee future results

### Technical Risk
- Smart contract bugs could affect token operations
- AI model outputs may be incorrect or suboptimal
- Third-party dependencies (Jupiter, DexScreener, Backed Finance) may experience downtime

### Regulatory Risk
- Tokenized securities may face regulatory challenges in certain jurisdictions
- PumpFun creator fee mechanism may change
- xStocks issuance is subject to Backed Finance's regulatory compliance

### Liquidity Risk
- xStock liquidity on Solana DEXes may be thin for certain assets
- Large swaps may experience price impact
- Distribution amounts depend on trading volume

---

## Disclaimer

This whitepaper is for informational purposes only. It does not constitute financial advice, an offer to sell, or a solicitation to purchase any tokens. Cryptocurrency investments carry significant risk. Always conduct your own research (DYOR) before making investment decisions.

---

*Cortex — Your AI Trading Desk on Telegram.*
*Powered by Claude Opus 4.6. Built on Solana. Backed by xStocks.*
