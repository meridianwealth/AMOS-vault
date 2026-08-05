# Adaptive Apex vs ARCH-06 — what exists, what is missing, what is wrong

Read alongside the master prompt. This is the evidence behind it.

---

## What Apex is

A working, tested, Sharia-constrained crypto trading system. **82 tests pass.**
BTC-USD on Kraken is the only validated venue. Three strategies tested, all
killed. Validated edges: zero.

The live chain:

```
run_paper_bot → paper_bot → pipeline
  → compliance/sharia.py     instrument-level gate
  → features/engine.py       enrichment
  → alpha/registry.py        strategy selection
  → execution/cost_model.py  cost estimate
  → runtime/economics.py     edge-vs-cost gate, 3.5x after 0.25 haircut
  → runtime/kernel.py        frozen decision
```

This is more than a skeleton. The walking skeleton in the ARCH-06 pack is
**superseded and should be ignored.**

---

## The one live defect

`execution/cost_model.py` defaults `liquidity_role="maker_like"`.

For Kraken that resolves to **25bps a side — 50bps round trip against a measured
80bps taker.**

The repository README flags a stale venue row. The actual defect is the default
role: the fee table is correct, and the path through it is not. Every runtime
cost estimate understates cost by roughly a third, and the economics gate's 3.5×
threshold has been masking it.

**This is R-002 alive in code.** Under §29 it is a single-cost-source violation,
and under the repository's own rule any decision produced while it is active is
plumbing proof rather than edge evidence.

**Fix it first.** It is small, and everything downstream is contaminated until
it is done.

---

## The gap, by architecture section

### Absent entirely

| Requirement | §  | Consequence |
|---|---|---|
| Authority classes A0–A5 | 12 | Domain F (28 scenarios) has nothing to test |
| Governance gates G0–G8 | 43 | No gate model at all |
| Stage model 0–4 | 40 | The `stage` field is a pipeline step name, not a programme stage |
| Environment ceilings | 28 | Paper/live split exists; no ceiling model |
| Effective sample, detection power | 18 | No pre-registration fields |
| Universe funnel | 15 | Single instrument |
| Prediction scoring on test runs | 25 | PRL applies to trading, not to testing |
| Impact assessment | 39 | No blast-radius model |

### Present but thinner than required

| Requirement | § | Apex has | ARCH-06 needs |
|---|---|---|---|
| Run record | 35 | `PipelineResult`, `EvidenceRow` | 95 fields, tri-state eligibility, refusal reasons enforced |
| Eligibility | 31 | Boolean approved flag | 8 states, expiry, ruling authority, five-level tradability test |
| Cost resolution | 29 | Point lookup | Bitemporal as-of, raises on miss, no default |
| Kill switch | 32 | Fail-closed, single scope | Four scopes, false-fire and partial-fire detection |
| Replay | 41 | CSV replay runner | Record / replay / compare on decisions, seeded, network-isolated |

### Already satisfied

Sharia hard-block on instrument type and leverage. Fail-closed defaults.
Append-only evidence. Frozen decision objects. Pre-registration discipline in
`STRATEGY_HISTORY.md`. Measured rather than assumed costs. Multiple-comparisons
ledger that never resets.

**Several of these are stronger in Apex than in ARCH-06**, and the architecture
should adopt them rather than the reverse — particularly the multiple-comparisons
ledger and the contaminated-data protocol.

---

## The scope difference, unresolved

AMOS's Sharia framework describes roughly 100 prequalified assets across US and
Gulf equities plus crypto, on IBKR and Kraken, through a five-layer universe
funnel.

Apex is **BTC-USD on Kraken.** IBKR and Binance adapters exist and are not on the
live path.

Under architecture-first this resolves by ARCH-06 governing, but it means the
universe funnel (§15) and much of domain B's universe scenarios describe a system
considerably larger than the one being built. **The plan should say which
scenarios are not applicable at single-instrument scope and why** — and a
not-applicable scenario is recorded as such, never as a pass.

---

## The cost figure

| Source | Figure |
|---|---|
| Measured Kraken taker, real fills 2026-05-31 | **40bps/side, 80bps round trip** |
| All-in estimate including spread | 85–95bps |
| Viable-strategy gross bar | 130–160bps |
| Maker path | **Unvalidated.** Never measured with a real limit fill |
| The old assumption | 20–32bps — **killed, must never re-enter anything** |

Earlier analysis in the ARCH-06 pack treated 160bps as the round-trip cost. It is
the **gross edge bar.** Anything in that pack computed from a 160bps cost —
affordable turnover, amplification factors, position-size curves — is wrong by
roughly a factor of two and needs recomputing against 80.
