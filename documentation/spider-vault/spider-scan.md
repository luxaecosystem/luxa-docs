# Spider Scan (41-Chain Explorer)

**Spider Scan** ([scan.spidervault.app](https://scan.spidervault.app)) is an open, fast, multi-chain block explorer covering **41 mainnets** (40 Cosmos IBC chains + **Pi Network**) and testnets — engineered with live market telemetry, deep transaction decoding, and Supabase-synced Watchlist tracking.

![Spider Scan 41-mainnet overview with live 24h price chart, staking ratio, validators, and Watchlist](../.gitbook/assets/spider-scan-overview.jpg)

## Deep Transaction Inspector

![Spider Scan transaction detail view showing status, block height, gas usage, timestamp, and decoded IBC MsgTransfer JSON](../.gitbook/assets/spider-scan-tx-detail.jpg)

Every transaction opens a clean, instant inspector built for both everyday users and validators/developers:

- **At-a-Glance KPIs:** **`STATUS`** (`Success` / error code), **`BLOCK`** height, **`GAS USED / WANTED`** with utilization percentage, and **`TIME`** (both relative e.g. `2h 34m ago` and exact **UTC** timestamp).
- **One-Click Copy Hash** and full **decoded message payloads** (e.g., `/ibc.applications.transfer.v1.MsgTransfer` showing `source_channel`, `denom`, `amount`, `sender`, `receiver`, and full CosmWasm/Skip memo JSON).
- **Seamless Ecosystem Integration:** Every swap inside **Spider Vault Wallet** and **Spider Hub** links directly to its exact verified transaction on Spider Scan.

## Key Features

- **Mainnet-First Navigation:** Opens directly on mainnet networks with clean short testnet labels and custom `MAINNET` / `TESTNET` badges in the sidebar.
- **Token Market Card:** CoinGecko-style market panel powered by Spider Hub's Edge-cached proxy (`/api/market-cg/{id}`), live aggregated **Perps Open Interest** (**Hyperliquid + OKX** via `/api/market-oi`), supply stats, and a real **Watchlist** counter backed by Supabase RLS.
- **Pi Network Explorer (`/pi`):** Dedicated ledgers, transactions, `G...` accounts, and Scalar-style `/pi/info` backed by the Horizon `28.0.1` Edge proxy. See [Pi Network Integration](pi-network.md).
- **Pro Blocks Explorer (`/:chain/blocks`):** Displays comma-formatted block heights, uppercase HEX hashes, real circular **validator avatars + clickable monikers** (resolved via `SHA-256(consensus_pubkey)`), TX counts, human-readable relative times, **`Go to height`** jump input, and 8-second auto-refresh.
- **Scalar-Style Chain Info (`/:chain/info`):** Two-column API & network reference matching `api.spidervault.app`:
  - Public `REST` / `RPC` servers with **Copy**, **Test**, and mirror toggles.
  - Network specification grid (`Chain ID`, `Base Denom`, `Display Asset`, `Decimals`, `Prefix`).
  - Interactive **REST Endpoint Explorer** (**Node Info**, **Latest Block**, **Staking Pool**, **Base Denom Supply**) with live **`Test Request`**.
  - Sticky right column with `cURL` / `JS` / `Python` / `Go` code snippets, live node response viewer, and wallet chain configuration.
- **Spider Hub Showcase (`/:chain/defi`):** Integrated showcase linking directly to [hub.spidervault.app](https://hub.spidervault.app), including the **Pre-listing** card on `luxa-1`.
- **Staking, Governance & IBC Relayers:** Full validator listings, proposals, active IBC channels, contracts, accounts, and chain statistics.

## Useful Direct Links

- **LUXA L1 Overview:** [scan.spidervault.app/luxa](https://scan.spidervault.app/luxa)
- **LUXA L1 Blocks:** [scan.spidervault.app/luxa/blocks](https://scan.spidervault.app/luxa/blocks)
- **LUXA L1 Chain Info:** [scan.spidervault.app/luxa/info](https://scan.spidervault.app/luxa/info)
- **LUXA L1 Spider Hub:** [scan.spidervault.app/luxa/defi](https://scan.spidervault.app/luxa/defi)
- **Pi Network Overview:** [scan.spidervault.app/pi](https://scan.spidervault.app/pi)
- **Pi Network Chain Info:** [scan.spidervault.app/pi/info](https://scan.spidervault.app/pi/info)
