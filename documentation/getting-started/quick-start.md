# Quick Start

Get up and running with **LUXA Ecosystem** and **Spider Vault** in a few minutes.

## 1. Install Spider Vault

Download Spider Vault only from official links:

- **Download Hub:** [spidervault.app/get](https://spidervault.app/get)
- **GitHub Releases:** [github.com/luxaecosystem/Spider-Vault](https://github.com/luxaecosystem/Spider-Vault)
- **Supported Platforms:** Chrome, Edge, Firefox, and Android.

{% hint style="info" %}
During setup, write down your recovery phrase offline. Keys are encrypted locally with **AES-256-GCM** and **PBKDF2 (210,000 iterations)** — they never leave your device.
{% endhint %}

## 2. Enable LUXA L1 and Additional Networks

`LUXA L1` (`luxa-1`) is pinned at the top of the chain manager in Spider Vault.

- Open **Manage Chains** inside Spider Vault to enable Cosmos IBC networks (core chains + 200+ Cosmos Directory networks), **EVM** networks, or toggle **All Chains (incl. Unlisted)**.
- Your `luxa1...` address uses SLIP-0044 coin type `118` and the `luxa` Bech32 prefix.

## 3. Configure Gas & Fees (Optional)

Spider Vault automatically simulates gas on-chain (`Auto · 1.45×` default) and performs a single auto-retry if a transaction runs out of gas or needs a higher fee.

To customize gas manually across Cosmos, IBC, LUXA, Swap, and EVM:
1. Open **Settings → Advanced → Gas & Fees**.
2. Choose a fee tier (**Low `0.85×`**, **Average `1.0×`**, **High `1.5×`**).
3. Keep **Auto (Simulate)** enabled with your preferred safety multiplier (`1.15×–3.0×`), or set a **Custom Limit** (`250k / 350k / 500k / 1M`).
4. Click **Save**.

## 4. Trade, Track & Explore

- **Swap & Trade:** Open [hub.spidervault.app](https://hub.spidervault.app) to connect Spider Vault, view multichain markets, and execute swaps or spot orders on [spot.spidervault.app](https://spot.spidervault.app).
- **Inspect Grouped Balances:** In the wallet panel on Spider Hub, click any multi-chain token row (`USDC`, `ATOM`, `LUXA`) to expand every native and `[IBC]` balance across Cosmos and EVM networks.
- **Verify On-Chain Activity:** Visit [scan.spidervault.app/luxa](https://scan.spidervault.app/luxa) to inspect blocks, transactions, validators, proposals, and IBC relayers.
