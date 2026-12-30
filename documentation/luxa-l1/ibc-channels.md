# IBC Channels

`luxa-1` maintains **10 active ICS-20 (`ics20-1`)** mainnet transfer channels connecting native LUXA liquidity across the Cosmos Interchain.

## Active Mainnet Channels

| Counterparty Chain | Chain ID | LUXA Channel | Counterparty Channel |
| :--- | :--- | :--- | :--- |
| **Osmosis** | `osmosis-1` | `channel-1` | `channel-111100` |
| **Cosmos Hub** | `cosmoshub-4` | `channel-2` | `channel-1941` |
| **Celestia** | `celestia` | `channel-3` | `channel-709` |
| **Noble** | `noble-1` | `channel-4` | `channel-640` |
| **Injective** | `injective-1` | `channel-5` | `channel-513` |
| **Akash** | `akashnet-2` | `channel-6` | `channel-145` |
| **Neutron** | `neutron-1` | `channel-7` | `channel-7526` |
| **Kava** | `kava_2222-10` | `channel-8` | `channel-164` |
| **GenesisL1** | `genesis_29-2` | `channel-9` | `channel-2` |
| **Secret Network** | `secret-4` | `channel-10` | `channel-256` |

## Known Canonical IBC Denoms for `uluxa`

| Destination Chain | IBC Denom |
| :--- | :--- |
| **Osmosis** (`osmosis-1`) | `ibc/8965A5F178427372659F3DD28D1F40770A905038A48DFB5D9C3800A5D81BE5DD` |
| **Cosmos Hub** (`cosmoshub-4`) | `ibc/36D60CB051F8068F30CB57A356C5FF15ABAF9A25DD2AD91BCD40A81056F05E8A` |
| **Neutron** (`neutron-1`) | `ibc/474F3ECB9D05D6FAC49BD40C788381226BB8D2B5E9999FBDDD94C3480F8C2376` |

{% hint style="warning" %}
**IBC v10 Note:** Chains upgraded to IBC v10 (such as **Cosmos Hub** and **Neutron**) return `HTTP 501` on legacy `/ibc/apps/transfer/v1/denom_traces/{hash}` endpoints. Use `/ibc/apps/transfer/v1/denoms/{hash}` instead (returning `{"denom":{"base":"..."}}`). **Spider Hub** handles both formats automatically.
{% endhint %}
