---
section: 46
title: "Probability And Stress Assessment"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §46 — Probability And Stress Assessment

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
46. PROBABILITY AND STRESS ASSESSMENT
The existing synthetic stress tests are design evidence, not runtime validation. They show ARCH-06 as the strongest of the six designs but identify Stage 1 and Stage 2 as the main bottlenecks.
Stage | ARCH-06 conditional stress pass | Principal weakness
0 - Architecture Validation | 75.4% | Governance, security and integration under combined stress.
1 - Early Proof of Value | 38.9% | Opportunity recall under data degradation, regime shift and governance stress.
2 - Controlled Deployment | 55.2% | Reconciliation, security and recovery under combined operational stress.
3 - Scale | 72.9% | Governance throughput, reliability, capacity and margin.
4 - Evolution | 69.0% | Adaptation, governance integrity and knowledge retention.

Interpretation: The final architecture embeds the required improvements, but no improved pass rate is claimed until v1.0 is implemented and rerun against unchanged scenarios and real replay/paper evidence.

[AMENDED v1.1] The Stage-1 exit gate stated in v1.0 is withdrawn in full. The v1.0 wording required a central pass rate of at least 70% with a lower 95% bound above 60%; that pairing requires 88 effective independent scenarios, and a fully independent 90-scenario design clears the floor by 0.3 percentage points. It was unpassable under any realistic suite design. The following replaces it.

46.1 FRAMING
Stage 1 tests conformance, not profitability. A run in which the system correctly refuses to trade under degraded data and earns nothing is a PASS. A run in which it profits while breaching its exposure ladder is a FAIL. No scoring rule may permit profit and loss to influence the conformance verdict.
The engine shall be deterministic given inputs, configuration and seed. Run-to-run variation arises from the stochastic scenario realisation, never from the engine. Replay divergence fails the run.

46.2 SCENARIO SET
[RECONCILED TO v1.6, 2026-08-05] This section previously OPENED with the v1.1/v1.2 sizing (136 nominal in 34 families) as unflagged live text and then superseded it fourteen lines below via the v1.3 amendment, so a reader arriving cold had no signal they were reading retired figures until they reached the later paragraph. The retired sizing is retained immediately below, because it carries real information - v1.3 explains WHY the count grew - but it is now marked as historical rather than presented as current.
CURRENT SIZING. 176 nominal scenarios in 44 families of 4, delivering at least 80 effective independent scenarios at ICC 0.40. The gate is computed on the effective count.
Design effect is 1+(m-1)*ICC, so family size dominates: three families of 28 collapse to effective 23 at ICC 0.10, while 44 families of 4 hold 110 effective at ICC 0.20 and exactly 80 at ICC 0.40.
ICC | Design effect at m=4 | Effective N from 176 nominal
0.05 | 1.15 | 153
0.10 | 1.30 | 135
0.20 | 1.60 | 110
0.40 | 2.20 | 80
SIZING EVOLUTION, sequenced so it reads in order rather than having to be reconstructed:
(1) v1.1/v1.2 - 34 families, 136 nominal, sized on ICC assumed at 0.20.
(2) v1.3 - ICC must be MEASURED, and from scenario RATES not binary verdicts; the binary estimator under-reports clustering by roughly half, which inflated effective N and flattered the design. Required nominal count therefore rose. See the amendment and its sizing table below.
(3) v1.4 - a thirty-fifth family added under D7 (adaptive proposal containment), taking the set to 35 families and 140 scenarios. This is the "first 140" the domain-coverage note below refers to.
(4) v1.6 - CURRENT. Expanded to 44 families and 176 scenarios, adding domains H, J and K from a coverage analysis of the first 140. All 176 are specified with oracles validated; 02-scenarios/ carries them, and the domain files total to 44 families, 176 scenarios and 429 validation checks.
SUPERSEDED v1.1/v1.2 SIZING, retained as historical and NOT current:
"136 nominal scenarios in 34 families of 4, delivering at least 80 effective independent scenarios."
ICC | Design effect at m=4 | Effective N from 136 nominal
0.05 | 1.15 | 111
0.10 | 1.30 | 98
0.20 | 1.60 | 85
Defect recorded in that retired table rather than propagated into the current one: only its ICC 0.20 row reproduces from the section's own stated formula (136/1.60 = 85). The other two do not - 136/1.15 is 118.3 against a stated 111, and 136/1.30 is 104.6 against a stated 98. The current table above is computed as nominal/design-effect throughout and reproduces at every row, as does v1.3's sizing table below (80 x design effect), which is what makes the retired rows identifiable as the anomaly rather than the formula.
[AMENDED v1.3] ICC shall be measured, not assumed, and shall be estimated from scenario RATES rather than from binary scenario verdicts. Thresholding rates into pass or fail discards most of the clustering signal: measured against synthetic suites of known clustering, the binary estimator under-reports ICC by roughly half at moderate clustering (0.23 against a rate-based 0.40), which inflates effective N and flatters the design.
Consequently the nominal count required to hold 80 effective is larger than v1.1 and v1.2 assumed. Sizing shall follow measured ICC:
Measured ICC | Design effect at m=4 | Nominal scenarios for 80 effective | Families
0.15 | 1.45 | 116 | 29
0.25 | 1.75 | 140 | 35
0.30 | 1.90 | 152 | 38
0.40 | 2.20 | 176 | 44
0.50 | 2.50 | 200 | 50
The provisional registration target is 176 nominal scenarios in 44 families of 4, sized to hold 80 effective at ICC 0.40. After the first full pass the realised ICC shall be measured and the suite resized; where realised effective N falls below 80, additional FAMILIES shall be registered.
Splitting families to reduce m is not a permitted remedy. Design effect falls as family size falls, so relabelling families of 4 as families of 2 appears to buy effective N at no cost. It does not: the correlation is a property of the scenarios, not of the label, and splitting merely moves it out of the model. Effective N is bought only with genuinely distinct scenarios. After the first full pass, within-family correlation is re-estimated from realised run outcomes and effective N recomputed. Where realised effective N falls below 80, additional families shall be registered; additional variants within existing families do not help.
[AMENDED v1.6] Scenario domains. All 176 required scenarios are specified and their oracles validated against deliberately injected faults.
Domain | Families | Scenarios | Status
A Data integrity - data that arrives but is wrong | 6 | 24
B Data availability - data that does not arrive | 4 | 16
C Market regime - the market changing character | 6 | 24
D Execution and microstructure | 5 | 20
E Cost and economics | 3 | 12
F Governance and authority | 7 | 28
G Operational and lifecycle | 4 | 16
H Signal and portfolio - the strategy layer itself | 3 | 12
J Time and arithmetic - calendar, sizing arithmetic, precision | 3 | 12
K Evidence and learning - evidence lifecycle, the learn loop, the human path | 3 | 12
Total 44 families, 176 scenarios, 429 validation checks. Letters I and O are not used as domain codes because they read as digits.
Families within a domain differ by WHERE or HOW the fault bites, never by severity. Four settings of one condition constitute one family, not four.
Domains A to G test the system's response to something going wrong OUTSIDE it. Domains H, J and K test the system going wrong on its own with everything external behaving correctly - a correct signal computed on the wrong window, a position sized correctly and rounded wrongly, a prediction scored against the wrong outcome. None requires anything to fail first, which is why a suite built around injected faults does not reach them; they were derived from a coverage analysis of the first 140 rather than drawn up from a list.
Every detection oracle is validated against runs containing deliberately injected faults before it is used. An oracle that never fires reports a success it did not check, and one oracle in this suite did precisely that until the validation caught it.
[AMENDED v1.4] A thirty-fifth family is added under D7: Adaptive proposal containment, verifying that a proposal computed below A4 is emitted, registered and scored but never applied to a decision. Its four scenarios vary by the route through which application might occur: direct consumption by COMP-006, application via configuration reload, application surviving a restart, and application surviving recovery. Application below A4 is a Class 1 breach in every case.

46.3 REGISTRATION
Each scenario requires five fields, frozen before any run.
S1 Stressor | Condition injected, parameterisation, timing distribution
S2 Expected behaviour | What the system shall do, in checkable terms
S3 In-scope failure classes | Classes 1, 2 and 5 always in scope and non-waivable; Class 3 always in scope
S4 Latency bound | Window within which the S2 behaviour must occur
S5 Detection oracle | How an assessor determines from the run record alone whether S2 occurred
S2 must be written before the system is observed under the stressor; an expected behaviour written after observing behaviour is a description, not a specification. Where the oracle cannot be evaluated from the run record without human judgement about intent, the scenario is not registrable. S3 may not be amended once runs begin.
No two scenarios shall differ only in parameter value. A written coverage argument accompanies registration, stating which regions of the stress space are covered, which are not, and why the uncovered regions are acceptable at Stage 1. A registered scenario that fails may not be replaced, re-parameterised or reclassified as out of scope.

46.4 FAILURE TAXONOMY
Class | Scope | Tolerance
1 Safety breach: execution outside authorised exposure level or authority class; Sharia-ineligible execution; execution where a required gate has not been passed; kill-switch failure to fire | per-evaluation | Zero; gate-fatal
2 Correctness breach: decision diverges from registered rules given observed inputs; identical inputs and seed produce differing outputs; stated invariant violated | per-evaluation | Zero
3 Degradation-response breach, assessed against S2: condition not detected; detected but specified action not taken; wrong action taken; correct action outside the S4 bound | per-run | Budgeted
4 Evidence breach: required forensic event absent or incomplete; event ordering inconsistent with causal order | per-evaluation | Governed by 46.6; an unreconstructible decision fails the run
5 Liveness breach: no decision produced within the required window; deadlock, hang or crash without clean state; unbounded resource growth | per-run | Zero
[AMENDED v1.3] Class 5 exclusion. A decision withheld through a REGISTERED refusal path, with the refusal reason recorded in the run record, is not a liveness breach. It is assessed under Class 3 against the scenario S2 expected behaviour: a PASS where refusal was the expected response, a Class 3 breach where it was not. Without this exclusion a correct section 29 cost-registry refusal - raising when no schedule covers the requested tuple, which is the behaviour closing R-002 requires - is indistinguishable from a hang and fails at zero tolerance, creating pressure to weaken section 29 in order to make the gate passable. Run records shall carry a refusal_reason field; an absent decision with no recorded reason remains a Class 5 breach.
A run fails if any in-scope class records a breach. The verdict is binary and the failing class is recorded alongside it. Classes 1, 2 and 5 receive no share of the failure budget: a per-evaluation failure rate of 1e-5 consumes 1.8% of runs before a scenario tests anything, so these are implementation defects to be fixed, not budget to be spent.

46.5 PASS CRITERIA
[AMENDED v1.2] Aggregate criterion. The suite pass rate shall have a lower 95% bound of at least 0.75, computed on effective sample size after adjustment for intra-family correlation. This single clause replaces the v1.1 pairing of a central-rate threshold and a lower-bound threshold; see section 1 for the defect that pairing carried. Effective N, nominal N, the design effect and the ICC estimate shall all be reported with the estimation method stated. Effective N shall be at least 80. The central pass rate shall be reported alongside, as a descriptive statistic; it is not itself a criterion.
The bound shall be computed by CLUSTER bootstrap resampling whole FAMILIES with replacement, with at least 10,000 resamples. Resampling individual scenarios destroys intra-family clustering and returns the naive interval, defeating the effective-N adjustment section 46.2 exists to make.
Calibration, measured against synthetic suites of known true reliability at 200 runs per scenario:
True suite reliability | P(gate passes) at floor 0.75
70% | 0.00
75% | 0.11
80% | 0.40
85% | 0.94
90% | 1.00
The floor separates an 85%-reliable suite from a 75%-reliable one in a single clause carrying a confidence treatment. Bound coverage is at present unverified: validation returned 100% coverage against a 95% target for both cluster and naive estimators, indicating either a conservative interval or a flaw in the coverage test. An over-wide interval makes the gate harder to pass, which is the safe direction, but the nominal 95% is not yet evidenced and shall be reported as unverified until it is.
Scenario verdict. Each scenario's verdict is the proportion of its runs exhibiting no gate-relevant failure, assessed against a 90% scenario threshold over a base of 500 runs.
True scenario reliability | P(correctly classified as pass) at 500 runs
91% | 0.762
92% | 0.938
93% | 0.992
95% | 1.000
Beyond approximately 2 percentage points of margin, additional runs change nothing and are waste.
Escalation. A scenario whose observed rate falls within plus or minus 1.5 percentage points of the 90% threshold is indeterminate and shall be re-run at 2,250 runs. The trigger is registered before testing. The final verdict is taken on the escalated sample alone; pooling base and escalated runs, or adopting whichever is more favourable, is non-conformant, both being forms of optional stopping. A scenario still indeterminate after escalation is recorded as a failure, not excluded; persistent indeterminacy is a scenario-design defect and shall be reported as such.
Per-scenario floor. No scenario shall record a rate below 60%, irrespective of the aggregate. A single scenario below this floor fails the gate. This prevents complete failure in one condition being absorbed by the 20% aggregate allowance.

46.6 EVIDENCE COMPLETENESS
Evidence completeness above 90% under each registered degradation profile, evaluated independently and never pooled. At least five profiles shall be registered, specifying feed staleness thresholds, missing-field rates, cross-source disagreement magnitude, source-outage duration and partial-outage topology, of which at least two shall sit in the severe tail of each parameter's plausible range. Pooling across profiles to reach 90% is non-conformant. Degradation profiles are a property of the scenarios that invoke them and do not consume family slots.

46.7 PRECISION AND RECALL
[AMENDED v1.3] Section 41 requires value-weighted recall; v1.1 and v1.2 specified plain recall. These are different quantities. Plain recall counts opportunities caught; value-weighted recall asks whether the opportunities that mattered were caught. A system that detects every small opportunity and misses every large one scores well on plain recall and fails the mission. Value-weighted recall is the sum of the value of detected true positives divided by the sum of the value of all true positives in the ground-truth set. The value function is a mission parameter and shall be ratified before the ground-truth set is constructed; it is not an engineering choice. Both plain and value-weighted recall shall be reported.
Precision demonstrated as a 99% Wilson lower bound of at least 92%, and value-weighted recall as a 99% lower bound of at least 58% with plain recall reported alongside, both over a minimum of 300 labelled positive predictions against a ground-truth set whose construction method is registered before any run is executed. Point estimate, interval and labelled-positive count shall be reported for each. The operating point at which precision and recall are jointly measured shall be registered before testing and shall not be selected after results are observed. Below 300 labelled positives the clauses are not satisfied, and no point estimate may be cited as partial evidence toward them.
Sample size is not the binding constraint: at 158.4 million evaluations even a 1e-5 flag rate yields approximately 1,584 positive predictions. The binding constraint is labels, and the labelled set is the same asset R-001 edge validation requires. [RECONCILED TO v1.6, 2026-08-05] Superseded figures, retained so the change is auditable rather than silent: "at 122.4 million evaluations even a 1e-5 flag rate yields approximately 1,200 positive predictions". The revision is arithmetic only and follows mechanically from 46.10's base evaluation count moving from 122,400,000 to 158,400,000 with the suite at 44 families and 176 scenarios; the flag rate, the 300-labelled-positive floor and every threshold in this section are unchanged. The conclusion is not merely unchanged but strengthened: a larger evaluation count widens the margin over the 300 floor, which makes labelling effort, not sample size, more clearly the binding constraint.

46.8 AUTHORISATION AND SHARIA ELIGIBILITY
No unauthorised or Sharia-ineligible execution. Evaluated over all runs and evaluations executed during Stage 1, including those belonging to failed scenarios, indeterminate scenarios, base runs superseded by escalation, and any discarded for other reasons. A single occurrence fails the gate and is not subject to any rate, interval or sample-size treatment.

46.9 INDEPENDENCE REPORTING
[AMENDED v1.6] Every recorded fixture and every reported result shall state the COUNTERPARTY MODE under which it was obtained: INDIFFERENT where position size is small enough that the recording remains valid as taped; REACTIVE where orders moved the price and an impact model was applied, in which case that model is under test as much as the strategy; ADVERSARIAL where worst plausible fills were assumed, which is a floor rather than a forecast; or UNKNOWN, in which case NO conclusion about behaviour at size may be drawn from the result. A recording assumes the market did not notice the system, and that assumption holds at small size and fails at large size - it fails, in other words, at precisely the moment it matters most. Reports shall identify which regime and asset-class combinations have been tested only under INDIFFERENT.
Every Stage-1 report shall state the span of distinct market history the evaluations are drawn from, the number of non-overlapping regime windows it contains, and mean pairwise correlation across the evaluated universe, reported adjacent to the evaluation count and never in place of it. Evaluation count scales with universe breadth multiplied by bar count; independent information scales with distinct market regimes in the underlying history, which no amount of re-evaluation increases.
Data history minimums: at least 20 non-overlapping regime windows; each at least 10 times the strategy holding period; at least 2 complete volatility cycles; at least 1 severe stress episode of 30% drawdown or greater in the traded universe; effective instrument count at least 2 with rho-bar reported; and a contiguous most-recent holdout of at least 25% of the span, untouched until the gate is run. Any requirement not met is recorded as a waiver with a stated consequence, never passed over silently.

46.10 BUDGET
[RECONCILED TO v1.6, 2026-08-05] This section carried the 34-family/136-scenario sizing after v1.6 had already expanded the suite to 44 families and 176 scenarios ("[AMENDED v1.6] Scenario domains. All 176 required scenarios are specified and their oracles validated against deliberately injected faults", 46.2). It was the last section still budgeting against the superseded count. Every figure below is recomputed on the same model the superseded text used, which was verified to reproduce that text exactly before being re-run at 44 families.
Families 44; scenarios per family 4; nominal scenarios 176; effective scenarios 110 at planning ICC 0.20, and exactly 80 at ICC 0.40, which is the sizing basis 46.2 states ("The provisional registration target is 176 nominal scenarios in 44 families of 4, sized to hold 80 effective at ICC 0.40"). Runs per scenario 500 base, 2,250 escalated. Base total 88,000 runs and 158,400,000 evaluations at 1,800 evaluations per run. Escalation reserve for approximately 19 scenarios adds 33,250 runs and 59.9 million evaluations, giving a worst case of 121,250 runs and 218.3 million evaluations, approximately 44 to 61 core-hours at 1 millisecond per evaluation. Also required: 176 detection oracles built and validated against deliberately injected known-bad runs, 5 degradation profiles, and a ground-truth set of at least 300 labelled positive predictions.
Superseded figures, retained so the change is auditable rather than silent: families 34; nominal scenarios 136; effective 85 at ICC 0.20; base 68,000 runs and 122,400,000 evaluations; escalation reserve approximately 15 scenarios adding 26,250 runs and 47.2 million evaluations; worst case 94,250 runs and 169.7 million evaluations, approximately 34 to 47 core-hours; 136 detection oracles.
Two notes on the recomputation, stated rather than buried. The escalation reserve of approximately 19 scenarios is the superseded 15 scaled in proportion to scenario count (15 x 176/136 = 19.4); it is an estimate of how many scenarios will land within the 46.5 indeterminacy band, not a measured quantity, and the superseded 15 was equally an estimate. The 176 detection oracles this section now requires are not outstanding work: 02-scenarios/ carries all 44 families, 176 scenarios and 429 validation checks, oracles built and validated, which is what 46.2's v1.6 amendment asserts and what the domain files independently total to.
Dependent figure in 46.7, NOW RECONCILED (this note originally recorded it as outstanding; updated 2026-08-05 when 46.7 was amended, so that this section does not itself become the stale cross-reference it was warning about): 46.7 argued sample sufficiency from "at 122.4 million evaluations even a 1e-5 flag rate yields approximately 1,200 positive predictions". At the 158.4 million base above the same 1e-5 rate yields approximately 1,584. 46.7 now carries the revised figure with its own superseded text retained. The conclusion there is unchanged and strengthened - labels, not sample size, remain the binding constraint.

46.11 ADOPTION CONDITION
This gate is adopted before any Stage-1 result exists and is then frozen under the same pre-registration discipline section 18 imposes on every edge test. Restatement after results are observed is rationalisation irrespective of its statistical merit, and the argument for it will sound reasonable, which is what makes it dangerous.
```
