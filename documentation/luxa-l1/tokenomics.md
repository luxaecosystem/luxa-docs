# Assets & Supply

`luxa-1` carries two native on-chain bank denominations: **`LUXA` (`uluxa`)** and **`SHARD` (`ushard`)**.

## Live On-Chain Supply

Observed directly via `/cosmos/bank/v1beta1/supply` and `/cosmos/staking/v1beta1/pool` on **December 30, 2026**:

| Asset | Base Denom | Decimals | Observed On-Chain Supply | Display Supply |
| :--- | :--- | :---: | ---: | ---: |
| **LUXA** | `uluxa` | `6` | `1,001,973,273,734,000 uluxa` | **1,001,973,273.734 LUXA** |
| **SHARD** | `ushard` | `6` | `10,006,000,000,000,000,000 ushard` | **10,006,000,000,000 SHARD** |

### Staking Pool Snapshot (Dec 30, 2026)

| Metric | Raw (`uluxa`) | Display (`LUXA`) |
| :--- | ---: | ---: |
| **Bonded Tokens** | `19,433,796,251,399` | `19,433,796.25 LUXA` |
| **Not-Bonded Tokens** | `1,399,766,289,700` | `1,399,766.29 LUXA` |

{% hint style="info" %}
Genesis supply for `uluxa` was recorded at `1,002,500,000 LUXA` (`1002500000000000 uluxa`), with project documentation targeting a **0% inflation** model. The figures above reflect the live bank module supply observed on-chain. For exact real-time numbers, query:
`https://api.luxaecosystem.xyz/cosmos/bank/v1beta1/supply/by_denom?denom=uluxa`
{% endhint %}

## SHARD ↔ LUXA Relationship

Ecosystem applications document an application-level conversion/forging ratio of **10,000 SHARD = 1 LUXA**. This is handled at the application layer and is not a native consensus-level mint/swap mechanism.
