---
section: 28
title: "Infrastructure And Deployment"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §28 — Infrastructure And Deployment

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
28. INFRASTRUCTURE AND DEPLOYMENT
Stages 0-1 use a modular monolith: typed Python packages, relational or durable embedded database, object storage for immutable artefacts, containerised reproducible environment, CI, and a queue only where evidence proves need.
Stage 2+ may separate security, authority, reconciliation, data ingestion or high-load services only where authority isolation, scaling or failure containment justifies the operational burden. There is no mandatory microservice decomposition.
Environments: LOCAL, DEVELOPMENT, TEST, REPLAY, SHADOW, PAPER, MICRO_LIVE, CONTROLLED and RECOVERY.
[AMENDED v1.1] Stage-to-environment and stage-to-authority ceilings. Each cell is a maximum, not a typical value.
Stage | Environments permitted | Max action level | Max authority
0 | LOCAL, DEVELOPMENT, TEST, REPLAY | Research | A1
1 | plus SHADOW, PAPER | Paper/Shadow | A2
2 | plus MICRO_LIVE, CONTROLLED | Controlled | A3
3 | unchanged | Scaled | A4
4 | unchanged | Scaled | A5 (deferred)
RECOVERY | RECOVERY | Observe | A0
RECOVERY operates at A0 and action level Observe irrespective of the stage from which recovery was entered.
[AMENDED v1.3] D6. RECOVERY is an environment reachable from every stage, not a stage in its own right. The row above states the ceiling that applies while in it, not a stage that must be entered.
[AMENDED v1.3] D5. Authority is capped by ENVIRONMENT as well as by stage. The effective ceiling is the lower of the two. Changing environment lowers held authority to the new ceiling; authority is never stranded above the ceiling of the environment it sits in.
Environment | Maximum authority
LOCAL, DEVELOPMENT, TEST, REPLAY | A1
SHADOW, PAPER | A2
MICRO_LIVE | A3
CONTROLLED | A4
RECOVERY | A0
Rationale: authority class governs what the system may do without human approval. Without D5 the system could hold A3 in the PAPER environment by a legal transition sequence, so that only environment routing stood between supervised autonomous execution and live execution. The authority envelope must fail closed independently of routing. Exhaustive re-enumeration with D5 and D6 applied returns 12,022 reachable states and zero invariant violations, with all nine previously closed properties still closed.
Configuration is executable behaviour: versioned, reviewed, hashed, approved, monitored and reversible.
Backups are unqualified until restore tests pass.
Recovery returns to safe mode and never automatically restores any authority class or action level above A0. [AMENDED v1.1]
```
