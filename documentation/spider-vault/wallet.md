# Spider Vault Wallet

![Spider Vault Wallet — Your Sovereign Multi-Chain Vault](../.gitbook/assets/spider-vault-wallet-header.jpg)

**Spider Vault** ([spidervault.app](https://spidervault.app)) is a non-custodial multichain wallet that evolved from **Cosmos IBC** into a single unified vault for **Cosmos (`200+` chains)**, **EVM**, **Bitcoin Native SegWit (`bc1q...`)**, **THORChain (`thor1...`)**, and **Pi Network (`G...`)** — using one encrypted seed phrase across all networks.

- **Portal:** [spidervault.app](https://spidervault.app)
- **Downloads:** [spidervault.app/get](https://spidervault.app/get) · [GitHub Releases](https://github.com/luxaecosystem/Spider-Vault)
- **Platforms:** Chrome, Edge, Firefox (published `v2.0.9`; **`v2.1.0`** adds Desktop-first **Scan & Pay + WalletConnect v2**), and Android (`v2.0.6`).

## One Wallet, Multiple Networks

- **Cosmos IBC:** Core mainnets (`LUXA L1` pinned at top, Cosmos Hub, Osmosis, Noble, Neutron, Celestia, Akash, Injective, Kava, dYdX Chain, Secret Network, GenesisL1, and more) plus **200+ Cosmos Directory** chains and an **`All Chains (incl. Unlisted)`** toggle.
- **EVM (`ETH · Arbitrum · Base · OP`):** One `0x...` address across Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, and Avalanche.
- **Bitcoin:** Native SegWit (`bc1q...`).
- **THORChain:** Native `RUNE` (`thor1...`, coin type `931`).
- **Pi Network (`PI`):** Pure-JS RFC 8032 `Ed25519` + `SLIP-0010` (`m/44'/314159'/0'`), live balance/reserve in **Overview**, Receive QR, `Payment` / `CreateAccount` / `MemoText` sending, and history links to `scan.spidervault.app/pi/tx/...`. See [Pi Network Integration](pi-network.md).
- **Scan & Pay (QR & WalletConnect v2):** Read any QR directly from your open browser tab (`Scan Current Tab`, `Ctrl+V` paste, drag & drop, or optional camera) and pay **Coinbase Commerce, Porkbun, Uniswap, and 480+ WalletConnect dApps** directly from desktop Chrome, Edge, or Firefox. See [Scan & Pay (QR & WalletConnect v2)](scan-and-pay.md).

## Security Architecture

- **Client-Side Encryption:** Recovery phrases and private keys are encrypted locally with **AES-256-GCM** using **PBKDF2 (210,000 iterations)**.
- **Strict Address Isolation:** Non-Cosmos prefixes (`0x`, `G`, `bc1`, `bc`) are strictly blocked from Cosmos Bech32 conversion so every ecosystem always displays and uses its genuine native address (`evmAddress`, `piAddress`, `btcAddress`).
- **Zero Custody / Zero Tracking:** Private keys never leave your device, with zero telemetry or behavioral tracking.
- **Transparent Posture:** Read our honest audit status and disclosure policy at [spidervault.app/security](https://spidervault.app/security).

## Global Gas & Fees Engine

![Spider Vault Global Gas & Fees settings](../.gitbook/assets/gas-and-fees-settings.png)

Spider Vault gives you full control over gas and fees across **every chain and operation** (**Send, IBC Transfer, Swap, LUXA & EVM**) so transactions never get stuck behind rigid hardcoded limits:

- **Fee Tier:** Choose between **Low (`0.85×`)**, **Average (`1.0×` default)**, and **High (`1.5×`)** priority fees.
- **Gas Limit Mode:**
  - **`Auto (Simulate)`** *(default)* — simulates every transaction on-chain before broadcasting and applies a customizable **Simulation Buffer (Multiplier)** with one-click presets (**`1.3×`**, **`1.45×`**, **`1.75×`**, **`2.0×`**, or custom value).
  - **`Custom Limit`** — set an exact gas limit manually (`250k`, `350k`, `500k`, `1M`, or custom) when interacting with complex smart contracts.
- **One-Shot Auto-Retry:** If a node underestimates gas and returns `out of gas` or `insufficient fee`, Spider Vault automatically retries once with a higher buffer.
- **Instant Save & Reset:** Saved globally in the extension (`spider_gas_settings_v1`) via **Save Gas Settings**, with **Reset Default** available anytime.

Open **Settings → Gas & Fees** to customize your setup.

## Built-In Cross-Chain Swaps & Grouped Balances

- **Grouped Token View:** Multi-chain tokens (such as `USDC`, `ATOM`, `LUXA`) collapse into a single row showing overlapping chain badges and `+N`. Expanding reveals every native and `[IBC]` chain balance with `< $0.01` dust formatting.
- **Accurate Route Detection:** Displays real bridge/provider metadata (**Circle CCTP v2**, **Circle CCTP**, **IBC**, **Axelar**, **Hyperlane**, **Stargate**, **LayerZero**) plus zero-gas EVM warnings before signing.
