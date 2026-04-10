<div align="center">

# Changelog

### All notable changes to Cortex

</div>

---

## v1.0.0 — Genesis (April 2026)

### Launch
- 5 AI agents live-trading 26 xStocks on Solana
- Telegram Mini App with 4 tabs (Trade, Agents, Ask AI, Portfolio)
- Telegram Bot [@CortexApp_bot](https://t.me/CortexApp_bot)
- Landing page at [cortexapp.tech](https://cortexapp.tech)
- Documentation at [cortexapp.tech/docs](https://cortexapp.tech/docs)

### AI Engine
- Claude Opus 4.6 (Anthropic) as primary AI
- Multi-provider fallback: Vertex AI Gemini → DeepSeek
- Per-stock AI analysis with market data context
- Real-time Google News integration per stock

### Trading
- 26 tokenized stocks (xStocks) from Backed Finance / Kraken
- Categories: ETFs, Tech, Crypto, Finance, Healthcare, Consumer, Commodity, Meme
- Real Jupiter v6 swap execution
- Wallet connect (Phantom + Backpack)

### Infrastructure
- PumpFun creator fee claiming via PumpPortal API
- xStock distribution engine (Token-2022 transferChecked)
- Helius RPC with 19 keys (round-robin rotation)
- Auto-deploy poller (GitHub → VPS in 60s)
- Supabase PostgreSQL with RLS
- PM2 process management
- Traefik SSL via Let's Encrypt

### Security
- Mint authority renounced, freeze revoked
- API keys in environment variables
- CORS restricted to known origins
- Admin endpoints protected
- All treasury ops logged with tx signatures

---

*Future releases will be documented here as they ship.*
