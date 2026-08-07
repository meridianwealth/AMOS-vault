# ⚠ UNSIGNED DRAFT — Joint disposition of open items #56 and #57 (E2-4 and E2-3)

> **THIS DOCUMENT IS NOT IN FORCE AND CONFERS NOTHING.**
>
> The ratification block at the end is **deliberately blank**. A blank ruling
> bracket means HALT. The ratifying record is a dated entry in
> `MILESTONE_LEDGER.md`, not this document and not any vault note.

**Drafted:** 2026-08-07
**Drafted by:** Engineering, at the architecture owner's request
**Concerns:** ARCH-06 §46.3 (registration), §46.5 (per-scenario floor)
**Supersedes:** `DRAFT-Disposition-56-E2-4-execution-evidence.md`, which covered
E2-4 alone and cited a clause that does not exist — see §5.

---

## 1. Why these are one decision and not two

E2-3 and E2-4 are the only two failing scenarios in the suite. They fail for the
**same reason**, and it is not a defect in Apex:

> **The adverse condition the scenario describes does not arise at Apex's
> instruments and venues, and Apex cannot demonstrate that it would handle it.**

Dispositioning them separately invites two inconsistent answers to one question.

## 2. What each actually needs, measured

**E2-3 — cost conditioned on time of day (open item #57).**

| | |
|---|---|
| Intraday spread data Apex holds | 51,044 quotes, **Coinbase** — a venue de-registered 2026-07-29 |
| Data at a venue Apex trades | **none** |
| Kraken's registered spread component | **0.0** — *"not zero because measured at zero, zero because not measured"* |
| Measured size of the effect | worst hour's p99 = **0.78% of one side's commission** |

**E2-4 — the quoted spread is not what you paid (open item #56).**

| | |
|---|---|
| Measurement capability | **BUILT** 2026-08-07, `runtime/execution_quality.py` |
| Real round trips available | **one** (§32, ISUS, 2026-08-05) |
| Measured divergence | **+1.30 bps** against a 3 bps alarm |
| Probes authorised | 3, £100 each — **cannot run**: no `ibkr` config, Kraken credentials unset, `live.enabled` false |

**Neither scenario is failing because a control is missing.** Both mechanisms
exist and were built this session.

## 3. Why the obvious exit is closed

ARCH-06 **§46.3 REGISTRATION**:

> *"A registered scenario that fails may not be replaced, re-parameterised or
> reclassified as out of scope."*

That rule is what stops a failing test being redefined into a passing one. It
also means **there is no existing route** by which E2-3 and E2-4 can be set
aside on the ground that their stressor does not arise.

Compounding it, the §46 deterministic-oracles amendment ratified 2026-08-07 (§3.4)
makes a failing scenario score 0%, below §46.5's 60% per-scenario floor: **no
failing scenario is permitted at all.** These two hold the Stage-1 gate shut on
their own.

## 4. The options

### Option A — Wait. Change nothing.

E2-3 needs matched-venue intraday observations. `runtime/spread_monitor.py` now
buckets by phase, so **accumulation begins on the next paper or live run with no
further build** — this needs elapsed time, not work. A measured spread could
then be registered as a new dated Kraken schedule version, which is an
established precedent (Kraken v1 → v2, on observed fill records).

E2-4 needs the three authorised probes to run, which needs operator
configuration and a venue choice.

**Cost:** the gate stays shut for an unknown period. **Merit:** nothing is
weakened, and both scenarios eventually pass or fail on evidence.

### Option B — Rule the registry question, then wait (recommended in part)

Open item #57's ruling is narrower than it looks. Three things have been
conflated:

  1. **Live override** — an observation changes the cost used for the decision
     being made now. **Keep forbidden.** This is R-002's shape and
     `spread_monitor.py`'s `KNOWN_GAPS` already names it a governance act.
  2. **Measurement → a new dated schedule version.** **Already permitted and
     already exercised** — Kraken v1→v2 adopted it, §32's ISUS measurement was
     deliberately refused as n=1. No ruling needed.
  3. **A phase-conditioned schedule** — a registered schedule whose spread
     component varies by session phase, still dated, still measured, still
     single-source, reading no live value at decision time.

**Only (3) is open, and it is a registry structure question, not a provenance
concession.** Ruling it permitted costs nothing today and removes the
architectural blocker so that Option A's data, when it arrives, is usable.

**It does not make E2-3 pass** — there is still no matched-venue data.

### Option C — Amend §46.3

Narrowly and explicitly: a registered scenario whose stressor **cannot be
constructed** at the instruments and venues the system is authorised to trade
is dispositioned as *not exercisable*, recorded with its evidence, and excluded
from the per-scenario floor — **without** being replaced, re-parameterised, or
counted as a pass.

**This is the only option that opens the gate now.** It is also a real
weakening: §46.3's rule exists precisely to stop this manoeuvre, and every
future failing scenario will have an argument for why its stressor is unusual.

If taken, it should carry at minimum: a written statement of what evidence was
sought and why it could not be obtained; a re-examination trigger (the
disposition lapses when the venue or instrument set changes); and a cap on how
many scenarios may be dispositioned this way before the coverage argument
itself is void.

## 5. A citation error this document corrects

The superseded #56 draft cited **"§46.5 §1.4"** as the no-substitution rule and  [CITATION-QUOTE]
offered an exception to it as Option C. **No such clause exists** — §46.5 has no
numbered sub-clauses. The rule is §46.3, and it **forbids** what the phantom
citation was offered to permit. Recorded in `MILESTONE_LEDGER.md` addendum 33;
a standing guard now fails the suite on that class of reference.

## 6. What Engineering recommends, and what it does not

**Recommended: B now, A alongside it.** B is cheap, removes a real
architectural blocker, and takes no position on whether the gate should open. A
costs only time.

**Not recommended, but legitimate: C.** It is the operator's to weigh — the
question is whether a Stage-1 gate that cannot close for want of market
conditions is a gate working correctly or a gate mis-specified. Engineering has
no standing to answer that.

**Explicitly not offered:** any route that records E2-3 or E2-4 as passing.
Neither passes on the evidence available.

---

## Ratification

    Ruled by:            ______________________________
    Date:                ______________________________
    Disposition:         ☐ A — wait
                         ☐ B — rule the registry question, then wait
                         ☐ C — amend §46.3
                         ☐ B + A together
                         ☐ Other: ______________________________
    Conditions (if any): ______________________________
    Ledger entry:        ______________________________

**☐ AWAITING RULING — nothing in this document is in force.**
