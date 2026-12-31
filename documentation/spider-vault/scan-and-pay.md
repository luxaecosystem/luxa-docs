# Scan & Pay (QR & WalletConnect v2)

**Scan & Pay** in **Spider Vault (`v2.1.6`)** brings desktop-first multichain QR scanning and **WalletConnect v2** payments directly into your browser extension (**Chrome, Edge, and Firefox**) — **no smartphone and no webcam required**.

![Spider Vault Scan To Pay modal (v2.1.6)](../.gitbook/assets/scan-to-pay-modal.png)

Instead of picking up your phone every time a checkout page shows a QR code (such as **Coinbase Commerce**, **Porkbun**, or DeFi dApps), open Spider Vault on the same tab (or **Side Panel**) and click **`Scan Current Tab`** — or the quick **Scan QR icon** in the header — to read and pay in seconds.

> **Production tested:** Verified live against **Coinbase Commerce / Porkbun** WalletConnect v2 checkout sessions directly from the Chrome Side Panel — reading the real `0x...` address and on-chain `USDC` balance automatically.

---

## How It Works (4 Ways to Scan)

1. **`Scan Current Tab` (1 Click — Recommended on PC):**
   Uses Chrome/Edge/Firefox's minimal **`activeTab`** permission (`chrome.tabs.captureVisibleTab`) to read the QR code right off your visible screen with multi-pass decoding — even on full-HD (`1920×1080`) split-pane checkout screens.
2. **Paste Screenshot or Text (`Ctrl + V`):**
   Take a quick screen snip (`Win + Shift + S` / macOS screenshot) or copy an address/`wc:` URI, press **`Ctrl + V`** inside the scanner modal, and Spider Vault decodes it immediately.
3. **Drag & Drop / `Upload Image`:**
   Drop or pick any saved QR image directly inside the modal.
4. **Optional `Camera` Mode:**
   Available on laptops or devices with a webcam — never auto-starts on desktop, eliminating ugly *"Camera unavailable"* errors.

---

## Supported QR Formats & Networks

| Format / Network | Example | Action in Spider Vault |
| :--- | :--- | :--- |
| **Cosmos IBC** | `luxa1...`, `cosmos1...`, `osmo1...`, `noble1...`, `dydx1...` | Auto-fills recipient address |
| **EVM (`0x`)** | `0x4770...80a7` | Auto-fills recipient address |
| **Bitcoin (SegWit)** | `bc1q...` | Auto-fills recipient address |
| **THORChain** | `thor1...` | Auto-fills recipient address |
| **Pi Network** | `G...` (56-char StrKey) | Auto-fills recipient address |
| **Payment URIs** | `ethereum:0x...?value=...`, `bitcoin:bc1...?amount=...`, `cosmos:...`, `pi:...` | Auto-fills **recipient + amount + memo** |
| **WalletConnect v2** | `wc:...@2?...` | Connects directly via **Reown WalletKit** to approve sessions & sign payments |

---

## WalletConnect v2 Checkout Flow

When a merchant or dApp displays a **WalletConnect (`wc:`)** QR code (*e.g., "Other wallets — 480+ wallets via WalletConnect"*):

1. Open **Spider Vault** → Send → QR icon → click **`Scan Current Tab`**.
2. Spider Vault detects the `wc:` session URI and opens the pairing request via **`@reown/walletkit`**.
3. Review the **dApp name, URL, requested EVM networks, and your `0x` account**, then click **Approve**.
4. When the payment/signature prompt arrives (`eth_sendTransaction`, `personal_sign`, `eth_signTypedData_v4`), Spider Vault displays the **network, recipient (`To`), value, and method**.
5. Enter your **PIN** to sign locally — your signature or transaction hash is sent straight back to the checkout page over WalletConnect.

{% hint style="success" %}
**Zero configuration required:** **Spider Vault `v2.1.0`** ships with the official **LUXA / Spider Vault WalletConnect v2 Project ID** pre-configured out of the box — direct address scanning, payment URIs, and **`wc:` checkout sessions** work immediately. Power users can optionally override the Project ID inside **`WalletConnect v2 · Manage / Project ID`**.
{% endhint %}

---

## Why It's Faster & Better (Advantages)

- **Speed on Desktop (Seconds, Not Minutes):** No need to unlock your phone, switch apps, aim a camera at your monitor, wait for mobile sync, and confirm twice. Capture, verify, sign with PIN, and finish inside one browser window.
- **No Webcam Needed:** Purpose-built for PC and laptop users who routinely hit mobile-only QR screens on crypto checkouts and exchanges.
- **Zero Copy-Paste Mistakes:** Automatically extracts addresses, amounts, and memos accurately — and keeps non-Cosmos prefixes (`0x`, `G`, `bc1`) strictly isolated from Cosmos Bech32 conversion.
- **7 EVM Chains Out of the Box:** Supports **Ethereum (`1`)**, **Base (`8453`)**, **Arbitrum One (`42161`)**, **Optimism (`10`)**, **Polygon (`137`)**, **BNB Smart Chain (`56`)**, and **Avalanche (`43114`)** via WalletConnect v2.
- **100% Local & Private:**
  - All QR decoding runs **locally inside your browser** (`jsQR`) — screenshots are **never** uploaded to any external server.
  - Uses minimal **`activeTab`** permission (no broad `<all_urls>` screen access).
  - WalletConnect signing runs through a strict internal-only extension handler (`WC_SIGN_EVM`) that rejects any external web caller, with zero `eval()` / full Manifest V3 CSP compliance.
