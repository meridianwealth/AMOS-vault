# AMOS vault — orientation for Claude Code

This vault is **reference and thinking**. It is not the evidence trail and it is
not the code. Read the split below before writing anything.

---

## The repo / vault split — do not blur this

| Lives in the **repo** (never duplicated here) | Lives in **this vault** |
|---|---|
| `MILESTONE_LEDGER.md` — append-only build record | ARCH-06 architecture sections |
| `STRATEGY_HISTORY.md` — pre-registration and kills | Scenario domain specs |
| `artifacts/` — evidence JSONL | Decision records and fixes |
| All Python source and tests | Findings register |
| `config/system.yaml` — canonical cost | Milestone plan, working notes |

**Why this matters here specifically.** The programme's core defect (R-002) is
a single-source-of-truth violation: two cost sources disagreeing silently.
Copying the ledger or strategy history into this vault would recreate exactly
that defect one layer up. If you need the ledger, read it from the repo. Never
write a second copy here.

**Evidence is append-only.** Nothing in the repo's `artifacts/`,
`MILESTONE_LEDGER.md` or `STRATEGY_HISTORY.md` is ever rewritten — corrected in
place if genuinely wrong, otherwise appended to.

---

## Where things are

| Folder | Contents | Reach for it when |
|---|---|---|
| `01-architecture/` | ARCH-06 v1.6, one note per section (`S01`–`S50`) | You need the governing rule for anything |
| `02-scenarios/` | The 176 scenarios by domain (A–K) | Wiring or scoring scenarios (M9, M11, M14) |
| `03-decisions/` | DR01/DR02 rulings, FIX1–FIX4, D7 | You need *why* a rule is the way it is |
| `04-findings/` | Findings register (R-001…), stress findings | Checking whether a defect is known |
| `05-build/` | Milestone plan, open items, per-milestone notes | Every build session |
| `06-reference/` | Glossary, gap analysis, Stage-0 tool docs | Terminology, or porting a Stage-0 tool |
| `07-journal/` | Dated working notes | Thinking out loud; not authoritative |

Start at `05-build/milestone-plan.md` for build work, or
`01-architecture/00-ARCH-06-index.md` for the architecture map.

---

## Governing policy

**ARCH-06 v1.6 governs. Where Apex code and the architecture disagree, the code
changes** — not the architecture. Where the architecture is silent, existing
code behaviour stands.

Architecture sections most used by the build:

- `S29` integration architecture — **one active cost source** (M1, M4)
- `S35` canonical object model — the run record (M2)
- `S12` / `S43` governance and authority, gates G0–G8 (M6)
- `S31` component catalogue — registry ownership (M4, M5)
- `S30` resilience and recovery — restart discipline (M7)
- `S46` probability and stress assessment — the Stage-1 gate itself (M14)

---

## Notes on working in this vault

- Notes are plain markdown. Wiki links `[[note-name]]` are Obsidian's format —
  use them when linking, they resolve by filename without the path.
- Architecture section notes wrap the original text in a code fence. That is
  deliberate: the source is verbatim and must not be silently reworded. Quote
  from it, don't rewrite it in place.
- If a note contradicts the repo's actual code, **the note is not automatically
  right** — several of these documents describe a target state, not the current
  one. Check the code before treating a document claim as fact. The gap
  analysis in `06-reference/` exists precisely because the packs disagreed with
  the code in places.
- `.obsidian/` holds editor settings and plugin state. Ignore it entirely.
