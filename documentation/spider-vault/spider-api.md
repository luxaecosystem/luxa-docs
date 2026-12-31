# Spider API (`v1.2.0` — OpenAPI 3.1.0)

**Spider API** ([api.spidervault.app](https://api.spidervault.app)) provides a unified, interactive **Scalar API Reference** powered directly by our production OpenAPI 3.1.0 specification — covering both **Spider Vault API Worker** (`/v1/*`) and **Spider Hub Edge Proxies** (`/api/pi/*`, `/api/market-oi`, `/api/market-cg/*`).

- **Interactive Reference:** [https://api.spidervault.app](https://api.spidervault.app)
- **OpenAPI 3.1.0 Schema:** [https://api.spidervault.app/openapi.json](https://api.spidervault.app/openapi.json)

## Features

- **3-Column Scalar Layout:** Clean dark-theme API browser with `⌘K` instant search.
- **Live Test Requests:** Execute endpoints directly in the browser without external tools.
- **Code Snippets:** Auto-generated request examples in `cURL`, JavaScript, Python, Go, Rust, PHP, and more.
- **Machine-Readable Spec:** Download or import `/openapi.json` into Postman, Insomnia, or SDK generators.

## Highlighted Endpoints

| Host | Endpoint | Purpose |
| :--- | :--- | :--- |
| `api.spidervault.app` | `GET /v1/networks?ecosystem=` | Filter `all`, `cosmos`, `evm`, `bitcoin`, or `pi` |
| `api.spidervault.app` | `GET /v1/info` | Wallet metadata (`v2.0.9`), Pi specs, links (`perps.spidervault.app`) |
| `api.spidervault.app` | `GET /v1/releases` | Chrome, Edge, Firefox & Android APK download metadata |
| `hub.spidervault.app` | `GET /api/pi/{path}` | Strict CORS-enabled allowlist proxy to Pi Horizon `28.0.1` |
| `hub.spidervault.app` | `POST /api/pi/transactions` | Broadcast client-signed Pi Network XDR envelope |
| `hub.spidervault.app` | `GET /api/market-oi?symbol=` | Real aggregated Perps Open Interest (**Hyperliquid + OKX**) |
| `hub.spidervault.app` | `GET /api/market-cg/{id}` | Edge-cached CoinGecko proxy (`mode=detail\|price\|chart`) |

## Quick Example

Fetch the live OpenAPI schema:

```bash
curl -s https://api.spidervault.app/openapi.json | head -n 40
```

Query Pi Network metadata, real Perps OI, and Edge-cached CoinGecko data:

```bash
curl -s "https://api.spidervault.app/v1/networks?ecosystem=pi"
curl -s "https://hub.spidervault.app/api/market-oi?symbol=PI"
curl -s "https://hub.spidervault.app/api/market-cg/pi-network?mode=price"
```

Query multichain balances from Spider Hub's Edge API:

```bash
curl -s -X POST "https://hub.spidervault.app/api/multichain" \
  -H "Content-Type: application/json" \
  -d '{
    "addresses": {
      "cosmoshub-4": "cosmos1...",
      "osmosis-1": "osmo1..."
    },
    "evmAddress": "0x...",
    "piAddress": "G..."
  }'
```
