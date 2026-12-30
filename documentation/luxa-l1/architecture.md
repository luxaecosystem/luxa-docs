# Architecture & Specifications

**LUXA Network** (`luxa-1`) is a sovereign Proof-of-Stake Layer-1 blockchain built on the Cosmos SDK stack with native CosmWasm smart contracts and ICS-20 IBC interoperability.

## Live Network Parameters

Checked live against `luxa-1` public REST (`/cosmos/base/tendermint/v1beta1/node_info` and `/cosmos/staking/v1beta1/params`) on **December 30, 2026**:

| Parameter | Value |
| :--- | :--- |
| **Chain ID** | `luxa-1` |
| **Application Binary** | `luxad` **`v2.0.0`** |
| **Cosmos SDK** | **`v0.50.15`** |
| **Consensus Engine** | **CometBFT `0.38.26`** |
| **Smart Contracts** | CosmWasm (`wasmd v0.50.0` enabled at genesis) |
| **Bech32 Account Prefix** | `luxa` |
| **SLIP-0044 Coin Type** | `118` |
| **Bond Denomination** | `uluxa` (`1 LUXA = 1,000,000 uluxa`) |
| **Unbonding Period** | `1,814,400s` (**21 days**) |
| **Max Active Validators** | `100` |
| **Max Entries (Unbond/Redelegate)** | `7` |
| **Historical Entries** | `10,000` |
| **Min Commission Rate** | `0%` |
| **Genesis Time** | `2026-10-08T14:59:10Z` |

{% hint style="info" %}
You can inspect real-time node info, live blocks, staking pool, and REST examples interactively at [scan.spidervault.app/luxa/info](https://scan.spidervault.app/luxa/info).
{% endhint %}

## CosmWasm & Smart Contract Support

The `wasm` module is enabled directly on `luxa-1`, allowing developers to deploy Rust-based CosmWasm contracts or author dual-target contracts using **LX Language (`luxa-lang`)**, which compiles `.lx` source files to both CosmWasm (Rust) and EVM (Solidity `^0.8.20`).
