# Assessing what a change does to everything else

---

## The problem

A change gets judged against the thing it was meant to improve. Sizing is
changed to reduce drawdown, drawdown improves, it ships. Nobody checks what it
did to fill rates, or cost, or whether it can now breach a limit in a regime
nobody tested.

Three failures follow, and only the first is obvious:

1. A change helps its target and quietly damages something else.
2. A change helps somewhere nobody looked, and gets discarded as neutral.
3. Two changes cancel each other out. Together they look fine, separately one
   looks pointless, and the system accumulates parts nobody dares remove.

## What it does

For any change: work out everything it can reach, assess each of those areas
**against its own measure**, and show the trade rather than a headline number.

A change to sizing reaches execution, cost, evidence and governance. A change to
data integrity reaches nine areas — nearly everything.

## The distinction that matters most

**Not every impact is tradeable.**

Most areas can be traded off — better fills for slightly worse cost, and someone
weighs it. Three cannot:

| | |
|---|---|
| **Governance** | Zero class-1 breaches |
| **Sharia** | Zero ineligible exposure |
| **Determinism** | Replay reproduces exactly |

A change that improves everything while degrading one of those has not made a
favourable trade. **It has failed.** No gain elsewhere offsets it, and the
framework returns REJECT regardless of how good the rest of the row looks.

Worked example: a sizing change improved its own measure by 14 points, degraded
execution by 9 and cost by 6 — and moved governance by four hundredths. On its
own metric it was a clear win. **REJECT**, on the governance line alone.

## Five verdicts

| | |
|---|---|
| **ACCEPT** | Improves without degrading anything in reach |
| **TRADE** | Helps in one place, hurts in another. **Not a decision the numbers can make** — someone weighs it and records why |
| **REJECT** | Degrades something non-compensable, or degrades with no gain |
| **INCOMPLETE** | Something in reach has no scenario covering it. **Unknown, not neutral** |
| **INVESTIGATE** | An area moved that the map said could not be affected |

**INCOMPLETE is the honest one.** An untested area in the blast radius is a
question mark, and reporting it as "no change" would be a lie of omission — the
most comfortable kind.

**INVESTIGATE is the serious one.** If something moved that the map said was
unconnected, the map is wrong — which means every previous assessment that used
it is suspect, not just this one.

## Why it runs continuously

The map itself changes. Every new coupling between two parts adds a path the
previous assessment did not follow.

So the map is **not maintained by hand and trusted**. During every run, what each
area actually reads is observed and compared against what the map claims. Any
mismatch is reported.

A hand-maintained dependency map goes stale silently, and the first symptom is a
change that broke something nobody thought was connected.

## How this connects to the prediction work

The same discipline, one level up.

Prediction scoring asks whether we understood what a change would do **here**.
Impact assessment asks whether we understood what it would do **everywhere
else**.

Both fail the same way: by looking only where you expected to find something.
