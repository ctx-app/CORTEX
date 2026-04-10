<div align="center">

# Security

### How Cortex Protects Your Assets

</div>

---

## Token Security

| Check | Status | Detail |
|:------|:------:|:-------|
| Mint Authority | Renounced | No new $CTX tokens can ever be minted |
| Freeze Authority | Revoked | No one can freeze or block token transfers |
| Tax | 0% / 0% | Zero tax on buy and sell |
| LP | Burned | Liquidity pool burned by PumpFun on migration |
| Dev Tokens | Locked | ~3% dev buy, locked for 1 year on-chain |

## xStocks Custody

xStocks are issued by **Backed Finance AG** (Switzerland), acquired by **Kraken** in 2025.

| Layer | Protection |
|:------|:-----------|
| **Backing** | 1:1 — every xStock token is backed by a real share |
| **Custodian** | Segregated accounts at regulated custodians (CH + US) |
| **Structure** | Bankruptcy-remote SPV — issuer failure won't affect your shares |
| **Verification** | On-chain supply matches custodian reports |
| **Standard** | Solana Token-2022 with transfer hooks |

## Infrastructure Security

### API & Backend

- All API keys stored in **environment variables** — never in source code
- CORS restricted to known origins (`app.cortexapp.tech`, `cortexapp.tech`)
- Admin endpoints require secret authentication header
- Supabase Row Level Security (RLS) — public can only read, not write
- Rate limiting on AI chat endpoints

### Blockchain

- RPC access via **Helius** (19 dedicated keys, round-robin rotation)
- Jupiter Aggregator for best-price swap routing with slippage protection
- All treasury operations logged with on-chain transaction signatures
- Per-stock swap cap (0.1 SOL per cycle) prevents over-concentration

### Data & Privacy

- No user data collected beyond wallet addresses (for distributions)
- No KYC required
- All agent decisions publicly visible
- Chat conversations not permanently stored
- SSL/HTTPS on all endpoints (Let's Encrypt)

## AI Safety

| Measure | Implementation |
|:--------|:---------------|
| **Multi-provider** | Claude Opus 4.6 (primary) with Vertex AI + DeepSeek fallback |
| **Output validation** | AI responses parsed as JSON, validated before execution |
| **Allocation constraints** | Must sum to 100%, only known tickers, no negative values |
| **Swap cap** | Maximum 0.1 SOL per xStock per distribution cycle |
| **Transparency** | Every agent decision logged with reasoning text |

## Treasury Operations

```
Fee Claim → SOL in Treasury → AI Allocation → Jupiter Swap → xStock Distribution
     ↑                                                              ↓
     └──── All steps produce on-chain tx signatures ────────────────┘
```

- Treasury wallet is public and auditable
- Every action (claim, swap, distribute) recorded in database with tx signature
- No manual withdrawal functions — treasury operates autonomously via cron
- Distribution proportional to holder balance (snapshot-based)

## Reporting Vulnerabilities

If you discover a security vulnerability, please report it responsibly:

- **DO NOT** open a public issue
- Contact the team directly via Telegram
- Include steps to reproduce
- Allow 72 hours for initial response

We take security seriously and will work to address valid reports promptly.

---

<div align="center">

*Security is not a feature — it's a foundation.*

</div>
