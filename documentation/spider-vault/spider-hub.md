# Spider Hub (DEX, Perps & Portfolio)

**Spider Hub** ([hub.spidervault.app](https://hub.spidervault.app)) is the unified multichain trading terminal, portfolio dashboard, perpetuals interface, and service status monitor built on Next.js Edge and Cloudflare Pages.

## Modules

| Module | Live URL | Capabilities |
| :--- | :--- | :--- |
| **Swap & Markets** | [hub.spidervault.app](https://hub.spidervault.app) | Live charts, cross-chain swaps (Cosmos IBC, Circle CCTP, EVM), Arbitrum markets (`ARB/USDC`, `ARB/ETH`) |
| **Perpetuals** | [perps.spidervault.app](https://perps.spidervault.app) | On-chain perpetuals interface with live order books & funding rates |
| **dYdX Terminal** | [hub.spidervault.app/dydx](https://hub.spidervault.app/dydx) | Dedicated dYdX v4 perpetuals view |
| **Portfolio & Staking** | [hub.spidervault.app/portfolio](https://hub.spidervault.app/portfolio) | Multichain portfolio tracking, staking allocations, and IBC balances |
| **Multisig** | [hub.spidervault.app/multisig](https://hub.spidervault.app/multisig) | Multi-signature account management |
| **Network Status** | [hub.spidervault.app/status](https://hub.spidervault.app/status) | Live RPC/REST/service health checks |

## Technical Highlights

- **Keplr / MetaMask / Spider Vault Grouped Table:** When viewing **All** chains, balances with the same symbol (`USDC`, `ATOM`, `LUXA`) automatically aggregate across Cosmos and EVM networks. Clicking a row expands per-chain native and `[IBC]` balances with real chain icons and `< $0.01` formatting.
- **IBC v10 Native Resolution:** Queries `/ibc/apps/transfer/v1/denoms/{hash}` first with fallback to legacy `/denom_traces/{hash}`, supporting Cosmos Hub, Neutron, Osmosis, Noble, Akash, dYdX Chain, and more.
- **Arbitrum One `Multicall3` Scanner:** Scans Skip Go's ERC-20 catalog on Arbitrum (`42161`) in chunks with automatic fallback to core assets (`USDC`, `USDC.E`, `USDT`, `ARB`, `WETH`, `WBTC`).
- **Cloudflare Subrequest Resilience:** Batches Cosmos balance calls in groups of **2 chains per Worker invocation** and pre-maps canonical Osmosis, Neutron, Cosmos Hub, and dYdX IBC denoms so no balance is silently dropped under Edge subrequest limits.
- **Smart Pi Network Overview:** When a connected wallet holds a `G...` Pi address, Spider Hub automatically detects it, shows live `PI` balance, USD/EUR valuation (via `/api/oracle` with CoinGecko + DefiLlama fallback), reserve status, and **Send PI / Receive PI** actions. Unlisted swap assets (like `PI`) transparently guide users instead of showing broken routes.
- **Standalone Perps Subdomain & TradFi (`xyz:SP500`):** [perps.spidervault.app](https://perps.spidervault.app) hosts **242** live perpetual markets including **7 curated Hyperliquid HIP-3 TradFi markets** (`S&P 500` `50x`, `Nasdaq 100` `30x`, `Nvidia`, `Tesla`, `Gold`, `Silver`, `Crude Oil`). The Hub header also displays a live **`S&P 500 (^GSPC)` Macro Pulse** badge (`/api/market-index`), and **Alerts** require both a connected wallet and verified Google sign-in. See [TradFi Perps & S&P 500](spider-perps-tradfi.md).
- **Multi-Source Pricing & Status Health:** `/api/market-cg/[id]` and `/api/status` automatically fall back across **CoinGecko → stale cache → CoinPaprika + DefiLlama**, eliminating Cloudflare Edge `429` false outages.
- **Live Multichain Endpoint:** `POST https://hub.spidervault.app/api/multichain` accepts `{ addresses, evmAddress, btcAddress, piAddress }` and returns structured balances, staking delegations, rewards, and APR estimates.
- **Edge Proxies:**
  - `GET/POST /api/pi/*` — strict CORS-enabled proxy to Pi Network Horizon `28.0.1` (`api.mainnet.minepi.com`).
  - `GET /api/market-oi?symbol=` — live aggregated USD Perps Open Interest from **Hyperliquid** and **OKX**.
  - `GET /api/market-cg/{id}?mode=` — Edge-cached CoinGecko proxy (`detail`, `price`, `chart`) with CoinPaprika + DefiLlama fallback.
