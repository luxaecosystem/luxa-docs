# Node & Validator Setup

Run a full node or validator on **LUXA Network (`luxa-1`)** using the official `luxa-chain` repository.

## Current Live Versions

Checked live on `luxa-1` on **December 30, 2026**:

- **Binary:** `luxad v2.0.0`
- **Cosmos SDK:** `v0.50.15`
- **CometBFT:** `0.38.26`
- **CosmWasm:** `wasmd v0.50.0`
- **Chain ID:** `luxa-1`

## 1. Prerequisites & Build

- Go 1.25+
- `make`, `gcc` / build essentials

```bash
git clone https://github.com/luxaecosystem/luxa-chain.git
cd luxa-chain
# Check the latest release/tag matching live luxad v2.0.0
make install
luxad version --long
```

## 2. Initialize & Download Genesis

```bash
luxad init "<YOUR_MONIKER>" --chain-id luxa-1
curl -sL https://luxaecosystem.xyz/genesis.json > $HOME/.luxa/config/genesis.json
```

## 3. Configure Persistent Peer

In `$HOME/.luxa/config/config.toml`:

```toml
persistent_peers = "c6eb98f7a65a5fd23ef5c9004d792ec9a8e0b803@51.170.130.74:26656"
```

## 4. Fast Sync (State Sync)

Configure `[statesync]` in `$HOME/.luxa/config/config.toml` to sync quickly from public RPC mirrors:

```toml
[statesync]
enable = true
rpc_servers = "https://rpc.nodesafe-app.xyz/luxa,https://rpc.luxaecosystem.xyz,https://luxa-rpc.onenov.xyz"
trust_height = 658000
trust_hash = "791B10DBFAC5DCDCC310F171BC7F4491BDEDD0B608D022E29BF8A17129A685C2"
# 2/3 of 21-day unbonding period
trust_period = "168h"
```

{% hint style="info" %}
Always verify the latest `trust_height` and `trust_hash` against at least two independent public RPCs (`rpc.luxaecosystem.xyz`, `luxa-rpc.onenov.xyz`, `rpc.nodesafe-app.xyz/luxa`) before starting a new validator.
{% endhint %}

## 5. Minimum Staking Specs

- **Max Active Validators:** `100`
- **Unbonding Time:** `21 days` (`1814400s`)
- **Bond Denom:** `uluxa`
- **Minimum Commission Rate:** `0%`
