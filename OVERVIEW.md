# Guardrail

**On-chain policy engine for autonomous AI agents on Stellar (Soroban).**

The agent proposes. The contract enforces.

Guardrail holds funds and only allows spending under deterministic, on-chain rules:

| Control | Description |
|---------|-------------|
| Per-tx cap | Hard limit on a single spend |
| Daily volume cap | Rolling 24h window |
| Target allowlist | Optional; empty = allow all |
| Guardian pause | Instant kill switch |
| Timelock | Policy changes that raise limits cannot be applied instantly |

Safety boundaries move out of prompts and into code that cannot be jailbroken.

## Repository structure

```
guardrail/
├── contracts/guardrail/   # Soroban contract (Rust)
├── frontend/              # Next.js dashboard (Freighter)
├── scripts/               # Deploy helpers
├── CONTRIBUTING.md
├── ISSUES.md              # Ready-to-create Wave issues
└── README.md
```

## Why this exists

Autonomous agents that hold private keys are one signature away from draining a wallet. Prompt-level guardrails are not enough. Guardrail makes the limits enforceable by the Stellar network.

Built for the Stellar / Soroban ecosystem and designed from day one to be contribution-friendly for the Drips Stellar Wave program.

## Quick start — Contracts

```bash
# Prerequisites: Rust + stellar-cli
cd contracts/guardrail
cargo test
stellar contract build
```

## Quick start — Frontend

```bash
cd frontend
npm install
npm run dev
# open http://localhost:3000
```

Set `NEXT_PUBLIC_GUARDRAIL_CONTRACT_ID` after you deploy.

## Core interface

| Function | Who | What |
|----------|-----|------|
| `initialize` | Owner | Set owner, guardian, agent, token, caps, timelock |
| `deposit` | Anyone | Top up the vault |
| `spend` | Registered agent | Transfer under policy checks |
| `set_paused` | Guardian | Emergency pause / unpause |
| `propose_policy` | Owner | Stage a policy change |
| `apply_policy` | Anyone (after timelock) | Activate staged policy |
| `get_*` | Anyone | Read current state |

## Invariants

1. No spend can exceed the current per-tx cap.
2. No spend can push the 24h window over the daily cap.
3. When an allowlist is non-empty, only listed targets are valid.
4. Guardian can pause all spends instantly.
5. Raising risk (higher caps) is subject to the configured timelock.

## Deployment (testnet)

```bash
# Build
stellar contract build

# Deploy (example)
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/guardrail.wasm \
  --source <identity> \
  --network testnet
```

Then call `initialize` with your owner, guardian, agent, token address, caps, and timelock.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).  
Suggested Wave-ready issues live in [ISSUES.md](./ISSUES.md).

We keep a healthy backlog of Trivial / Medium / High issues so contributors can start immediately.

## License

MIT
