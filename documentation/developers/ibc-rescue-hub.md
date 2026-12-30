# IBC Rescue Hub

**IBC Rescue Hub** is an open-source, 100% client-side web utility built by LUXA Ecosystem to trace, diagnose, and unwind **stuck multi-hop IBC tokens** across Cosmos networks — including `luxa-1`, Cosmos Hub, Osmosis, Celestia, and Noble.

- **Repository:** [github.com/luxaecosystem/ibc-rescue-hub](https://github.com/luxaecosystem/ibc-rescue-hub)

## Why Multi-Hop IBC Gets Stuck

When an IBC token passes through two or more chains (for example `Chain A → Chain B → Chain C`), its denomination becomes a hashed path (`ibc/...`) tied to that exact sequence of channels. Sending it back via a different channel produces an unrecognized voucher on the destination chain.

## How IBC Rescue Hub Helps

1. **Trace Denom Path:** Reads the exact `transfer/channel-X/...` hops from the chain's IBC transfer module (supporting both IBC v10 `/v1/denoms/` and legacy `/denom_traces/`).
2. **Build Unwind Route:** Calculates the reverse channel path step-by-step back to the origin chain.
3. **100% Client-Side:** Private keys never touch a backend server; transactions are signed directly in your browser wallet (Spider Vault / Keplr).

{% hint style="warning" %}
Always test with a tiny amount first when unwinding multi-hop IBC transfers, and verify destination channel IDs match the canonical IBC registry.
{% endhint %}
