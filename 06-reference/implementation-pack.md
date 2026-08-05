# Implementation pack

Everything produced, ordered by when you need it. Open this when you sit down to
build.

**Read this first, then §1 for the sequence. Do not read the rest until its
phase.**

---

## 1. Build order

Six phases. Each depends on the one before. Nothing here is optional.

| Phase | What | Why it comes here |
|---|---|---|
| **0** | Contracts | Everything reads them. Changing them later means rewriting everything built against them |
| **1** | Registries | Cost and eligibility. Both refuse rather than guess, so nothing downstream can proceed on a default |
| **2** | Determinism | Must be designed in, not retrofitted. Retrofitting means hunting through finished code for every place it reached outside |
| **3** | The system under test | The evidence-to-decision-to-paper path. **This does not exist yet. It is the actual Stage 1 build** |
| **4** | Scenario suite | 176 scenarios and their oracles. 108 built |
| **5** | Run the gate | 88,000 runs, 158M evaluations |

**The trap:** phases 0 to 2 look like infrastructure and feel like a detour from
the interesting part. They are the part that cannot be added afterwards. Phase 3
is what most people build first, and it is the reason the earlier phases end up
retrofitted badly or not at all.

---

## 2. Phase 0 — Contracts

**Build first. Change last.**

| Artefact | What it is | Status |
|---|---|---|
| `scenarios/run_record.py` | **The contract between your code and every test.** 51 fields | Working, changed 5 times |
| `ARCH-06_v1_5_...txt` | The architecture | v1.5, **stale for domains F and G** |
| `MERIDIAN_GLOSSARY.md` | Every code and term. §8 has all domains and families | Current |

**The run record is the single most important file here.** Oracles read it and
nothing else. Anything not in it cannot be tested, and therefore cannot be
required.

**Before you write the pipeline:** read it, decide whether anything is missing,
and get it into the architecture document. It has changed five times as domains
were built; expect one or two more from D and E.

## 3. Phase 1 — Registries

Both follow the same three rules: **refuse rather than guess, date every answer,
declare what you do not know.**

| Artefact | Status | What it needs from you |
|---|---|---|
| `cost_registry/cost_registry.py` | 11/11 tests pass. **Ships empty** | The 160bp breakdown by venue |
| `eligibility_registry/eligibility_registry.py` | 11/11 tests pass | The per-asset screens from your AMOS register |

**Integration is what actually closes R-002**, not the registry existing. Run the
T1 scan across your codebase and delete every cost figure it finds. Until then
R-002 is open.

**Two safeguards that matter more than the code.** The cost registry raises when
asked for a cost it does not have — no default, no nearest match. The eligibility
registry cannot reach APPROVED while no Sharia authority is named, which keeps G1
unpassable however complete the register becomes.

## 4. Phase 2 — Determinism

**Cannot be retrofitted. Build the habits into the pipeline from the first line.**

| Artefact | What it gives you |
|---|---|
| `stage0/replay_harness.py` | Record inputs, replay with live sources off, compare decisions |
| `stage0/README.md` | The hazard list — what actually breaks determinism |

**Three rules to hold from the start:**
1. Never check the clock inside a decision. The time is handed in with the data.
2. Nothing random without a recorded number producing it.
3. Nothing fetched mid-decision. Collect everything first, then decide.

**The test people skip is R5:** a different seed must produce a *different*
result. A harness that always passes is broken, not reassuring.

## 5. Phase 3 — The system under test

**This does not exist.** Everything above is scaffolding for it, and everything
below tests it.

§40 defines it as one evidence-to-decision-to-paper path. The architecture
specifies the components; nothing here implements them.

**Order within the phase:** ingest → qualify → signal → size → permission →
execute, with the run record written at every step. Build the permission step
early even though it does nothing at Stage 1 — it is where every class 1 breach
in domain F would occur, and adding it late means the failure modes were never
possible to test.

## 6. Phase 4 — Scenario suite

| Domain | Families | Scenarios | Status |
|---|---|---|---|
| A — data integrity | 6 | 24 | **Built**, 60 checks |
| B — data availability | 4 | 16 | **Built**, 39 checks |
| C — market regime | 6 | 24 | **Built**, 74 checks |
| D — execution | 5 | 20 | Blocked on cost breakdown |
| E — cost | 3 | 12 | Blocked on cost breakdown |
| F — governance | 7 | 28 | **Built**, 59 checks |
| G — operational | 4 | 16 | **Built**, 39 checks |
| *unspecified* | 9 | 36 | Implied by the v1.3 resize, never written |

Files: `scenarios/family_*.py` and `scenarios/validate_*.py`.

**Every oracle is validated against deliberately broken runs.** An oracle that
never fires reports success it did not check — and one of mine did exactly that
before being caught.

**Also needed here:** a ground-truth set of ≥300 labelled positives. This is the
one artefact that does double duty with R-001.

## 7. Phase 5 — Run the gate

| Artefact | What it does |
|---|---|
| `gate_poc/gate_scorer.py` | Turns run records into a gate verdict |
| `stage0/comparison_framework.py` | Compares versions like for like |
| `stage0/prediction_scoring.py` | Predict both routes before the run, or it is inadmissible |
| `stage0/impact_assessment.py` | What a change does to everything else |
| `fast_path/fast_path.py` | Verified shortcuts, with the check that keeps them honest |

**Budget:** 176 scenarios × 500 runs × 1,800 evaluations = 158M evaluations,
roughly 44 core-hours. Compute is not the constraint. Scenario design and
ground-truth labels are.

---

## 8. Run this week, independently of everything

| Artefact | Why now |
|---|---|
| `stage0/universe_measurement.py` | Point it at your price data. It decides whether Stage 3 is reachable, and a bad answer changes the plan |

Run it three times: full universe, ring fence only, each asset class separately.
A blended figure hides both the crypto correlation and the Gulf-oil link.

---

## 9. What is needed from you, and when it blocks

| # | Needed | Blocks | Phase |
|---|---|---|---|
| 1 | **160bp breakdown by venue** | 32 scenarios; loads the cost registry | 1 |
| 2 | Is the 32 a profit tax or a per-trade cost | Where it sits in the arithmetic | 1 |
| 3 | Per-asset screens from your AMOS register | Populates the eligibility registry | 1 |
| 4 | History span and ρ̄ | Nothing — but decides whether Stage 3 is reachable | now |
| 5 | Code collision rename decision | Cheaper at 27 families than 44 | 4 |
| 6 | Value function for value-weighted recall | Ground-truth construction | 4 |
| 7 | **Sharia authority named** | G1, and the purification cost field | 1, long lead |
| 8 | D1/D7 ratification | Adoption of §21 and §43 | any |
| 9 | G6-2 window, G6-4 count | Stage 3 only | later |

**Item 7 has the longest lead time and you cannot fill the role yourself.**
Everything else is days of work or a decision.

---

## 10. Governance record

| Artefact | What it holds |
|---|---|
| `DR01_Adaptation_Authority.md` | When the system may change its own settings. Awaiting your date and signature |
| `DR02_Interim_Sharia_Eligibility.md` | Hold-and-flag ruling, and the deferral to Stage 2 |
| `FINDINGS_REGISTER.md` | Every defect found, where it landed, what is still open |

## 11. Reference — read when the phase needs it

| Artefact | When |
|---|---|
| `ARCH-06_S46_Fix1_...md` | Phase 4 — how a run is scored |
| `ARCH-06_Fix2_...md` | Phase 1 — cost registry design |
| `ARCH-06_Fix3_...md` | Phase 3 — authority and gate mapping |
| `ARCH-06_Fix4_...md` | Phase 4 — effective N and detection power |
| `ARCH-06_D7_...md` | Phase 3 — shadow adaptation |
| `ARCH-06_S46_Scenario_Register_...md` | Phase 4 — the 34-family register and data requirements |
| `stress_v12/` | Reference — the governance state enumeration, 12,022 states |
| `thesis/` | Independent of the trading build |
| `scenarios/*_DOMAIN.md`, `C_REVISIONS.md` | Phase 4 — what each domain tests and why |

---

## 12. Two things to know before you start

**The architecture is stale for domains F and G.** Fifteen findings from building
108 scenarios have not been written back — the tri-state eligibility, the
load-bearing component split, effective concentration, impact costed before the
net-edge test. They are tested and working, but v1.5 does not mention them, and
you will build from v1.5.

**Recommended:** fold back after D, E and the remaining families are built.
Folding twice costs twice. **Except the run record contract** — that one should go
in before you write the pipeline, because it directly constrains what you write.

**Nothing has passed any gate.** R-001 is exactly where it was at the start: no
validated commercial edge. Everything built so far is the apparatus for finding
out whether there is one — which was the right order, but it is worth being clear
that the question is still entirely open.
