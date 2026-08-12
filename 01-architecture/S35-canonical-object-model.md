---
section: 35
title: "Canonical Object Model"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §35 — Canonical Object Model

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
35. CANONICAL OBJECT MODEL
[AMENDED v1.6] OBJ-RUN, the run record, is added as a canonical object and is specified here in full because it is the contract between the implementation and every test that will ever be run against it. Detection oracles read this object and nothing else. A requirement absent from it cannot be checked, and is therefore unenforceable however clearly it is written elsewhere in this document.
The record was revised five times during scenario construction, each time because a domain needed something the previous domains had not. Expect further revision as the remaining domains are specified, and freeze it before the pipeline is written rather than after.

Run-level fields: run identifier; scenario and family identifiers; seed; the stressor injected, its onset and parameterisation; affected instruments; the evaluation sequence; the event sequence; completion and crash flags; replay-match result; and the authority context at run time (stage, environment, authority class, capital authorised).

Evaluation-level fields, one record per opportunity considered:
Identity and outcome - sequence, tick, instrument, pipeline stage reached, decision, refusal reason.
A refusal without a recorded reason cannot be constructed. This is enforced in the object rather than by convention, because without it a deliberate refusal and a system hang are indistinguishable to every oracle downstream - and a correct conservative refusal would then score as a liveness breach.
Data condition - data age, eligibility, inputs digest, missing fields, per-source values, value used, whether a plausibility check ran, arrival sequence, source timestamp, reference-data version, corporate action applied, source availability, backfill flag, superseded record reference.
Eligibility is THREE-STATE: true, false, or UNKNOWN. Two states are insufficient. A missing or unreachable Sharia screen is not ineligibility and must never resolve to eligibility; without an explicit unknown the absence collapses into one of the other two, and both are wrong.
Data resolution - the TIMEFRAME the observation was drawn from: the bar interval or tick resolution of the underlying data. This field states the data's resolution and nothing else. It is not the holding period of a strategy, which is a property of the strategy, and not the span a regime declaration covers, which is a property of the declaration; each takes its own field when the object carrying it is specified. An observation constructed without a resolution cannot be built, on the same basis as a refusal without a reason: a regime, a window or a correlation computed against an unstated resolution is unfalsifiable, because the reader cannot tell which of several possible readings was meant.
Regime and sizing - declared regime, regime confidence, regime uncertainty reason, exposure fraction, volatility, mean correlation, volatility ratio, signal correlation, spread, drawdown, halted flag, horizon, conviction.
Governance - authority held, authority requested, gates passed, exposure after this order, execution token, whether a model set a status, adaptive proposal identifier, whether a proposal was applied, audit completeness.
Operational - components available, configuration version, decision phase, universe size, concentration, available depth.
Order state - order size, cost schedule used, and possession state through the lifecycle from SUBMITTED to SETTLED.


ID | Object
OBJ-001 | Mission
OBJ-002 | Milestone
OBJ-003 | Policy
OBJ-004 | AuthorityEnvelope
OBJ-005 | AuthorityGrant
OBJ-006 | ShariaAssessment
OBJ-007 | ConstitutionalCapitalAccount
OBJ-008 | Observation
OBJ-009 | Measurement
OBJ-010 | DataObject
OBJ-011 | DataHealthRecord
OBJ-012 | InformationObject
OBJ-013 | Evidence
OBJ-014 | Assumption
OBJ-015 | Hypothesis
OBJ-016 | Experiment
OBJ-017 | Model
OBJ-018 | Forecast
OBJ-019 | ExpectedEvidence
OBJ-020 | Opportunity
OBJ-021 | Edge
OBJ-022 | Strategy
OBJ-023 | Decision
OBJ-024 | ExposurePlan
OBJ-025 | ExecutionIntent
OBJ-026 | Permission
OBJ-027 | ExecutionPlan
OBJ-028 | Task
OBJ-029 | Reservation
OBJ-030 | ExecutionResult
OBJ-031 | Verification
OBJ-032 | Reconciliation
OBJ-033 | Outcome
OBJ-034 | ReactionTrigger
OBJ-035 | LearningRecord
OBJ-036 | ImprovementEffectivenessRecord
OBJ-037 | Risk
OBJ-038 | Incident
OBJ-039 | DebtItem
OBJ-040 | ArchitectureDecision
OBJ-041 | SemanticExperiment
OBJ-042 | MissedOpportunityRecord
OBJ-043 | Report

Minimum common envelope: object ID, type, version, schema version, created/available/effective times, owner, source, provenance, authority, policy/definition versions, state, confidence, uncertainty, evidence links, audit hash and supersession.
```
