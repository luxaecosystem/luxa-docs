# TradFi Perps & S&P 500 (`xyz:SP500`)

**Spider Perps** ([perps.spidervault.app](https://perps.spidervault.app)) goes beyond crypto perpetuals by bringing **institutional-liquidity TradFi markets** — led by the **S&P 500 (`xyz:SP500`, up to `50x`)** — on-chain through **Hyperliquid HIP-3 (`Trade[XYZ]`)**, using the exact same **USDC** collateral and **EVM (`0x...`)** wallet as crypto perps.

![Spider Perps trading terminal showing S&P 500 (xyz:SP500 · 50x) and curated TradFi markets](../.gitbook/assets/spider-perps-sp500-tradfi.jpg)

---

## Live TradFi Markets (`tradfi` Tab)

Filter instantly between **`All (242)`**, **`Crypto`**, and **`tradfi (7)`** inside the market selector dropdown (or jump to the dedicated **`TradFi (7)`** bottom tab). Every asset displays its **official logo** and the blue **`tradfi`** badge:

| Market | Asset | Asset ID (HIP-3) | Collateral | Max Leverage |
| :--- | :--- | :---: | :---: | :---: |
| **`xyz:SP500`** | **S&P 500 Index** | `110052` | `USDC` | **`50x`** |
| **`xyz:XYZ100`** | **Nasdaq 100 Index** | `110000` | `USDC` | **`30x`** |
| **`xyz:NVDA`** | **Nvidia** | `110002` | `USDC` | **`10x`** |
| **`xyz:TSLA`** | **Tesla** | `110001` | `USDC` | **`20x`** |
| **`xyz:GOLD`** | **Gold** | `110003` | `USDC` | **`25x`** |
| **`xyz:SILVER`** | **Silver** | `110026` | `USDC` | **`25x`** |
| **`xyz:CL`** | **Crude Oil** | `110029` | `USDC` | **`20x`** |

{% hint style="warning" %}
Do **not** confuse **`xyz:SP500`** (real S&P 500 perpetual index) with the core Hyperliquid ticker `SPX` (memecoin `SPX6900`). Spider Perps labels **`xyz:SP500`** clearly as **`S&P 500`** with the blue **`tradfi`** badge and links directly via [perps.spidervault.app/?coin=xyz:SP500](https://perps.spidervault.app/?coin=xyz:SP500).
{% endhint %}

---

## Macro Pulse `^GSPC` on Spider Hub

**Spider Hub** ([hub.spidervault.app](https://hub.spidervault.app)) displays a live **`S&P 500 (^GSPC)`** Macro Pulse badge right in the navigation bar powered by the Edge-cached endpoint **`/api/market-index`** (`60s` cache from Yahoo Finance with automatic fallback to Hyperliquid's `xyz:SP500` mark price). Clicking it jumps straight to **`perps.spidervault.app/?coin=xyz:SP500`**.

---

## Technical Highlights & Self-Custody

- **Perpetual Futures (Not Spot Swap):** TradFi markets on Hyperliquid HIP-3 are cash-settled perpetual contracts (`Long` / `Short` with `USDC` margin, `Cross` or `Isolated`), not spot tokenized shares requiring issuer KYC.
- **Unified Position & Portfolio Tracking:** Both **`/api/hyperliquid?type=user`** and **`/api/hl-portfolio`** merge core crypto positions and `dex: "xyz"` HIP-3 positions automatically so open S&P 500 / Nasdaq / Gold positions appear alongside BTC and ETH.
- **Case-Safe Routing:** Hyperliquid requires lowercase `dex:` prefixes (`xyz:SP500`). Spider Hub normalizes every request (`normalizeHlCoin`) across `l2Book`, `recentTrades`, and `candleSnapshot`.
- **Single Approval, Same Fee:** Uses the exact same one-time `approveBuilderFee` (`0.05%`, protocol max `0.10%`) and trade-only **1-Click Agent** key as crypto perpetuals — zero extra approvals and zero withdrawal permissions granted to the agent key.

```bash
# Fetch live markets including all 7 curated TradFi HIP-3 assets
curl -s "https://perps.spidervault.app/api/hyperliquid?type=markets"

# Fetch live S&P 500 (^GSPC) Macro Pulse index quote
curl -s "https://hub.spidervault.app/api/market-index"
```
