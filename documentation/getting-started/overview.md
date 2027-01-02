# Overview

**LUXA Ecosystem** is an interconnected blockchain and Web3 infrastructure stack engineered around sovereignty, interchain interoperability, and client-side self-custody.

## The Multichain Shift: Born on Cosmos, Built for Every Network

What started as a **Cosmos SDK** ecosystem around **`luxa-1`** has evolved into a **unified multichain architecture**. Rather than forcing users to juggle separate wallets for Cosmos, EVM, Bitcoin, and Pi Network, **Spider Vault** derives every network's native key type locally from one encrypted vault:

- **Cosmos (`secp256k1`, Bech32):** `luxa1...`, `cosmos1...`, `osmo1...`, `noble1...`, `dydx1...`, `inj1...`, and 200+ IBC chains.
- **EVM (`secp256k1`, `coinType 60`):** One `0x...` address usable across **Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, and Avalanche**.
- **Bitcoin (`Native SegWit`):** `bc1q...`.
- **THORChain (`coinType 931`):** `thor1...`.
- **Pi Network (`Ed25519` / `SLIP-0010`, `coinType 314159`):** Native `G...` address with client-side XDR signing, live balance/reserve view, and `scan.spidervault.app/pi` exploration.

Each network keeps its **exact native cryptography and address format** — Cosmos Bech32 conversion is strictly isolated from `0x`, `G`, and `bc1` addresses.

## The Four Pillars

1. **LUXA Layer-1 (`luxa-1`)**
   A sovereign Cosmos SDK Proof-of-Stake blockchain with CosmWasm smart contracts (`wasmd v0.50.0`), fast CometBFT finality, 21-day unbonding, and **10 active mainnet IBC transfer channels** linking native liquidity to Osmosis, Cosmos Hub, Celestia, Noble, Injective, Akash, Neutron, Kava, GenesisL1, and Secret Network.

2. **Spider Vault Suite**
   A unified multichain user experience covering **Cosmos IBC**, **EVM** (Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, Avalanche), **Bitcoin Native SegWit (`bc1q...`)**, **THORChain (`thor1...`)**, and **Pi Network (`G...`)**:
   - **Wallet** (`spidervault.app`) — Browser extensions (Chrome, Edge, Firefox) and Android releases.
   - **Hub** (`hub.spidervault.app`) — Trading terminal, cross-chain swaps, smart Pi Network Overview, multichain portfolio, and status page.
   - **Spot** (`spot.spidervault.app`) — Standalone on-chain spot orderbook interface linked directly to Spider Hub.
   - **Scan** (`scan.spidervault.app`) — Multi-chain explorer spanning **41 mainnets** (including Pi Network) with Watchlist, staking, governance, IBC relayers, and Scalar Chain Info references.
   - **API** (`api.spidervault.app`) — OpenAPI 3.1.0 (`v1.2.0`) documentation rendered via Scalar API Reference.

3. **Developer Stack**
   - **LX Language (`luxa-lang` / `luxac`)** — Dual-target smart contract language compiling a single `.lx` source file to both **CosmWasm (Rust)** and **EVM (Solidity `^0.8.20`)**.
   - **IBC Rescue Hub** — Open-source, client-side recovery utility for tracing and unwinding stuck multi-hop IBC tokens.

4. **Community & Accessibility**
   - Multilingual Telegram Web3 onboarding bots (Global, Arabic, Galaxy Quest), official announcements, and open-source repositories published under [`github.com/luxaecosystem`](https://github.com/luxaecosystem) and [`github.com/luxa-network`](https://github.com/luxa-network).
