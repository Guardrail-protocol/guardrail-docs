# Suggested GitHub Issues for Guardrail (copy into the repo)

Create these as real GitHub issues after the repo is pushed. Label them with complexity for Wave (Trivial / Medium / High).

---

### [Trivial] Add CONTRIBUTING badge and license badge to README
**Acceptance**
- Shields.io badges for MIT license and a simple "PRs welcome" or stars badge appear at the top of README.

---

### [Trivial] Document the public interface in README
**Acceptance**
- README has a short table of the main functions: `initialize`, `deposit`, `spend`, `set_paused`, `propose_policy`, `apply_policy`, and the view helpers.

---

### [Medium] Add unit tests for spend path (happy path + exceed per-tx cap)
**Acceptance**
- `cargo test` covers: successful spend under cap, revert on amount > per_tx_cap, revert when paused.

---

### [Medium] Add unit tests for daily cap reset
**Acceptance**
- Test that after 24h (ledger timestamp advanced) the daily spent counter resets and a new spend is allowed.

---

### [Medium] Emit richer events on policy propose / apply
**Acceptance**
- Events include the new cap values (or a summary) so indexers can track policy changes.

---

### [High] Enforce selector allowlist when non-empty
**Acceptance**
- When `AllowedSelectors` map is non-empty, `spend` (or a future `invoke`) checks the selector and reverts with `SelectorNotAllowed` if missing.
- Tests cover empty (allow all) and non-empty cases.

---

### [High] Multi-token support (or explicit single-token invariant docs)
**Acceptance**
- Either document clearly that the vault is single-token by design, or extend storage to support a small set of tokens with per-token caps.

---

### [Medium] Add a simple `get_policy` view that returns current caps + pause state
**Acceptance**
- Single view method returns a struct with per_tx_cap, daily_cap, daily_spent, paused, timelock_seconds.

---

### [Trivial] Add example initialize values in README (testnet USDC, sample caps)
**Acceptance**
- README shows a concrete example call with realistic numbers (e.g. 100 USDC per tx, 1000 USDC daily).
