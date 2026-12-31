# Pi Network Integration

**Pi Network (`pi-mainnet`)** is natively integrated across the **Spider Vault** suite — **Wallet (`v2.0.9`)**, **Spider Scan (41st mainnet)**, **Spider Hub**, and **Spider API (`v1.2.0`)**.

- **Explorer Overview:** [scan.spidervault.app/pi](https://scan.spidervault.app/pi)
- **Scalar Chain Info & REST Tester:** [scan.spidervault.app/pi/info](https://scan.spidervault.app/pi/info)
- **CORS-Enabled Horizon Proxy:** [hub.spidervault.app/api/pi/root](https://hub.spidervault.app/api/pi/root)
- **API Metadata:** [api.spidervault.app/v1/networks?ecosystem=pi](https://api.spidervault.app/v1/networks?ecosystem=pi)

---

## Network Specifications

| Parameter | Value |
| :--- | :--- |
| **Network Name** | Pi Network (Mainnet) |
| **Chain ID / Passphrase** | `pi-mainnet` / `"Pi Network"` |
| **Consensus / Node** | SCP (`stellar-core 28.0.1` / `Horizon 28.0.1`, Protocol `28`) |
| **Native Asset** | `PI` (`7` decimals, `1 PI = 10,000,000 stroops`) |
| **SLIP-0044 Coin Type** | `314159` |
| **Derivation Path** | `m/44'/314159'/0'` (`SLIP-0010` / `Ed25519`) |
| **Address Format** | Stellar StrKey Base32 + CRC16-XMODEM (`G...` public, `S...` secret) |
| **Base Fee** | `100,000 stroops` (`0.01 PI`) |
| **Base Reserve** | `4,900,000 stroops` (`0.49 PI`) |
| **Minimum New Account** | `0.98 PI` (`2 × base_reserve`) |
| **Upstream Horizon** | `https://api.mainnet.minepi.com` |
| **Edge CORS Proxy** | `https://hub.spidervault.app/api/pi` |
| **Market Data** | CoinGecko `pi-network` (via `/api/market-cg/pi-network`) + real OKX Perps OI (via `/api/market-oi?symbol=PI`) |

---

## Spider Vault Wallet (`v2.1.6`)

![PI on Pi Network inside Spider Vault Wallet](../.gitbook/assets/pi-network-wallet.png)

Pi Network support is implemented in pure JavaScript (`libs/pi-core.js`) with zero external runtime dependencies and without modifying the existing CosmJS bundle:

- **Ed25519 (RFC 8032):** Pure `BigInt` + WebCrypto `SHA-512` key generation, signing, and verification (validated against RFC 8032 & SEP-0005 test vectors).
- **SLIP-0010 Derivation:** Derives `m/44'/314159'/0'` directly from the user's BIP-39 or Electrum seed locally inside the extension.
- **Overview & Receive:** Live `PI` balance, reserve breakdown, and `G...` Receive QR code.
- **Send PI:** Client-side Stellar V1 XDR transaction builder supporting **`Payment`**, automatic **`CreateAccount`** detection when funding a new address (`≥ 0.98 PI`), **`MemoText`**, and dynamic fee stats from Horizon.
- **Activity & Explorer Links:** Reads recent payments/transactions and links directly to `scan.spidervault.app/pi/tx/{hash}`.
- **Provider Exposure & Spider Hub Overview:** `getKey` exposes `piAddress` so **Spider Hub** automatically renders a dedicated **`Pi Network`** card with live `PI` balance, USD/EUR value (via `/api/oracle`), reserve status, and **Receive PI / Send PI** modals.

### Honest Swap & Liquidity Posture

In **Spider Vault** and **Spider Hub**, Pi Network currently supports **Send, Receive, Account Activation (`CreateAccount ≥ 0.98 PI`), and On-Chain Exploration** — **direct instant swaps are not yet enabled**.

We verified across instant-swap aggregators (`Skip Go`, `LI.FI`, `THORChain`, `Maya`, `SideShift`, `ChangeNOW`, `SimpleSwap`, and `StealthEX`) that none currently offer live crypto-to-crypto `pi-mainnet` swap liquidity. To convert `PI` to or from assets like `USDT`/`ETH`/`USDC`, users can send `PI` to a KYB-verified exchange such as **Gate.io**, **OKX**, **Bitget**, or **MEXC** — and Spider Vault clearly communicates this inside the app rather than advertising unavailable swap routes.

Available for **Chrome**, **Edge**, and **Firefox**.

---

## Spider Scan Explorer (`/pi`)

Pi Network is indexed as the **41st mainnet** on [scan.spidervault.app](https://scan.spidervault.app):

- **Overview (`/pi`):** Live KPIs (latest ledger, protocol version, base fee, reserve), **CoinGecko-style Market Card** (price, 24h range, MCap, FDV, 24h volume, real **OKX Perps Open Interest**, supply metrics, and live **Watchlist** backed by Supabase), plus recent ledgers and transactions.
- **Ledgers (`/pi/ledgers`, `/pi/ledger/:seq`):** Full ledger browsing and detail view.
- **Transactions (`/pi/txs`, `/pi/tx/:hash`):** Operation decoding (`payment`, `create_account`, memos, fees, envelopes).
- **Accounts (`/pi/account/:addr`):** Instant `G...` search from the global header, live balance, reserve, and history.
- **Chain Info (`/pi/info`):** Interactive Scalar-style REST tester backed by the live Horizon Edge proxy.

---

## Spider Hub Horizon Edge Proxy (`/api/pi/*`)

Because `api.mainnet.minepi.com` does not return `Access-Control-Allow-Origin` headers for browser clients, Spider Hub exposes a strict Edge proxy at `https://hub.spidervault.app/api/pi`:

- **Allowlisted `GET` paths:** `root`, `ledgers`, `ledgers/{seq}`, `transactions`, `transactions/{hash}`, `operations`, `fee_stats`, `claimable_balances`, and `accounts/G...`.
- **Signed Broadcast (`POST`):** `/api/pi/transactions` accepts locally signed XDR envelopes only. Private keys and mnemonics never leave the user's device.

```bash
# Fetch live Pi Network Horizon root metadata
curl -s https://hub.spidervault.app/api/pi/root

# Fetch live real OKX Open Interest for PI perpetuals
curl -s "https://hub.spidervault.app/api/market-oi?symbol=PI"

# Fetch Edge-cached CoinGecko market details for Pi Network
curl -s "https://hub.spidervault.app/api/market-cg/pi-network?mode=detail"
```
