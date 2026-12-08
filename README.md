<div align="center">

# Guardrail Docs

### Why AI agents need on-chain limits, and how Guardrail enforces them on Stellar

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Docs](https://img.shields.io/badge/docs-contributions%20welcome-brightgreen)

</div>

---

Autonomous agents are starting to move real money, and the only thing between them and an empty wallet is usually a prompt. Guardrail moves those safety boundaries into a Soroban contract: a registered agent, per-transaction caps, daily caps, recipient allowlists, a guardian kill switch and timelocked policy changes.

This repository is the home for Guardrail's design, guides and contributor resources.

## Start here

| If you want to... | Read |
|-------------------|------|
| Understand Guardrail, its controls and invariants | [Overview](./OVERVIEW.md) |
| See the contract interface, errors and deploy steps | [Contract README](https://github.com/Guardrail-protocol/guardrail-contract#readme) |
| Run the dashboard | [Frontend README](https://github.com/Guardrail-protocol/guardrail-frontend#readme) |
| Contribute code or docs | [Contributing](./CONTRIBUTING.md) |
| Pick something to work on | [Suggested issues](./ISSUES.md) and [open issues](https://github.com/Guardrail-protocol/guardrail-docs/issues) |

## The model in one picture

```mermaid
flowchart TB
    subgraph Roles
      O[Owner: sets policy]
      G[Guardian: can pause]
      A[Agent: can spend]
    end
    O -- "propose_policy, then timelock" --> V[(Guardrail vault)]
    G -- "set_paused" --> V
    A -- "spend within caps" --> V
    V --> R[Recipient]
```

Three roles, three keys, no single point of failure: a stolen agent key is bounded by the caps, a stolen owner key is slowed by the timelock, and the guardian can stop everything.

## Planned guides

- Getting started: protect an agent in 10 minutes
- Threat model
- Integrating with agent frameworks
- Choosing caps, allowlists and timelocks
- Error code reference
- FAQ

Each one is an open issue. Docs PRs are a great first contribution.

## Ecosystem

| Repo | What |
|------|------|
| [guardrail-contract](https://github.com/Guardrail-protocol/guardrail-contract) | Soroban vault |
| [guardrail-frontend](https://github.com/Guardrail-protocol/guardrail-frontend) | Next.js dashboard |
| [guardrail-docs](https://github.com/Guardrail-protocol/guardrail-docs) | Docs (you are here) |
| [bitscan](https://github.com/Bitscan-dev/bitscan) | Soroban security linter |

## License

MIT. See [LICENSE](./LICENSE).
