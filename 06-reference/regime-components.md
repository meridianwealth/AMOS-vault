# Regime components — where they live and what each answers

Created 2026-08-25.

**This note is a POINTER, not a record.** It carries no measurement, no
verdict and no count. Every figure about these components lives in the repo,
which is the source of truth for code and evidence; duplicating it here is
R-002's exact shape and the reason this note names questions instead of
answers.

> Vault convention, from the repo's own orientation file: *"Each row names the
> **question** it answers, not the answer. A pointer that survives any change
> to its target is a pointer that tells you nothing."*

## What SVC-024 became

[[S32-service-catalogue]] specifies **SVC-024 RegimeAssess** in prose, and
that prose is the output contract. The service was built to it on 2026-08-13.
What did not exist then was an ESTIMATOR — the service's own docstring called
its first one *"not fitted, not calibrated, not an HMM"*.

Between 2026-08-14 and 2026-08-25 the estimator seam was filled and then split
into **three separable components**. They compose, and each answers on its own.

| Question | Component | Repo |
|---|---|---|
| Which regime is this, from ONE instrument? | fitted quantile estimator | `adaptive_apex/runtime/regime_estimator.py` |
| Which regime is this, ACROSS markets? | cross-asset estimator | `adaptive_apex/runtime/cross_asset_regime.py` |
| Which regime is this, on BTC, from an HMM? | Markov-switching fit (2026-08-14) | `adaptive_apex/runtime/regime_parameters.py` |
| How fragile is the regime we are in? | decay monitor | `adaptive_apex/runtime/regime_exit.py` |
| Which regime at t+k, and does it beat persistence? | forecaster + baseline | `adaptive_apex/runtime/regime_forecast.py` |
| What may an estimator EMIT, and why is the set divided? | R-VOC-4's vocabulary | `adaptive_apex/contracts/regime.py` |
| Was a call FILTERED in fact, not merely in mark? | dated parameter resolution | `adaptive_apex/runtime/parameter_store.py` |
| How accurate is any of it? | run the suite; read the ledger | `MILESTONE_LEDGER.md`, addenda 86–88 |

## Three things a reader should not have to rediscover

**The components are deliberately separate.** Detection, decay and prediction
answer different questions and are constructed independently: a caller wanting
fragility does not build a forecaster, and a forecaster given no decay monitor
degrades to persistence and records that it did rather than assuming the
regime cannot end.

**The vocabulary is divided and the division binds.** R-VOC-4 (ratified
2026-08-14) splits the states into single-asset and cross-asset; a model
reading one instrument may not emit the cross-asset names. Two of the five
cross-asset states remain unreachable for stated data reasons, named at the
site rather than left as an absence.

**Persistence is the baseline, and it is high.** Regimes persist across the
large majority of consecutive bars, so a forecaster that does not beat "today
continues" has cost effort to be worse than a constant. The baseline is
implemented as an object, not described, so it is always scored beside any
forecast.

## What is still open

Named in `MILESTONE_LEDGER.md` rather than restated here, because an open-item
list in two places goes stale in one of them. The short form:

- The **sizing response** to a regime change — [[S21-decision-architecture]]'s
  concern, ruled in outline 2026-08-19, with its multipliers unruled. This is
  what the C1 scenarios actually wait on, not any regime capability.
- Whether the **BTC HMM and the newer estimators** are one family or two.
- Two cross-asset states blocked on data the estate does not hold.

## Added since this note was written — 2026-08-26

Appended rather than folded in, so the note's own history stays legible.

**A CAUSAL LABELLER NOW EXISTS, AND IT CLOSED A REAL GAP.** The estimator had
a hindsight labeller — disqualified as a signal in its own source — and no
public causal counterpart. So a backtest wanting regime-conditional
performance had only the hindsight one within reach, and the measurement
runner correctly REFUSED to compute the measure rather than accept labels
whose provenance nobody had stated. The refusal was right and there was
nothing to hand it.

The leak was never in the feature calculation, which was already
point-in-time. It was the THRESHOLD: taken over the whole series, so a 2015
bar was called calm partly by what 2024's volatility turned out to be. The
causal version recomputes it from bars strictly before each labelled one.
Scored at 92.1% agreement across 23 instruments against the hindsight target,
+3.3% over the only baseline a live system can run, against a 94.3% ceiling.

**R-EST-9, THE CALIBRATION HAIRCUT** — ruled 2026-08-25, recorded as
`MILESTONE_LEDGER.md` addendum 82. The decay monitor's problem was never
DISCRIMINATION (AUC 0.814, above 0.55 on 23 of 23) but CALIBRATION: it
overstates loud alarms by up to 42 percentage points while being accurate
below 50%. Shrinking toward the base rate recovers it.

**ACCURACY CANNOT SEE THAT RULING, AND THAT IS THE FINDING.** The gain lives
entirely in the DISTRIBUTION being honest, not the label changing — accuracy
is flat at +0.00% across every haircut at or below 0.5, while Brier improves
17.6%. The forecaster had been judged worthless under a metric structurally
unable to detect its value. **Any consumer reading only the most-likely state
receives none of the benefit** and would be right to call the forecaster
worthless, because to that consumer it is.

**THE DETECTION HALF NOW RUNS CONTINUOUSLY.** Two loops exist: one per-asset
across the §8 Group A screened universe against a live feed, and one joint
cross-asset view on a daily cadence. They are deliberately separate — several
single-asset calls are not a cross-asset view, and only the joint model can
see participation collapsing or correlations converging, which is what R-VOC-4
reserved the cross-asset states for. **The forecasting half is deliberately
NOT in the loop**, for the reason above.

**THE CROSS-ASSET MODEL HAS NEVER BEEN SCORED.** The single-asset estimator
has an agreement figure; the cross-asset one has none. Its first historical
sweep placed 32.7% of 2018-2026 in dislocation, which is either a genuine
feature of that period or the model over-firing, and nothing yet distinguishes
those. Treat its output as unvalidated.

To find any of this in code, run `capability_inventory.py --check regime` from
the repo. Paths are deliberately not written here.

## Related

[[S21-decision-architecture]] · [[S32-service-catalogue]] ·
[[S35-canonical-object-model]] · [[strategy-testing-arsenal]] · [[glossary]]
