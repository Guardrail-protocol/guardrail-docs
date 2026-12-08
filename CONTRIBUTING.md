# Contributing to Guardrail

Thanks for wanting to improve Guardrail. This repo is designed to be friendly for first-time and experienced contributors, especially through the Stellar Wave / Drips program.

## Prerequisites

- Rust (stable)
- `stellar-cli` (recent version)
- Basic familiarity with Soroban (the official examples are enough to start)

## Getting the code running

```bash
git clone <this-repo>
cd guardrail-contracts
cargo test -p guardrail
```

## How we structure issues

Issues are labeled by complexity for Wave:

- **Trivial** – docs, small fixes, clarifying comments, test helpers
- **Medium** – new view methods, additional allowlist helpers, better events, test coverage
- **High** – new features (selector allowlist enforcement, multi-token support, upgrade path, formal verification helpers)

Every issue should have:

1. Clear context
2. Exact scope
3. Acceptance criteria

If an issue is missing any of those, open a comment or a small PR to improve the issue itself (that is also valuable work).

## Pull Request expectations

- Link the issue
- Keep the PR focused
- Prefer small, reviewable changes
- Add or update tests when behavior changes
- No secrets or private keys in the repo
- English for code comments and PR descriptions

## Asking questions

Open a GitHub Discussion or comment on the relevant issue. For security-sensitive findings, please follow responsible disclosure (open a private advisory if the repo supports it, otherwise email the maintainers).

## Code of Conduct

Be respectful. We assume good intent and we review for clarity and correctness, not for prestige.
