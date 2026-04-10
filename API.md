<div align="center">

# Cortex API Documentation

### Public REST API — `app.cortexapp.tech/api`

</div>

---

## Base URL

```
https://app.cortexapp.tech/api
```

All endpoints return JSON. No authentication required for public endpoints.

---

## Endpoints

### Market Data

#### `GET /prices`

Returns real-time prices for all 26 xStocks.

**Query Parameters:**
| Param | Type | Description |
|:------|:-----|:------------|
| `category` | string | Filter by category: `etf`, `tech`, `crypto`, `finance`, `healthcare`, `consumer`, `commodity`, `meme` |

**Response:**
```json
{
  "prices": [
    {
      "ticker": "NVDAx",
      "name": "NVIDIA",
      "category": "tech",
      "mint": "Xsc9qvGR1efVDFGLrVsmkzv3qi45LTBjeUKSPmx9qEh",
      "price": 180.69,
      "change24h": -1.66,
      "volume24h": 54315.98,
      "marketCap": 22519615,
      "liquidity": 1567928.10,
      "lastUpdated": "2026-04-09T12:00:00.000Z"
    }
  ],
  "categories": [
    { "id": "all", "label": "All" },
    { "id": "tech", "label": "Tech" }
  ]
}
```

---

### Agents

#### `GET /agents`

Returns all 5 agents with current portfolios and performance.

**Response:**
```json
{
  "agents": [
    {
      "name": "VOLT",
      "strategy": "Tech Growth / Aggressive",
      "risk": "HIGH",
      "personality": "Tech is eating the world. I'm eating tech.",
      "rebalanceStyle": "2-3x per week, momentum-driven",
      "allocations": {
        "NVDAx": 50,
        "TSLAx": 30,
        "AAPLx": 20
      },
      "reasoning": "NVDA momentum strong, increasing position before earnings...",
      "pnl_weekly": 8.2,
      "updated_at": "2026-04-09T12:00:00.000Z"
    }
  ]
}
```

#### `GET /agents/:name`

Returns detailed info for a specific agent including trade history.

**Parameters:** `name` — Agent name (SENTINEL, VOLT, FLUX, APEX, ORACLE)

**Response:** Same as above, plus `trades` array with recent trade history.

---

#### `GET /leaderboard`

Returns agent performance rankings.

**Query Parameters:**
| Param | Type | Description |
|:------|:-----|:------------|
| `period` | string | `daily`, `weekly`, or `monthly` (default: `weekly`) |

**Response:**
```json
{
  "leaderboard": [
    {
      "agent": "VOLT",
      "period": "weekly",
      "pnl_percent": 8.2,
      "start_value_usd": 10000,
      "end_value_usd": 10820,
      "calculated_at": "2026-04-09T12:00:00.000Z"
    }
  ],
  "period": "weekly"
}
```

---

### Stock Detail

#### `GET /stock/:ticker`

Returns detailed information for a specific xStock, including which agents hold it.

**Response:**
```json
{
  "ticker": "TSLAx",
  "name": "Tesla",
  "category": "tech",
  "mint": "XsDoVfqeBukxuZHWhdvWHBhgEHjGNst4MLodqsJHzoB",
  "price": 342.89,
  "change24h": -5.60,
  "volume24h": 1153780.06,
  "marketCap": 49130698,
  "liquidity": 1567928.10,
  "agentHoldings": [
    { "agent": "VOLT", "allocation": 30 },
    { "agent": "APEX", "allocation": 100 }
  ]
}
```

#### `GET /stock/:ticker/analysis`

Returns AI-generated technical analysis for a stock. Powered by Claude Opus 4.6.

**Response:**
```json
{
  "ticker": "TSLAx",
  "analysis": "**Outlook: Short-term bearish.** TSLAx dropped 5.48% on heavy volume...\n\n**Key Levels:** Watch $340 support...\n\n**Recommendation:** Wait for stabilization..."
}
```

#### `GET /stock/:ticker/news`

Returns recent news headlines for a stock from Google News.

**Response:**
```json
{
  "ticker": "TSLAx",
  "news": [
    {
      "headline": "Tesla Releases 'Sentient' FSD 14.3. The Stock Is Jumping.",
      "summary": "",
      "sentiment": "bullish",
      "source": "Investor's Business Daily",
      "sourceUrl": "https://...",
      "link": "https://news.google.com/...",
      "time": "2h ago"
    }
  ]
}
```

---

### AI Chat

#### `POST /chat`

Ask Cortex AI any question about xStocks, agents, or market conditions.

**Request Body:**
```json
{
  "question": "Should I buy NVDAx right now?"
}
```

**Response:**
```json
{
  "question": "Should I buy NVDAx right now?",
  "answer": "Looking at NVDAx right now — it's trading at $180.70, down 1.64% in 24h...\n\nVOLT is heavily allocated at 50%..."
}
```

**Limits:** Question max 500 characters.

---

### Treasury

#### `GET /treasury`

Returns treasury wallet info and recent actions.

**Response:**
```json
{
  "wallet": "5abc...xyz",
  "balance_sol": 0.025,
  "recent_actions": [
    {
      "action": "swap",
      "amount_sol": 0.1,
      "xstock_ticker": "NVDAx",
      "xstock_amount": 0.000553,
      "tx_signature": "5abc...",
      "status": "success",
      "created_at": "2026-04-09T12:00:00.000Z"
    }
  ]
}
```

---

### Recent Trades

#### `GET /trades`

Returns recent agent trade decisions across all agents.

**Query Parameters:**
| Param | Type | Description |
|:------|:-----|:------------|
| `limit` | number | Max results (default: 50, max: 100) |

---

### Health

#### `GET /health`

System health check.

**Response:**
```json
{
  "status": "ok",
  "treasury_sol": 0.025,
  "rpc": {
    "totalKeys": 19,
    "currentIndex": 5,
    "currentUrl": "helius-rpc.com (key #6/19)"
  },
  "agents": ["SENTINEL", "VOLT", "FLUX", "APEX", "ORACLE"],
  "xstocks": ["SPYx", "QQQx", "NVDAx", "..."],
  "timestamp": "2026-04-09T12:00:00.000Z"
}
```

---

## Rate Limits

| Endpoint | Limit |
|:---------|:------|
| `/prices` | 60 req/min (cached 60s) |
| `/agents` | 60 req/min |
| `/chat` | 10 req/min |
| `/stock/:ticker/analysis` | 5 req/min |
| `/stock/:ticker/news` | 10 req/min |

---

## Data Sources

| Data | Source | Update |
|:-----|:-------|:-------|
| xStock Prices | DexScreener API | 60s cache |
| AI Analysis | Claude Opus 4.6 (Vertex AI) | On-demand |
| News | Google News RSS | On-demand |
| Agent Decisions | Internal AI engine | Every 1 hour |
| Treasury | Solana RPC (Helius) | Real-time |

---

<div align="center">

*Built for developers. Verified on-chain. Open data.*

</div>
