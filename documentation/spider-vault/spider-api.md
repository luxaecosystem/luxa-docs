# Spider API (OpenAPI 3.1.0)

**Spider API** ([api.spidervault.app](https://api.spidervault.app)) provides a unified, interactive **Scalar API Reference** powered directly by our production OpenAPI 3.1.0 specification.

- **Interactive Reference:** [https://api.spidervault.app](https://api.spidervault.app)
- **OpenAPI 3.1.0 Schema:** [https://api.spidervault.app/openapi.json](https://api.spidervault.app/openapi.json)

## Features

- **3-Column Scalar Layout:** Clean dark-theme API browser with `⌘K` instant search.
- **Live Test Requests:** Execute endpoints directly in the browser without external tools.
- **Code Snippets:** Auto-generated request examples in `cURL`, JavaScript, Python, Go, Rust, PHP, and more.
- **Machine-Readable Spec:** Download or import `/openapi.json` into Postman, Insomnia, or SDK generators.

## Quick Example

Fetch the live OpenAPI schema:

```bash
curl -s https://api.spidervault.app/openapi.json | head -n 40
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
    "evmAddress": "0x..."
  }'
```
