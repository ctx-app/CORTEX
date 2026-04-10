<div align="center">

# Architecture

### System Design & Data Flow

</div>

---

## High-Level Overview

```
                    ┌─────────────────────────┐
                    │      DATA SOURCES        │
                    │                         │
                    │  DexScreener (prices)   │
                    │  Google News (headlines) │
                    │  Solana RPC (balances)  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │      AI ENGINE          │
                    │                         │
                    │  Claude Opus 4.6        │
                    │  ├─ Agent decisions     │
                    │  ├─ Stock analysis      │
                    │  ├─ Chat advisor        │
                    │  └─ News sentiment      │
                    │                         │
                    │  Fallback chain:        │
                    │  Vertex → DeepSeek      │
                    └────────────┬────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────┐
│                         BACKEND (Node.js)                       │
│                                                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │  Agent   │ │ Treasury │ │ PumpFun  │ │ Distri-  │         │
│  │  Engine  │ │ Manager  │ │ Claimer  │ │ bution   │         │
│  │ (5 bots) │ │ (Jupiter)│ │ (fees)   │ │ (xStocks)│         │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘         │
│                                                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │  Market  │ │  Chat    │ │  Perf    │ │ Twitter  │         │
│  │  Data    │ │  (AI)    │ │ Tracker  │ │  Agent   │         │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘         │
│                                                                │
│  ┌─────────────────────────────────────────────────┐          │
│  │              REST API (Express 5)                │          │
│  │  /prices /agents /stock /chat /treasury /health  │          │
│  └─────────────────────────────────────────────────┘          │
│                                                                │
│  ┌─────────────────────────────────────────────────┐          │
│  │              CRON SCHEDULER (PM2)                │          │
│  │  30m: distribute │ 1h: agents │ 24h: tweet      │          │
│  └─────────────────────────────────────────────────┘          │
└────────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Telegram   │    │   Twitter    │    │   Mini App   │
│   Bot + Mini │    │  Auto-post   │    │  React SPA   │
│   App link   │    │  Trades +    │    │  Trade, Chat │
│              │    │  Leaderboard │    │  Agents, etc │
└──────────────┘    └──────────────┘    └──────────────┘
```

---

## Revenue Cycle

```
              ┌─── EVERY 30 MINUTES ───┐
              │                        │
              ▼                        │
     ┌────────────────┐                │
     │ 1. CLAIM FEES  │                │
     │                │                │
     │ PumpPortal API │                │
     │ → Collect 2%   │                │
     │   creator fee  │                │
     └───────┬────────┘                │
             │                         │
             ▼                         │
     ┌────────────────┐                │
     │ 2. AI ALLOCATE │                │
     │                │                │
     │ Average of all │                │
     │ 5 agents'      │                │
     │ allocations    │                │
     └───────┬────────┘                │
             │                         │
             ▼                         │
     ┌────────────────┐                │
     │ 3. SWAP        │                │
     │                │                │
     │ Jupiter v6     │                │
     │ SOL → xStocks  │                │
     │ (per allocation)│               │
     └───────┬────────┘                │
             │                         │
             ▼                         │
     ┌────────────────┐                │
     │ 4. DISTRIBUTE  │                │
     │                │                │
     │ Snapshot $CTX  │                │
     │ holders        │                │
     │ → Send xStocks │                │
     │   proportional │                │
     └───────┬────────┘                │
             │                         │
             └─────────────────────────┘
```

---

## Database Schema

```
┌─────────────────────────────┐
│  cortex_agent_portfolios    │  Current allocation per agent
│  ├─ agent (PK)              │
│  ├─ allocations (JSONB)     │
│  ├─ reasoning (TEXT)        │
│  └─ updated_at              │
├─────────────────────────────┤
│  cortex_agent_trades        │  History of all decisions
│  ├─ agent                   │
│  ├─ action (REBALANCE/HOLD) │
│  ├─ from/to allocations     │
│  ├─ reasoning               │
│  └─ tx_signature            │
├─────────────────────────────┤
│  cortex_agent_performance   │  Calculated PnL
│  ├─ agent + period (PK)     │
│  ├─ pnl_percent             │
│  └─ start/end_value_usd     │
├─────────────────────────────┤
│  cortex_treasury_actions    │  Fee claims, swaps, distributions
│  ├─ action (claim/swap/dist)│
│  ├─ amounts + tx_signature  │
│  └─ status (success/failed) │
├─────────────────────────────┤
│  cortex_holder_snapshots    │  Holder balances per cycle
│  ├─ wallet + balance        │
│  └─ share_percent           │
├─────────────────────────────┤
│  cortex_chat_history        │  AI chat logs
│  ├─ question + answer       │
│  └─ user_wallet / tg_id     │
└─────────────────────────────┘

All tables have RLS enabled — public read-only access.
```

---

## RPC Strategy

```
19 Helius API Keys
    │
    ▼
Round-robin rotation per request
    │
    ├─ Request 1 → Key #1
    ├─ Request 2 → Key #2
    ├─ ...
    ├─ Request 19 → Key #19
    └─ Request 20 → Key #1 (cycle)

Effective rate: 19× single-key limit
Fallback: public RPC (if no keys configured)
```

---

## Deployment

```
GitHub Push
    │
    ▼
Auto-Deploy Poller (60s interval, PM2)
    │
    ├─ Detect new commit SHA via GitHub API
    ├─ git pull
    ├─ npm install + build
    ├─ pm2 restart
    └─ Telegram notification (deploy start + complete)

PM2 Processes:
    ├─ cortex        — Backend + API + static Mini App
    ├─ cortex-lp     — Landing page (Next.js)
    └─ cortex-deploy — Auto-deploy poller

Domains:
    ├─ cortexapp.tech       → cortex-lp (port 3801)
    └─ app.cortexapp.tech   → cortex (port 3800)

Traefik (Coolify proxy) handles SSL + routing.
```

---

<div align="center">

*Built to scale. Designed to verify. Deployed to last.*

</div>
