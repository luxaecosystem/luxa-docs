# LX Language (`luxa-lang`)

**LX** is the strongly typed, dual-target smart contract language built for **LUXA Layer-1 (`luxa-1`)**. Write a single `.lx` file and compile it to **both**:

- **CosmWasm (Rust)** (`cw-storage-plus`, `cosmwasm-std`) — native to `luxa-1`
- **EVM (Solidity `^0.8.20`)** — for EVM-compatible networks

Both targets are emitted from the same checked AST, with **`fixed` / `confidence`** implemented as **18-decimal fixed-point integers** on both platforms so outputs match deterministically.

- **Repositories:** [`luxaecosystem/luxa-lang`](https://github.com/luxaecosystem/luxa-lang) · [`luxa-network/luxa-lang`](https://github.com/luxa-network/luxa-lang)
- **Cloud Compiler:** `https://compiler.luxaecosystem.xyz/api/compile`
- **License:** MIT

## Example LX Contract

```rust
version = 1.0;
use luxa::math;

contract Staking {
    state {
        stake: map[address]u256;
        last:  map[address]u64;
    }

    constant COOLDOWN: u64 = 60;

    error InsufficientStake(have: u256, need: u256);
    error Cooldown(remaining: u64);

    event Unstaked(who: address, amount: u256, at: u64);

    action unstake(amount: u256) {
        verify stake[caller] >= amount, InsufficientStake(stake[caller], amount);
        verify time >= last[caller] + COOLDOWN, Cooldown(last[caller] + COOLDOWN - time);

        stake[caller] -= amount;
        last[caller] = time;

        emit Unstaked(caller, amount, time);
    }

    query stake_of(who: address) -> u256 {
        return stake[who];
    }
}
```

## Key Features

- **VS Code Extension (`v0.2.11`):** Syntax highlighting, snippets, one-click CosmWasm / EVM / Dual View compilation, and live in-editor diagnostics via `luxac --diagnostics`.
- **Self-Hosted / Local Compilation:** Point `"lx.compilerEndpoint"` in VS Code `settings.json` to a local compiler (`http://localhost:8080/api/compile`) for private or air-gapped workflows.
- **Rust Compiler Verification:** All library unit tests pass (**23 passed, 0 failed** via `cargo test --lib`).
- **Standard Library:** `luxa::math` (`sqrt`, `pow`, `min`, `max`, `abs`) and `luxa::string` (`concat`, `len`).
- **CosmWasm Native Funds:** `funds(denom)`, `funds_count()`, `send(to, denom, amount)`, and `transfer(to, amount)` (intentionally errors clearly on Solidity targets where ERC-20 must be used instead).

## Build `luxac` from Source

```bash
git clone https://github.com/luxaecosystem/luxa-lang.git
cd luxa-lang
cargo build --release
cargo test --lib
```
