# Fast path — verified shortcuts

**10 of 10 conformance tests pass.**

Built from your proposal: a path of least resistance for things already verified,
so the system isn't re-doing expensive work it has already done.

---

## Why it matters

Running the full Sharia screen on every evaluation across a full test suite is
about **2,200 hours of computing time**.

Verifying each asset once a quarter and reusing that result gives the **identical
answer** for roughly **528,000 times less work**.

That is the case for the shortcut, and it is overwhelming.

## The one rule that keeps it safe

**A shortcut is an optimisation, never a different answer.**

The moment a shortcut can return something the full check would not, it has
stopped being a shortcut and become a second system with its own rules — and
nobody is testing that one.

Three conditions, all enforced in code:

1. **The decision to take it comes from information already recorded.** Otherwise
   a replay can't reproduce which route was taken.
2. **Taking it is written down.** A decision whose route is unknown can't be
   investigated afterwards.
3. **It is periodically proved identical**, not assumed identical.

## What can and cannot take a shortcut

One question decides it: **does this change on a schedule, or every time the
system acts?**

**Changes on a schedule — verify once, reuse until it expires:**

| | Valid for |
|---|---|
| Sharia eligibility | 120 days (your four-month review) |
| Ethical and sanctions status | 30 days (your light-touch review) |
| Instrument identity | 365 days |
| Venue route approval | 365 days |
| Contract approval | 365 days |
| Universe membership | 30 days |

**Changes every time the system acts — checked always, no exceptions:**

| | Why |
|---|---|
| Available quantity | Changes the moment a fill lands |
| Eligible cash | Changes on every trade |
| Current exposure | Changes with every position |
| Risk limit headroom | Depends on current exposure |
| Data freshness | Changes every tick |
| Kill switch state | Changes without warning |
| Authority envelope | Can be revoked at any moment |
| Possession state | Changes through the order lifecycle |

Attempting to cache anything in the second list **raises an error**. It is not a
setting.

## The check that keeps the shortcut honest

A small random sample of shortcut-eligible decisions is run **both ways** and
compared. If the cached answer and the fresh answer ever differ, **the shortcut
is switched off for that check** until someone looks at it.

That is the difference between a shortcut and an assumption.

The sampling is seeded, so a replay takes exactly the same routes — the shortcut
doesn't break repeatability.

## How this fits your funnel

Your universe architecture is already this idea:

| Layer | Size | Checks |
|---|---|---|
| Discovery | 300–500 | none |
| Prequalified | ~100 | standing, cached |
| Mid-focus | 30–50 | standing, cached |
| Hyper-focus | 10–20 | mixed |
| Ring fence | 5–15 | **live, every time** |

Expensive checks run on small sets; cheap checks run on large ones. The shortcut
is what makes the wide layers affordable at all.

**But the narrowing is not itself a shortcut.** An asset reaching the ring fence
gets every live check on every decision, however many layers it passed to get
there.

**Passing the funnel earns cheaper standing checks. It never earns fewer live
ones.**
