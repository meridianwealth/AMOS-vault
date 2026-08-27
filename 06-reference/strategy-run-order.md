# Strategy run order: backtest, paper, live

**A REFERENCE NOTE, NOT AN ARCH-06 SECTION.** It was first written as
`01-architecture/S46-...` and moved on the same day: `01-architecture/`
holds ARCH-06's own sections, adding one is a §51 amendment, and a note
sitting there reads as ratified architecture when it is a procedure.
Nothing here governs; it points at what does.

Created 2026-08-25.

**This note is a SEQUENCE, not a fact sheet.** It says what must be true before
a strategy moves from one stage to the next, and points at where the facts
live rather than restating them. Every figure it might quote would go stale;
every pointer survives.

> **Before you build anything to satisfy a gate below, run:**
> `python tools/capability_inventory.py --check <term>`
>
> On 2026-08-25 one session built four things that already existed — a regime
> estimator (SVC-024 had shipped), a prose asset-class classifier (a structured
> column existed), an instrument escalation (item A1 already assigned it), and
> regime scoring (a ruled call store existed). None was a process failure. All
> four were not knowing what was there.

---

## The four stages, and what each is FOR

| stage | the question it answers |
|---|---|
| **0 — Specify** | what IS the rule? |
| **1 — Backtest** | did the rule have an edge, after costs and deflation? |
| **2 — Paper** | does the rule behave the same when the system runs it? |
| **3 — Live** | does it survive real fills? |

**They answer different questions and none substitutes for another.** A
strategy that skips stage 0 is tested as whatever the tester invented; one
that skips stage 2 is deployed on the assumption that backtest code and
runtime code agree, which in this estate they demonstrably do not — they do
not yet share an event loop.

---

## Stage 0 → 1: what must be true before a backtest

1. **Section E is complete**, or its gaps are recorded as `SPEC SILENT`.
   Trigger, exit, horizon, warm-up, sizing, benchmark, candidate + sweep.
2. **Section E was written BEFORE the data was examined.** Not asserted —
   arranged: the specification is committed first, by a script that reads no
   prices.
3. **The instrument is named** (item A1). It is the strategy's field, not a
   ruling to escalate.
4. **The candidate is pre-registered** and is the classic or cited
   parameterisation — never the grid's midpoint and never its best.

**The failure this gate exists for:** on 2026-08-25, 74 strategies were run
through one family classifier and produced 19 distinct results. All 72 records
were retracted. A strategy tested as something else is not a weak result; it
is not a result.

---

## Stage 1 → 2: what must be true before paper

1. **KC1 through KC5 evaluated, or each unevaluated one carries its reason.**
   "Not evaluated" is a statement; a blank is not.
2. **KC4 deflated against the configurations actually swept.** A candidate
   reported without its pool cannot be deflated at all.
3. **The benchmark is the right one.** KC1 is a ratio and a ratio needs a
   denominator. A long/flat timing rule is decided against HOLDING, not
   against cash — measured on S023, where the two differ completely.
4. **Cost resolved through the registry, with its COVERAGE stated.** Not a
   constant matched by hand. Where the registry cannot price the window, the
   run says how much was assumed.
5. **No two strategies claim an identical result.** Enforced by a test.

**And one thing this gate does NOT ask:** whether the edge is large. That is
KC1's job and it has a ruled floor.

---

## Stage 2 → 3: what must be true before live

1. **Paper and live share the pipeline.** They do — `paper_bot` and `live_bot`
   construct the same `RuntimePipeline`. **Backtest does not**, and that gap
   is open: a strategy validated in backtest runs different code in paper.
2. **The instrument is Sharia-SCREENED, not merely named.** Checklist item 0b
   is a separate gate. Naming a tradeable proxy asserts nothing about
   permissibility, and AMOS is **Sharia-screened, not Sharia-compliant**.
3. **A regime call, if the strategy conditions on one, is FILTERED in fact.**
   Both lookahead conjuncts bind: parameters recorded before the call, fitted
   on data before it.
4. **The sizing response is ruled.** A regime change obliges an exposure
   change; the multipliers are a capital decision and are unmade as of
   2026-08-25.

---

## Three traps this estate has actually fallen into

**A gate that passes because nothing happened.** C1-1's oracle fails only
where exposure ROSE. Apex opens no position, so `0 > 0` is false and it
returns OK on a system that did nothing. **Before recording any pass, ask what
would have to be true for it to FAIL** — and if the answer is "nothing the
system currently does", the check is vacuous and the pass is not a pass.

**A number that is right today and cannot stay right.** Cost was hardcoded to
a value matching the registry. Correct, and structurally unable to survive a
fee change. **Resolve, do not restate.**

**A decline that was true when written.** Capability claims go stale silently.
`scenarios/decline_staleness.py` fires when the surface moves — but it watches
module ARRIVAL and is blind to a capability landing inside a module already
watched, which is how the C1 declines stayed false for eleven days.

---

## Where the facts live

| question | where |
|---|---|
| does this capability already exist? | `python tools/capability_inventory.py --check <term>` |
| what is the rule? | `Strategy-Intake-Feasibility-Checklist.md`, Section E |
| what fills a gap the spec leaves? | the same file, E15a |
| what was tested and what happened? | `STRATEGY_HISTORY.md` |
| what was built and verified against what? | `MILESTONE_LEDGER.md` |
| what does a strategy cost to trade? | `execution/cost_registry.py` |
| which strategies are next, and why? | `data/conviction_register.json` |
| is a decision ratified? | the dated `MILESTONE_LEDGER.md` entry — never a draft, never a vault note including this one |

## Related

[[S21-decision-architecture]] · [[S32-service-catalogue]] ·
[[regime-components]] · [[milestone-plan]] · [[open-items]]
