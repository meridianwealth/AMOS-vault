# Stage 0 — the two items that don't wait on anyone

---

# 1. Replay harness

**What it is.** Proof the system gives the same answer twice: same inputs, same
seed, byte-identical decisions.

## Why it comes first

Every scenario in the suite assumes it. Class 2 in the failure taxonomy is
literally "identical inputs produce differing outputs". Without replay:

- **A failed run cannot be investigated.** You see a bad decision, re-run it, and
  get a different bad decision. The cause is never isolated.
- **No change can be attributed.** Did the new sizing rule help, or did the noise
  move? Unanswerable — and you will answer it anyway, wrongly.
- **A backtest is a story, not a measurement.**

§41 makes deterministic replay a Stage 0 exit condition.

## The three parts

**Capture** — record every input crossing the boundary. Market data, config,
*clock reads*, random draws. The clock is an input.

**Replay** — feed those inputs back with every live source disabled.

**Compare** — hash the **decision sequence**, not the final P&L. Two runs can
reach the same P&L by different routes; comparing outcomes hides the divergence
that comparing decisions exposes.

## What actually breaks it

| Hazard | Why |
|---|---|
| `datetime.now()` in a decision path | The clock is an uncaptured input |
| Unseeded random draws | Including library defaults you didn't know were random |
| Iterating a **set** | Dicts are ordered in Python; sets are not |
| `PYTHONHASHSEED` unset | String hashing varies per process, changing set order and any tie-break downstream |
| Float summation order | `a+b+c` is not always `(a+b)+c`. Parallel reductions and dict iteration both reorder |
| Database read with no `ORDER BY` | Usually returns the same order. Until it doesn't |
| Any live API call during replay | If a source can answer during replay, replay isn't isolated |
| Threads writing shared state | Interleaving varies with identical inputs |
| Locale/timezone parsing | A date read day-month here, month-day there |

## Acceptance tests for CI

| | |
|---|---|
| R1 | Twice in one process → identical digest |
| R2 | Twice in **separate processes** → identical. Catches hash randomisation |
| R3 | Replayed a week later → identical. Catches wall-clock dependence |
| R4 | Replay with the network disabled → completes. Proves isolation |
| R5 | Different seed → **different** digest. A harness that always matches tests nothing |
| R6 | One input byte altered → divergence detected at the right index |
| R7 | Replay consuming a different number of inputs → detected |

**R5 is the one people skip.** A replay harness that always passes is usually
broken, not reassuring.

Two guards are built in: replaying with a different seed is refused, and
replaying after a config change is refused — a divergence across changed config
proves nothing.

---

# 2. Universe measurement

**What it answers.** One question: **is Stage 3 reachable on evidence?**

## The arithmetic

```
years = ( t_critical / (single_stream_Sharpe * sqrt(effective_breadth)) )^2

effective_breadth = n / (1 + (n-1) * rho_bar)   ->  ceiling of 1/rho_bar
```

Sharpe you can't know yet. **Breadth you can measure today**, from data you
already have — and it enters as a square root, so it moves the answer more than
almost anything else you control.

The ceiling is the point. At ρ̄ = 0.8, **no number of instruments** gets you past
1.25 effective. Adding names to a correlated universe buys nothing.

## Worked example, on synthetic data

12 instruments, 8 years, ρ̄ = 0.46:

```
EFFECTIVE BREADTH  : 1.99   (from 12 nominal)
ceiling at this rho: 2.19   (any number of instruments)

  Sharpe   portfolio Sharpe   years
    0.20               0.28    34.0
    0.30               0.42    15.1
    0.50               0.71     5.4
    0.80               1.13     2.1
```

Twelve instruments behaving as two. At a realistic Sharpe of 0.3 that's fifteen
years of evidence.

## What to run it on

Your adjusted closes, dates by instruments. Then run it **three times**:

1. **The full prequalified universe** — the best case for breadth
2. **The ring fence only** — what you'll actually hold
3. **By class separately** — equities, crypto, Gulf. Crypto internally is
   typically 0.7–0.9; Gulf tracks oil. The blended figure hides both.

## The measure to keep in the live system

**The volatility ratio** — portfolio volatility over the sum of individual
volatilities. One number, no correlation matrix, computable every tick. Floor is
1/√n; 1.00 means one position wearing n names. It's what C2-3 now tests against.

## The trap

**ρ̄ is not stable. It rises in stress — exactly when breadth matters most.**

`stressed_correlation()` measures it in your worst drawdown window and compares
against the full sample. Size on the full-sample number and you've sized for
conditions that don't hold when it counts.

Report the stressed figure alongside the full-sample one, always.
