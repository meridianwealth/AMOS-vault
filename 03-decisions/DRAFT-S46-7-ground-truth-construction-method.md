# ⚠ UNSIGNED DRAFT — §46.7 ground-truth construction method

> **THIS DOCUMENT IS NOT IN FORCE AND CONFERS NOTHING.**
>
> The ratification block at the end is **deliberately blank**. A blank ruling
> bracket means HALT. The ratifying record is a dated entry in
> `MILESTONE_LEDGER.md`, not this document and not any vault note.

**Drafted:** 2026-08-07
**Drafted by:** Engineering, at the architecture owner's request
**Concerns:** ARCH-06 §46.7 (precision and recall), Milestone 14 build step 2
**Related:** DR03 value function (ratified 2026-07-29) — **already satisfied**

---

## 1. What §46.7 requires, and what is already done

> *"Precision demonstrated as a 99% Wilson lower bound of at least 92%, and
> value-weighted recall as a 99% lower bound of at least 58% ... both over a
> minimum of **300 labelled positive predictions** against a ground-truth set
> **whose construction method is registered before any run is executed**. ...
> The operating point ... shall be registered before testing and shall not be
> selected after results are observed."*

**Done:** the value function. DR03 ratified 2026-07-29 —
`value(opportunity) = log(1 + magnitude) × capacity`, mandate-gated to
long-only, spot-only, no leverage, no shorting. §46.7 required it ratified
*before* the set was constructed, and the set was never constructed, so that
condition is satisfied in the strong direction.

**Outstanding:** the construction method itself, and the operating point.

## 2. Why this became urgent on 2026-08-07

§46.7 argued the sample was never the problem:

> *"Sample size is not the binding constraint: at 158.4 million evaluations even
> a 1e-5 flag rate yields approximately 1,584 positive predictions. The binding
> constraint is labels."*

That 158.4M is 88,000 runs × 1,800 evaluations, and **88,000 = 500 runs × 176
scenarios**. The §46 deterministic-oracles amendment ratified 2026-08-07 gives a
demonstrably deterministic scenario a base of **one** run: 176 × 1,800 =
**316,800 evaluations**, and the same 1e-5 rate yields **≈ 3 positive
predictions** against a floor of 300.

**Repeating runs does not help.** Under the same amendment the oracles are
deterministic — 500 runs return the identical 1,800 evaluations 500 times. More
*distinct* decision points would help, and that is the coverage programme of
open item #19, not a ground-truth method.

**§46.7's own reasoning is therefore void, while every threshold in it stands.**

## 3. What data exists

| Instrument | Source | Notes |
|---|---|---|
| ISUS | `data/backtests/s023/isus_daily.csv` | the validator; 2,859 bars, 2015–2026 |
| BTC-USD | `data/markets/real/`, `data/BTCUSDT_1d_full.csv` | ~3,180 daily bars |
| ETH-USD | `data/markets/regime/ETH_USD_BINANCE_1d.jsonl` | 1d |

**Three instrument histories, and only ISUS carries S023's signal** — the Zweig
Breadth Thrust is computed from S&P 500 advance/decline data and cannot be
computed on a coin.

S023 produced **16 trades in 2,859 bars**. At that rate, 300 positives needs
roughly **nineteen** instrument-histories of similar length. Apex has one that
the signal applies to.

## 4. The options

### Option A — Multi-asset historical labelling

Define an equity universe, run the detector across it over history, label each
flagged opportunity against its realised forward outcome, weight by DR03.

**This is what §46.7 envisages** and it does double duty: *"the labelled set is
the same asset R-001 edge validation requires."*

**It is not a ruling away.** It needs a **data acquisition programme** — Apex
holds one applicable instrument and needs on the order of twenty. That is
procurement, licensing and validation before any labelling starts.

### Option B — Register a lower operating point on existing data

§46.7 leaves the operating point free and requires only that it be **registered
before testing**. A detector threshold below the executed-trade level yields
more positives from the same history: S023 trades 16 times, but the underlying
signal condition occurs more often, and the economics gate refuses most
candidates against a 160 bps round trip.

**The distinction that makes this legitimate**, and it must be held to:
computing *how many positives a threshold yields* is **sizing**, which §46.7
does itself ("a 1e-5 flag rate yields approximately 1,584"). Choosing a
threshold *after observing precision and recall at it* is **selection**, which
§46.7 forbids. Sizing first, then registering, then testing — in that order and
recorded — is the permitted sequence.

**Unmeasured as yet.** Engineering has not computed the signal-firing rate at
any candidate operating point, deliberately: doing so before the method is
ruled would invite reading the numbers and picking to suit.

### Option C — Record the clauses as NOT SATISFIED and close M14 on the gate verdict

§46.7 is explicit that *"below 300 labelled positives the clauses are not
satisfied, and no point estimate may be cited as partial evidence toward them."*
That is the **current state**, honestly reported. M14's verification report
already says build step 2 is not done.

**This is not a workaround; it is the status quo written down.** It costs
nothing and concedes that M14 cannot claim precision or recall at all.

## 5. What the ruling must fix, whichever option is taken

§46.7 requires these registered **before any run**:

  1. **The source** — which of A, B or C.
  2. **The universe** — which instruments, over which window.
  3. **The operating point** — the threshold at which precision and recall are
     jointly measured.
  4. **The labelling rule** — what makes a flagged opportunity a true positive:
     the forward horizon, the outcome threshold, and how ties are handled.
  5. **The horizon** — over what period an opportunity is judged to have paid.

**Items 3, 4 and 5 are the ones most easily set after seeing results**, which is
why §46.7 names the operating point specifically. All five should be dated
together.

## 6. What Engineering recommends

**B for the method, sized before it is registered — with C as the honest
interim.**

B is the only option that reaches 300 from data Apex holds. A is right in
principle and is a procurement programme, not a decision. C should be recorded
regardless, because until B is ruled, sized and run, the clauses **are** unmet
and the M14 report should keep saying so.

**Engineering has deliberately not measured the firing rate.** If B is ruled,
the sizing measurement comes first, is recorded, and only then is the operating
point registered — so that the number is a study design and not a result.

---

## Ratification

    Ruled by:            ______________________________
    Date:                ______________________________
    Method:              ☐ A — multi-asset historical labelling
                         ☐ B — lower operating point on existing data
                         ☐ C — record clauses NOT SATISFIED
                         ☐ B with C as interim
                         ☐ Other: ______________________________
    Universe:            ______________________________
    Operating point:     ______________________________
    Labelling rule:      ______________________________
    Horizon:             ______________________________
    Ledger entry:        ______________________________

**☐ AWAITING RULING — nothing in this document is in force.**
