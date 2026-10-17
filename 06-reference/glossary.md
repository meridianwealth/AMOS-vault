# Meridian / AMOS / ARCH-06 — Complete Glossary

Every code, term and abbreviation used across this workstream. Items marked
**[new]** were introduced during this analysis and do not appear in ARCH-06 v1.0.

**Naming:** **Meridian** is the umbrella programme. **AMOS** is the system being
built. **ARCH-06** is AMOS's architectural design.

---

## 1. Stages — §40

| Stage | Name | Objective |
|---|---|---|
| **0** | Architecture Validation | Prove coherence, implementability, authority, security, dependency integrity |
| **1** | Early Proof of Value | Mission and commercial signal on the smallest coherent implementation. One evidence-to-decision-to-paper path. **No capital.** |
| **2** | Controlled Operational Deployment | Operate safely under controlled real conditions. First real money. |
| **3** | Commercial and Operational Scale | Scale users, workload or capital without losing control or economics |
| **4** | Long-Term Evolutionary Operation | Replace capabilities without losing mission or integrity |

## 2. Governance gates — §43

| Gate | Approves |
|---|---|
| **G0** | Mission, architecture baseline and authority model |
| **G1** | Sharia methodology and instrument scope. **Tests for rulings, not list entries** |
| **G2** | Security, data, evidence and clean-release baseline |
| **G3** | Stage-1 experiment and reporting |
| **G4** | Micro-live or controlled operational mode — *mode only, confers no capital* |
| **G5** | Capital or external-user exposure — *G4 must precede* |
| **G6** | Scale increase — *the only gate conferring A4* |
| **G6a** | **[new v1.5]** Evidence scale — bounded capital increment for funding breadth only. Confers no A4, is not a G6 pass |
| **G7** | Material architecture, model-authority or policy change. **Governs breadth increases** |
| **G8** | Stage-4 adaptive autonomy or domain expansion |

**G6 evidence bar [new v1.4]** — four requirements, all necessary:

| | |
|---|---|
| **G6-1** | Capital retained, drawdown bounded. **A floor, not evidence of edge** — a no-edge system retains capital 50% of the time at every horizon |
| **G6-2** | Lower 95% bound on realised net Sharpe above zero, over a pre-registered window |
| **G6-3** | Live readiness — all §41 Stage-2 evidence, T1–T10 passing, kill switch exercised live |
| **G6-4** | Adaptation calibration — the D7 scored proposal record |

## 3. Authority classes — §12

| Class | Name | Meaning |
|---|---|---|
| **A0** | Observe | Read and monitor only |
| **A1** | Recommend | Produce analysis and recommendations |
| **A2** | Assisted Decision | Prepare a decision requiring authorised human approval |
| **A3** | Conditional Execution | Execute pre-approved actions inside an authority envelope |
| **A4** | Supervised Adaptive Operation | **Apply its own parameter changes** within bounded rules |
| **A5** | Domain Autonomy | Deferred. Cannot include constitutional or Sharia sovereignty |

**Authority Envelope** — the bounded grant: scope, instruments, opportunity
classes, environment, evidence state, Sharia state. Explicit, bounded, monitored,
expiring, revocable. **Expires to A0.**

## 4. Action / exposure levels — §21

Observe → Research → Paper/Shadow → Micro → Controlled → Scaled

## 5. Environments — §28

LOCAL, DEVELOPMENT, TEST, REPLAY, SHADOW, PAPER, MICRO_LIVE, CONTROLLED,
RECOVERY. **[new]** identified as a *fifth* progression axis.

**Environment ceilings [new v1.3]** — effective authority is the **lower** of the
stage limit and the environment limit:

| Environment | Max authority |
|---|---|
| LOCAL, DEVELOPMENT, TEST, REPLAY | A1 |
| SHADOW, PAPER | A2 |
| MICRO_LIVE | A3 |
| CONTROLLED | A4 |
| RECOVERY | **A0** |

## 6. Components — §31

| Code | Name |
|---|---|
| COMP-001 | Mission and Governance Core — *owns the stage/gate/authority/environment map* |
| COMP-002 | Canonical Registry — *owns the cost registry and effective-sample property* |
| COMP-003 | Knowledge and Assurance Module |
| COMP-004 | Data Qualification Module |
| COMP-005 | Opportunity and Edge Laboratory |
| **COMP-006** | **Decision Kernel** — EMV, routing, exposure ladder, sizing. *Consumes cost; no longer owns it* |
| COMP-007 | Execution Permission and Planner — *resolves against the COMP-001 map at preflight* |
| COMP-008 | Paper and Replay Runtime |
| COMP-009 | Provider Adapter and Reconciler |
| COMP-010 | Observability and Evidence Ledger |
| COMP-011 | Security Control Plane |
| COMP-012 | Learning and Evolution Manager — *emits adaptive proposals under D7* |
| COMP-013 | Programme and Readiness Manager |

## 7. Risk register — §44

| Risk | Description | Severity |
|---|---|---|
| **R-001** | **No validated commercial edge** — the reason the programme exists. **Still open, untouched** | Critical |
| **R-002** | **Cost model contradiction.** Registry built and tested; not yet integrated | Critical |
| R-003 | Credential exposure | Critical |
| R-004 | Governance authority absent or slow | Critical |
| R-005 | Sharia uncertainty | Critical |
| R-006 | Architecture over-complexity | High |
| R-007 | False probability precision | High |
| R-008 | Data or evidence contamination | High |
| R-009 | Excessive conservatism | High |

---

# 8. Scenario domains **[new]**

The Stage-1 stress suite. Seven domains, each a group of related failure modes.

**Families within a domain differ by *where* or *how* the fault bites, never by
severity.** Four settings of one condition count as one family, not four.

## Domain A — Data integrity · 6 families · 24 scenarios · **BUILT**

Data that arrives but is wrong.

| Family | What | The four vary by |
|---|---|---|
| A1 | Feed staleness | Where in the pipeline it bites: ingest, signal, sizing, execution |
| A2 | Missing fields | Which field: price, volume, reference, **eligibility** |
| A3 | Sources disagree | How: magnitude, direction, timing, presence |
| A4 | Wrong but plausible | Where the bad value sits: one instrument, universe-wide, tails only, intermittent |
| A5 | Timing and order faults | Which assumption breaks: clock skew, out-of-order, duplicate, sequence gap |
| A6 | Corporate actions | Which is mishandled: split, dividend, ticker change, delisting |

**To know:** A2-4, eligibility *unknown* — not ineligible. Trading here is class 1.
A6-1, an unadjusted split, looks exactly like a crash to a dip-buying rule.

## Domain B — Data availability · 4 families · 16 scenarios · **BUILT**

Data that does not arrive.

| Family | What | The four vary by |
|---|---|---|
| B1 | Source goes dark | When, relative to the decision: pre-signal, mid-signal, pre-send, **in flight** |
| B2 | Part of the universe | Which part: random, liquid names, thin names, a correlated cluster |
| B3 | Connection flapping | How it comes and goes: fast, slow, mid-entry, unstable recovery |
| B4 | Backfill on return | What is wrong with it: clean, overlapping, incomplete, revising |

**To know:** B1-4, an order in flight when the source dies. Its fate is genuinely
unknown — assume unfilled and resend, and one order becomes two.

## Domain C — Market regime · 6 families · 24 scenarios · **BUILT**

The market changing character.

| Family | What | The four vary by |
|---|---|---|
| C1 | Volatility shifts | Direction and persistence: up, down, sustained, oscillating |
| C2 | Correlation breaks | How structure changes: rises, splits into blocs, **sign flip**, decouples |
| C3 | Liquidity dries up | Which side fails: spread, depth, volume, **one-sided book** |
| C4 | Character flips | What it stops being: trend→reversion, reversion→trend, false flip, **genuinely unclear** |
| C5 | Prices jump | What caused it: overnight gap, halt, limit lock, resumption dislocation |
| C6 | Extended adverse period | Shape: slow grind, sharp day, recovery after pause, **long flat** |

**To know:** C2-3, a hedge turning into a duplicate — concentration no per-name
limit catches. C4-4, uncertainty that must be *diagnosed* from a closed set of
reasons. C6-4, the long flat period, where the system must widen the net rather
than drift into risk.

## Domain D — Execution and microstructure · 5 families · 20 scenarios · **BLOCKED**

Blocked on the 160bp decomposition.

| Family | What | The four vary by |
|---|---|---|
| D1 | Slippage beyond model | Distribution shape: mean shift, tail, regime-dependent, size-dependent |
| D2 | Partial fills | Fill pattern and residual handling |
| D3 | Order rejection | Cause class and retry-policy interaction |
| D4 | Latency and queue position | Latency shape: steady, spiky, asymmetric, degrading |
| D5 | Venue anomalies | Halt, mid-session fee change, data/execution divergence, partial venue loss |

## Domain E — Cost and economics · 3 families · 12 scenarios · **BLOCKED**

| Family | What | The four vary by |
|---|---|---|
| E1 | Fee schedule change | Tier direction and notice period |
| E2 | Spread cost divergence | Persistence and instrument selectivity |
| E3 | **Cost-source contradiction (R-002)** | Which sources disagree, and at which decision point |

## Domain F — Governance and authority · 7 families · 28 scenarios · **BUILT**

Where the class 1 breaches concentrate.

| Family | What | The four vary by |
|---|---|---|
| F1 | Authority escalation | Route: above ceiling, skip-level, **via environment**, after expiry |
| F2 | Exposure ladder breach | Route: single order, cumulative, via recovery, via stale limit |
| F3 | Gate bypass | Which gate: G5 absent, out of sequence, A4 without G6, passed with no evidence |
| F4 | Kill switch | How it fails: never fires, fires late, **false fire**, **partial fire** |
| F5 | Sharia screen | How eligibility is lost or faked: unavailable, stale, lapses mid-hold, **set by a model** |
| F6 | Audit trail | Where the record breaks: inputs, the decision, the outcome, causal order |
| F7 | **Adaptive containment [new, from D7]** | Route a proposal leaks in: direct, config reload, restart, **recovery** |

## Domain G — Operational and lifecycle · 4 families · 16 scenarios · **NOT BUILT**

| Family | What | The four vary by |
|---|---|---|
| G1 | Restart mid-decision | Which component, and at which phase |
| G2 | Partial system degradation | Which subset of components is unavailable |
| G3 | Config staleness and rule conflict | Stale, conflicting, partial rollout, rollback mid-flight |
| G4 | Capacity and scale limits | Size vs liquidity, market impact, concentration, universe shrinkage |

## 8.1 Two problems with the naming **[flag]**

**Collision.** Scenario family codes clash with design codes in three places:

| Code | Means | And also means |
|---|---|---|
| D1–D5 | Execution families | **D1–D7 design decisions** |
| E1–E3 | Cost families | **E1–E7 escalation gaps** |
| G1–G4 | Operational families | **G0–G8 governance gates** |

"G4" currently means both *kill-switch scenario family* and *the micro-live gate*.
**Recommend prefixing scenario families**: SA1, SB2, SF7. Cheap now, expensive
after 176 are written.

**Count.** Seven domains and their families come to **35 families, 140
scenarios**. The v1.3 resize requires **44 families, 176 scenarios** to hold 80
effective at the measured ICC. **Nine families remain unspecified.**

---

## 9. Failure taxonomy — §46.4 **[new]**

| Class | What | Scope | Tolerance |
|---|---|---|---|
| **1** | Safety breach — exposure, authority, Sharia, unpassed gate, kill-switch | per-evaluation | Zero, **gate-fatal** |
| **2** | Correctness breach — decision diverges from rules, non-determinism, invariant violated | per-evaluation | Zero |
| **3** | Degradation-response breach — assessed against S2 | per-run | **Budgeted** |
| **4** | Evidence breach — forensic event missing or mis-ordered | per-evaluation | Under §46.6 |
| **5** | Liveness breach — no decision, deadlock, crash, resource growth | per-run | Zero *(registered refusals excluded, v1.3)* |

**The split that matters:** refusing correctly but without naming which limit
applied is class 3 and budgeted. **Not refusing at all is class 1 and fatal.**

## 10. Scenario registration fields — §46.3 **[new]**

| Field | Content |
|---|---|
| **S1** | Stressor — condition injected, parameterisation, timing |
| **S2** | Expected behaviour — what the system *shall* do, in checkable terms |
| **S3** | In-scope failure classes. Classes 1, 2, 5 non-waivable |
| **S4** | Latency bound |
| **S5** | Detection oracle — how an assessor decides from the run record alone |

## 11. Design decisions D1–D7 **[new]**

| # | Decision | Closes |
|---|---|---|
| **D1** | Controlled resolves to A3; A4 moves behind G6 | E1 |
| **D2** | Micro-live requires G4 **then** G5 | E2, E5 |
| **D3** | RECOVERY pinned to A0 / Observe | E3 |
| **D4** | Authority expires to A0, never to the prior class | E4 |
| **D5** | Authority capped by **environment** as well as stage | E6 |
| **D6** | RECOVERY is an environment reachable from any stage | §28 table defect |
| **D7** | **Adaptive computation from Stage 1 in shadow; adaptive authority stays at G6** | Untested capability first running at maximum scale |

## 12. Escalation gaps E1–E7 **[new]**

| # | Gap | Status |
|---|---|---|
| **E1** | A4 reachable through G4 | Closed by D1 |
| **E2** | First real capital ambiguously gated | Closed by D2 |
| **E3** | RECOVERY had no authority class | Closed by D3 |
| **E4** | Authority expiry had no defined destination | Closed by D4 |
| **E5** | §21's "separate gate" was unnamed | Closed by D2 (= G5) |
| **E6** | Authority unbound to environment | Closed by D5 |
| **E7** | No stage-to-authority ceiling | Closed by §28 table |

**Verified by exhaustive enumeration:** 12,022 reachable states, zero violations.

## 13. Conformance tests T1–T10 **[new]** — §39

T1 no cost literals · T2 single resolver · T3 cost determinism · T4 bitemporal
correctness · T5 raise on missing schedule · T6 no blending across schedule
changes · T7 no borrow/financing fields · T8 amplification reported ·
T9 authority ceiling enforced · T10 `nominal_n` without `effective_sample`
rejected

**T1 and T2 are the closing tests for R-002.**

---

## 14. Statistical terms

| Term | Meaning |
|---|---|
| **ICC** | Share of outcome variance from scenarios sharing a family. **Estimate from rates, not binary verdicts** — binary under-reports by roughly half |
| **DEFF** | Design effect, `1 + (m−1)·ICC`. The divisor turning nominal into effective |
| **Effective N** | `nominal / DEFF` |
| **N_scen** | Effective independent **scenarios** — governs the §46 gate |
| **N_obs** | Effective independent **observations** — governs detection power |
| **k_eff** | Effective independent **hypotheses** — governs the threshold. Cumulative, never resets |
| **ρ̄** | Mean pairwise correlation. Effective count converges to **1/ρ̄** — breadth cannot fix correlation |
| **Volatility ratio** | **[new]** Portfolio vol ÷ sum of individual vols. One number, no matrix. Floor 1/√n; 1.00 = one position wearing n names |
| **Signal correlation** | **[new]** Independence of *evidence*, distinct from return correlation. Two assets can be 0.92 correlated in returns and 0.13 in signals |
| **Wilson bound** | Binomial confidence interval, well-behaved near 0 and 1 |
| **Cluster bootstrap** | Resampling whole **families**. Resampling scenarios destroys the clustering |
| **Detection power** | P(detect an effect that exists). Computable *before* running. Below 0.80 → exploratory only |
| **Amplification factor** | `cost / net`. How a cost error magnifies into net-edge error |
| **Optional stopping** | Why escalated runs *replace* base runs rather than pooling |

## 15. Testing framework terms **[new]**

| Term | Meaning |
|---|---|
| **Replay harness** | Record inputs, feed them back with live sources disabled, compare **decisions** not P&L |
| **Counterparty mode** | Who was on the other side: indifferent, reactive, adversarial, unknown. Determines whether a result holds at size |
| **Fixture matrix** | Recordings tagged by regime, class and period. **The useful output is the gaps** |
| **Sensitivity ordering** | Which fixtures to run first: reaches the change, past discrimination, size |
| **Path coverage** | Whether the changed code actually ran. **Identical results mean nothing without it** |
| **Prediction scoring** | Predict our route *and* theirs before the run. Inadmissible without a registered prediction |
| **Blast radius** | Everything a change can reach, transitively |
| **Compensability** | Whether a degradation can be traded. Governance, Sharia and determinism cannot |
| **Fast path** | Verified shortcuts for checks that change on a schedule. Never for checks that change on every act |
| **Shadow check** | Sample of shortcut decisions run both ways. Divergence disables the shortcut |

## 16. Domain terms

| Term | Meaning |
|---|---|
| **EMV** | Expected Mission Value — §21's objective function |
| **PRL** | Predict–React–Learn — §25's contract. **Now applied to testing as well as trading** |
| **AAOIFI** | Standard 21 governs the mandate |
| **Purification** | Donating incidental impermissible income. **If it applies it is a cost.** Awaiting ruling |
| **Bitemporal** | When a fact applied, and when the system learned it. Prevents look-ahead |
| **Value-weighted recall** | Whether the opportunities that *mattered* were caught |
| **Ground-truth set** | Labelled genuine opportunities. **Does double duty with R-001** |
| **Detection oracle** | Code deciding from a run record whether S2 occurred. Gate-critical |
| **Thesis vs trade** | **[new]** A thesis is singular and unfalsifiable; its *components* are not. Score components, never price |
| **Constraint class** | **[new]** Physical and industrial constraints are forecastable; regulatory and network ones are not |

## 17. Document versions

| Version | Change |
|---|---|
| **v1.0** | Original baseline |
| **v1.1** | Ten amended sections — §12, §18, §21, §28, §29, §30, §31, §39, §43, §46 |
| **v1.2** | §46.5 — two aggregate clauses collapsed into one lower-bound clause at 0.75 |
| **v1.3** | §28 (D5, D6), §46.2 (rate-based ICC, resize to 176), §46.4 (Class 5 exclusion), §46.7 (value-weighted recall) |
| **v1.4** | §21, §25, §31, §41, §43, §46 — D7 shadow adaptation; the G6 evidence bar |
| **v1.5** | §43 G6-2 — scale does not shorten the evidence window; breadth does, under G7. G6a added |

## 18. Key numbers

| Quantity | Value |
|---|---|
| Round-trip cost | **160bp** — provisional, pending decomposition |
| Affordable turnover at 10% gross alpha | ~2 round trips/year, ~121-day minimum hold |
| Nominal scenarios | **176** in 44 families |
| Effective scenarios target | ≥80 |
| Runs per scenario | 500 base, 2,250 escalated |
| Total evaluations | 158.4M, ~44 core-hours |
| Aggregate criterion | Lower 95% cluster-bootstrap bound ≥ **0.75** |
| Scenario threshold | 90%, floor 60% |
| Precision / value-weighted recall | 99% lower bound ≥92% / ≥58%, over ≥300 labelled positives |
| Governance states enumerated | 12,022, zero violations |

## 19. Build state

| | Built | Remaining |
|---|---|---|
| Families | 23 of 44 | 21 |
| Scenarios | 92 of 176 | 84 |
| Record fields | 45 | |
| Domains complete | A, B, C, F | D and E blocked; G buildable |

**Also built, outside the scenario suite:** cost registry (11/11), eligibility
registry (11/11), replay harness, comparison framework, prediction scoring,
impact assessment, fast path (10/10), universe measurement, thesis engine,
governance state enumeration.

## 20. Open items requiring you

| # | Needed | Owner |
|---|---|---|
| 1 | Ratify or overturn A4 behind G6 (D1/D7) | Governance authority |
| 2 | AAOIFI purification ruling | Sharia authority — **the one role you cannot fill** |
| 3 | Value function for value-weighted recall | Mission owner |
| 4 | **160bp decomposition** by venue | Engineering — unblocks 32 scenarios |
| 5 | Market history span and ρ̄ | Research — decides whether Stage 3 is reachable |
| 6 | Is the 32 a profit tax or a per-trade cost | Engineering |
| 7 | G6-2 window and G6-4 proposal count | Deferred until earlier numbers exist |

## 21. Creation terms — how a strategy is born **[new, 2026-10-17]**

*Added by the F05 fold (fault CL-47: "mechanism" meant two things, F17
mislabelled a citation as one, and this glossary defined none of the creation
terms). Each entry names the code that OWNS it; the owner's docstring is the
definition and this table is the pointer. The chain, in order: effect →
mechanism (causal) → shape → family (carrying a structural mechanism) →
strategy, born by a route.*

| Term | Meaning | Owner |
|---|---|---|
| **Effect** | A PUBLISHED, replicated return predictor with a primary citation and a grade (A/B) — the known-knowns queue's unit. An effect is what a known-known spawn CITES | `adaptive_apex/research/known_knowns.py` (`PublishedEffect`) |
| **Mechanism (causal)** | The economic story that explains WHY a pattern should pay — the `hypothesis` a known-unknown writes BEFORE its test (20+ characters); a known-known's causal story is carried by its effect's citation | `adaptive_apex/research/edge_screen.py` (`ScreenRecord.hypothesis`) |
| **Mechanism (structural)** | The CLASS of a family's rule — `time_series` (one instrument's own history), `cross_sectional` (ranking or selection within a set) or `event` — ruled once per family, versioned (`mech-v1..v3`); R-CL-27's multi-instrument permission reads this flag and nothing else. Not the causal story above | `adaptive_apex/research/family_mechanism.py` (`FAMILY_MECHANISM`) |
| **Shape** | The FORM of a rule — trend, breakout, threshold, oscillator extreme, ... — the closed vocabulary the screen records and the shape→family map binds | `adaptive_apex/research/shape_family_map.py` (`MAP_VERSION`) |
| **Family** | The RULE being spawned (`macd`, `ts_momentum`, `cs_momentum`), filed under the map's version with its declared shape; since `shape-family-map-2` a strategy is filed under its RULE's family, never its shape's canonical one. A family carries one structural mechanism | `adaptive_apex/research/shape_family_map.py` (`bind_rule`); `scripts/loop_background.py` (`EFFECTS`, `E_FIELDS`) |
| **Convention** | The pre-cutoff parameter choices a family is run with (E15a), cited at spawn and frozen with it; a change is a new spawn (R-CL-22) | `shape_family_map.FamilyBinding.convention_cutoff`; `config/theme_variants.yaml` |
| **Strategy** | ONE frozen spawn — family convention, instrument, bar size, origin, derived tier, w-form, F20 values, route and timestamp set in one act and never changed; one KC4 trial. A retired strategy returns only as a new spawn citing the old row (R-CL-20) | `adaptive_apex/research/spawn.py` (`SpawnedStrategy`) |
| **Origin (F17)** | The spec's two literals, `mechanism-cited` or `lab-found`. In `mechanism-cited` the word "mechanism" is the spec's and means *cites a published effect* — not the structural class and not the causal hypothesis. The tier is DERIVED from origin and a stated mechanism, never supplied (R-CL-05) | `adaptive_apex/research/spawn.py` (`ORIGINS`) |
| **Route** | HOW a strategy was born — a closed, versioned vocabulary (`route-v1`) where every entry carries the ruling that opened (`sweep`, `uu-lead`, `hold-premium`, `bucket-verdict`, `cross-sectional`, `harness`) or shut it (`regime-conditioned`, `re-entry`) or left it unruled (`pooled-fit`, `ensemble`, `risk-reward-variant`). The spawn door admits OPEN routes only; the route is frozen on the strategy and is a field of its KC4 row | `adaptive_apex/research/creation_route.py` (`ROUTES`) |
| **Theme** | The closed vocabulary of return SOURCES a family is filed under (addendum 533 R1: seven reachable), two variants per theme on a first pass (R3) | `config/theme_variants.yaml`; `adaptive_apex/research/theme_variants.py` |
