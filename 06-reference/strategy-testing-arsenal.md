---
title: "Strategy testing arsenal — what we can measure, and what we cannot"
tags: [reference, testing, arch-06]
created: 2026-08-26
---

# Strategy testing arsenal

**A REFERENCE NOTE, NOT AN ARCH-06 SECTION.** §18 governs and states what
validation *requires*. This states which of those requirements the estate can
**currently meet**, and — more usefully — which it cannot. Nothing here
governs; where this and §18 disagree, §18 is right and this note is stale.

**IT NAMES METHODS AND THE QUESTIONS THEY ANSWER, NEVER FILE PATHS OR
PARAMETERS.** Those live in the repo and change with it; copying them here
would create a second source of truth that drifts, which is R-002 — the defect
this programme exists to remove. To find the code, run:

```
python tools/capability_inventory.py --check <term>
```

That is generated from the tree on every invocation, so unlike this note it
cannot go stale and tell you the opposite.

---

## What each method asks

**The methods answer different questions and none substitutes for another.**
That is the single most useful thing on this page: a strategy can pass one and
fail another, and reading them as interchangeable is how a partial answer
comes to read as a complete one.

| Method | The question it answers | The question it does NOT |
|---|---|---|
| **KC1** return-per-drawdown | Did it beat holding, per unit of pain? | Whether the edge is real |
| **KC2** return floor | Did it clear an absolute return bar? | — |
| **KC3** episode robustness | Does the result rest on ONE well-timed absence from the market? | Undefined for an always-invested rule |
| **KC4** Hansen SPA | Did it beat the best of everything tried, or get luckiest? | Whether the CANDIDATE is good — see below |
| **KC5** cross-asset majority | Does it work across a universe, weighted so correlated assets do not each vote? | — |
| **PBO** (CSCV) | Would the in-sample winner rank below median out-of-sample? | Whether the winner has an edge |
| **Deflated Sharpe** | Does the Sharpe survive correcting for how many configurations were tried? | The KC4 pass threshold, which is unruled |
| **Walk-forward** | Is it positive across sub-periods, or once? | Anything, if parameters are pre-registered and nothing is refit |
| **Return shape** | Skew, kurtosis, worst day | — |
| **Edge decay** | Is the edge fading across sub-periods? | Why |
| **Regime-conditional** | Does it work in some regimes only? | Anything, unless the labels were declared IN REAL TIME |
| **Monte Carlo path risk** | What is the DISTRIBUTION of drawdown, not the one that happened? | Whether the edge is real — it resamples the edge |
| **Signal permutation** | Does the TIMING carry information, or only the market's drift? | Whether it beat the alternatives |
| **Implementation shortfall** | What did the decision earn versus what reached the account? | Nothing today — Apex places no orders |

---

## What KC4 actually tests, and why it is not a validation

**Hansen's statistic is a maximum over the WHOLE model set** — the candidate
and every swept configuration together. So the null is *"no model in this
sweep beats the benchmark"*, **not** *"the candidate beats the benchmark"*.

That is sound as a **kill** gate: if nothing in the sweep beats the benchmark,
the candidate certainly does not. It is **not** a validation of the
configuration you would trade — where the maximum is achieved by a pool
member, rejecting the null would have said something about the sweep and
nothing about the candidate.

**Measured across the library on 2026-08-26**: the candidate was not the best
model in its own sweep in **83 of 108** cases, and the statistic sat at its
floor of exactly zero in **77 of 108** — meaning no configuration in those
sweeps beat buy-and-hold on mean excess return at all. Those figures are
recorded per strategy; the decomposition that produces them is a repo
capability.

---

## What the estate CANNOT measure

Stated because §18 requires these and a silent absence reads as a pass.

- **Implementation shortfall, counterparty, correlation to book** — Apex
  places no orders and holds no position. Structural, not an oversight.
- **Factor-residual alpha** — needs factor return series the estate does not
  hold. A residual against invented factors is a number with no referent.
- **Intraday anything** — the data plan serves end-of-day only.
- **AAOIFI financial-ratio screening** — needs fund holdings; the vendor
  endpoint is not on the current plan. Industry exclusion CAN be applied from
  a fund's stated mandate, and has been.
- **Backtest/runtime conformance** — paper and live share a pipeline;
  **backtest does not**. A strategy validated in backtest runs different code
  in paper, and nothing measures the divergence. Open gap, named in
  `strategy-run-order.md`.

---

## Two limitations that bind every result

**COST COVERAGE.** Costs resolve through the registry and every run states its
coverage. As of 2026-08-26 that coverage is **zero** for the library backtests
— every result rests on a declared interim rate, not a measured schedule. The
figure is stated on each run rather than assumed; it is not a measured cost.

**BREADTH IS THE ONLY LEVER THAT SHORTENS THE EVIDENCE WINDOW, AND IT IS
CAPPED** (§43 G6-2). Portfolio Sharpe scales as the square root of
**effective** streams and converges to 1/rho-bar. A hundred correlated
variations of one idea are **one stream**. The library has already
demonstrated this concretely: six crypto specifications collapsed onto a
single test, and gold, silver and copper correlate 0.61–0.83 over six months.
Counting nominal strategies as independent evidence is the error §43
forecloses.

---

## Where to go next

| Question | Where |
|---|---|
| What must be true before backtest, paper or live | `strategy-run-order.md` |
| What IS a strategy's rule, and what fills the gaps | repo `Strategy-Intake-Feasibility-Checklist.md` §E, §E15a |
| What edge formally means | ARCH-06 §43 **G6-2** |
| What validation requires | ARCH-06 **§18** |
| Which code implements any of this | `capability_inventory.py --check <term>` |
| What a given strategy measured | repo `data/backtests/<id>/post_test.jsonl`, last row |
