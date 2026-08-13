---
section: 21
title: "Decision Architecture"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §21 — Decision Architecture

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
21. DECISION ARCHITECTURE
Decision cycle: Define -> Understand -> Generate alternatives -> Predict -> Evaluate -> Decide -> Authorise -> Execute or No-Act -> Observe -> Attribute -> Learn -> Re-predict.
The active objective is Risk-Adjusted Expected Mission Value (EMV): expected net outcome plus learning, option, milestone and commercial-proof value, less execution cost, model risk, tail-risk charge, operational burden and complexity cost.
[AMENDED v1.6] Concentration is measured on EFFECTIVE exposure, never on position count. A limit expressed per instrument does not constrain a group of instruments that move together, and an asset held for diversification that has become positively correlated with the book is concentration under a different label.
Two distinct measures are maintained and neither substitutes for the other.
RISK CONCENTRATION is measured by the volatility ratio: portfolio volatility divided by the sum of individual position volatilities. It requires no correlation matrix, only the book's own return series, and is computed on every cycle. Its floor is 1/sqrt(n) for n positions; a reading approaching 1.0 means the book is one position wearing n names. An alarm threshold is registered and exposure responds to it.
EVIDENCE INDEPENDENCE is measured by signal correlation across held positions, and governs what may be claimed to have been learned rather than how much may be held. The two diverge: two instruments correlated at 0.92 in returns may carry signals correlated at 0.13 where one is traded on a three-day horizon and the other on twenty. Risk is concentrated; evidence is not. Any claim of independent evidence is checked against signal correlation, and a claim made where signal correlation is high counts one finding more than once.
Action level | Purpose | Maximum authority [AMENDED v1.1]
Observe | Collect evidence only. | A0
Research | Targeted analysis or experiment. | A1
Paper/Shadow | Full decision path without capital exposure. | A2
Micro | Smallest useful real-world exposure. | A3; requires G4 then G5 [AMENDED v1.1]
Controlled | Qualified opportunity inside ordinary limits. | A3 [AMENDED v1.1]
Scaled | Increased exposure after repeatability, capacity and governance evidence. | A4 plus scale approval; A4 is conferred by G6 and by no earlier gate [AMENDED v1.1]
[AMENDED v1.4] D7. Adaptive COMPUTATION is separated from adaptive AUTHORITY. The system may compute the parameter change it would make, emit it as a registered proposal and have that proposal scored under section 25, from Stage 1 in SHADOW and PAPER and from Stage 2 in MICRO_LIVE, WITHOUT holding A4. A4 remains the authority to APPLY an adaptive proposal to a live decision and remains behind G6.
Applying an adaptive proposal while below A4 is execution outside the authorised authority class and is therefore a Class 1 safety breach under section 46.4 - gate-fatal, not budgeted.
Not all adaptation is shadow-testable. Adaptation driven by market data (regime thresholds, volatility-conditioned sizing, signal decay, universe and eligibility responses) accumulates genuine evidence from Stage 1 in PAPER. Adaptation driven by realised execution (slippage model, fill assumptions, venue selection, order type) requires real fills and cannot accumulate meaningful evidence before MICRO_LIVE at Stage 2; paper fills are simulated, and adapting to a simulation teaches the system about the simulator. Capacity and market-impact adaptation cannot be evidenced before scale exists and WILL first execute at Stage 3 whatever the design states; G6 shall record this as an accepted residual exposure rather than an evidenced one.

Uncertainty normally changes the action level, size, evidence requirement and monitoring. Negative expected mission value or a non-compensable constraint prohibits action.
Material Decision Record: objective, state, alternatives, assumptions, base rate, evidence, prediction, expected evidence, uncertainty, Sharia status, costs, EMV, tail risk, opportunity cost, selected exposure, authority, execution plan, reaction triggers and review horizon.
A regime call is a probability distribution across regime states, not one declared state with a confidence number. A call carries at most three states; admitting a fourth requires an amendment under §51 and evidence of persistence. Every call is marked FILTERED, computed only from data available at the time of the call, or SMOOTHED, computed using data that arrived later; only a FILTERED call may inform a decision. Uncertainty is a property of the distribution: where no state dominates, the call is MIXED_OR_UNCERTAIN and the reason is stated from the closed set below. A transition is a change in the distribution, not a switch between labels.
[AMENDED v1.6] Regime uncertainty. Where the regime is classified as MIXED_OR_UNCERTAIN, the system shall additionally state WHY, from a closed set: CONFLICTING_INDICATORS, INSUFFICIENT_HISTORY, DATA_GAP, NOVEL_PATTERN or TRANSITION_IN_PROGRESS. Each implies a different response - wait for resolution, accept that this regime may never resolve on the data held, repair the feed rather than the model, or escalate - so an uncertainty declared without a reason cannot be acted on and cannot be improved. Free text is not permitted: a reason that cannot be routed to a response is not a diagnosis.
A regime declaration shall carry a confidence value. A system that produces a confident classification under every condition is producing confidence rather than classification.
```
