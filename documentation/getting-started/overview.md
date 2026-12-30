# Overview

**LUXA Ecosystem** is an interconnected blockchain and Web3 infrastructure stack engineered around sovereignty, interchain interoperability, and client-side self-custody.

## The Four Pillars

1. **LUXA Layer-1 (`luxa-1`)**
   A sovereign Cosmos SDK Proof-of-Stake blockchain with CosmWasm smart contracts (`wasmd v0.50.0`), fast CometBFT finality, 21-day unbonding, and **10 active mainnet IBC transfer channels** linking native liquidity to Osmosis, Cosmos Hub, Celestia, Noble, Injective, Akash, Neutron, Kava, GenesisL1, and Secret Network.

2. **Spider Vault Suite**
   A unified multichain user experience covering **Cosmos IBC**, **EVM** (Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, Avalanche), and **Bitcoin Native SegWit (`bc1q...`)**:
   - **Wallet** (`spidervault.app`) — Browser extensions (Chrome, Edge, Firefox) and Android releases.
   - **Hub** (`hub.spidervault.app`) — Trading terminal, cross-chain swaps, perpetuals, multichain portfolio, and status page.
   - **Scan** (`scan.spidervault.app`) — Multi-chain explorer spanning 40+ mainnets with staking, governance, IBC relayers, and Chain Info references.
   - **API** (`api.spidervault.app`) — OpenAPI 3.1.0 documentation rendered via Scalar API Reference.

3. **Developer Stack**
   - **LX Language (`luxa-lang` / `luxac`)** — Dual-target smart contract language compiling a single `.lx` source file to both **CosmWasm (Rust)** and **EVM (Solidity `^0.8.20`)**.
   - **IBC Rescue Hub** — Open-source, client-side recovery utility for tracing and unwinding stuck multi-hop IBC tokens.

4. **Community & Accessibility**
   - Multilingual Telegram Web3 onboarding bots (Global, Arabic, Galaxy Quest), official announcements, and open-source repositories published under [`github.com/luxaecosystem`](https://github.com/luxaecosystem) and [`github.com/luxa-network`](https://github.com/luxa-network).
