# Spider Vault Wallet

**Spider Vault** ([spidervault.app](https://spidervault.app)) is a non-custodial multichain wallet engineered for **Cosmos IBC**, **EVM**, **Bitcoin Native SegWit (`bc1q...`)**, and **Pi Network (`G...`)**.

- **Portal:** [spidervault.app](https://spidervault.app)
- **Downloads:** [spidervault.app/get](https://spidervault.app/get) · [GitHub Releases](https://github.com/luxaecosystem/Spider-Vault)
- **Platforms:** Chrome, Edge, Firefox (`v2.0.9`), and Android (`v2.0.6`).

## Supported Ecosystems

- **Cosmos IBC:** Core mainnets (`LUXA L1` pinned at top, Cosmos Hub, Osmosis, Noble, Neutron, Celestia, Akash, Injective, Kava, dYdX Chain, Secret Network, GenesisL1, and more) plus **200+ Cosmos Directory** chains and an **`All Chains (incl. Unlisted)`** toggle.
- **EVM:** Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, and Avalanche.
- **Bitcoin:** Native SegWit (`bc1q...`).
- **Pi Network (`PI`):** Pure-JS RFC 8032 `Ed25519` + `SLIP-0010` (`m/44'/314159'/0'`), live balance/reserve in **Overview**, Receive QR, `Payment` / `CreateAccount` / `MemoText` sending, and history links to `scan.spidervault.app/pi/tx/...`. See [Pi Network Integration](pi-network.md).

## Security Architecture

- **Client-Side Encryption:** Recovery phrases and private keys are encrypted locally with **AES-256-GCM** using **PBKDF2 (210,000 iterations)**.
- **Zero Custody / Zero Tracking:** Private keys never leave your device, with zero telemetry or behavioral tracking.
- **Transparent Posture:** Read our honest audit status and disclosure policy at [spidervault.app/security](https://spidervault.app/security).

## Global Gas & Fees Engine

Transactions never get permanently stuck behind hardcoded gas limits:

- **Automatic Simulation:** Default **`Auto · 1.45×`** simulation across Cosmos, IBC, LUXA CW20/Native, Skip Swap, and EVM.
- **One-Shot Auto-Retry:** Automatically retries once if a node returns `out of gas` or `insufficient fee`.
- **User Control:** Open **Settings → Advanced → Gas & Fees** to pick:
  - Fee tiers: **Low (`0.85×`)**, **Average (`1.0×`)**, **High (`1.5×`)**
  - Mode: **Auto (Simulate)** with custom multiplier (`1.15×–3.0×`) or **Custom Limit** presets (`250k`, `350k`, `500k`, `1M`)
  - Saved globally under `spider_gas_settings_v1` with instant **Save** / **Reset**.

## Built-In Cross-Chain Swaps & Grouped Balances

- **Grouped Token View:** Multi-chain tokens (such as `USDC`, `ATOM`, `LUXA`) collapse into a single row showing overlapping chain badges and `+N`. Expanding reveals every native and `[IBC]` chain balance with `< $0.01` dust formatting.
- **Accurate Route Detection:** Displays real bridge/provider metadata (**Circle CCTP v2**, **Circle CCTP**, **IBC**, **Axelar**, **Hyperlane**, **Stargate**, **LayerZero**) plus zero-gas EVM warnings before signing.
