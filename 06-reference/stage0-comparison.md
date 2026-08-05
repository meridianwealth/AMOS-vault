# Comparing one version against another

Four problems, four answers.

---

## 1. One recording is one moment

You are right that a single replay tests one regime, one asset class, one
period. Proving consistency there proves consistency there and nowhere else.

**The answer is a matrix of recordings, tagged by regime, asset class and
period — and the useful output is what it does NOT cover.**

Run against a small example set, the gaps came out as: no liquidity-stress
recording for any asset class, no bull or bear recording for the Gulf names, no
trend recordings for crypto.

Those gaps are the real finding. A suite tells you what it tested; the gap list
tells you what you are still guessing about.

## 2. Like for like

**Both versions must run the same recordings, in the same order.** Anything else
compares the recordings rather than the change.

The framework refuses a comparison where the fixture sets differ, and says why.
Order counts too — anything carried between runs makes order part of the test.

## 3. Which to run first

**Highest impact first, then broaden.** Three signals, in priority order:

1. **Does this recording reach the thing that changed?** If not it cannot detect
   the change, and running it first wastes the run.
2. **Has it shown a difference before?** A recording that has never once
   discriminated is unlikely to start.
3. **How many decisions does it contain?** More decisions, more chance to
   diverge.

Run the top two or three. No difference there and the rest are unlikely to show
one — stop, and **record that you stopped early**, so nobody later mistakes a
partial run for a full one.

A difference in the top few and you run everything, because now you are
characterising the difference rather than looking for it.

## 4. What an identical result actually means — your sharpest point

You said two runs should not be the same, and that there has to be some
difference even if marginal. That is right, and it needs one distinction to be
usable.

**Identical results mean one of three things, and only one is good news:**

| | What happened | What it is worth |
|---|---|---|
| **Change ran, output identical** | The change genuinely altered nothing here | Real evidence — and a fair question about why the change was made |
| **Change never ran** | The recording does not reach that code, or the change did not take effect | **Evidence of nothing.** The most dangerous result, because it looks like the first one |
| **Effect below resolution** | Something moved, too small to see | Needs a finer measure, not a broader suite |

**The framework records which code paths each run actually exercised**, so the
first two can be told apart. Without that, an untested change and a neutral
change are indistinguishable — and the untested one is the one that bites.

**When results do differ**, the framework locates the first differing decision
and lists the inputs that caused it. A difference you cannot explain is not yet
a finding.

And: **a difference is not an improvement.** Establish why before deciding
whether the new behaviour is better.

---

## Who is on the other side — the game-theory point

This changes the harness materially.

**A recording assumes the market did not notice you.** That is true at small size
and false at large size, and it is false at exactly the moment it matters most.

Every recording now carries who was on the other side:

| Mode | What it assumes | When it holds |
|---|---|---|
| **Indifferent** | You changed nothing. Recording valid as taped | Position size below roughly 1% of typical volume |
| **Reactive** | Your orders moved the price | Requires a deterministic impact model — you are now testing that model too |
| **Adversarial** | Your flow was visible and anticipated. Worst plausible fills | A floor, not a forecast |
| **Unknown** | Not established | **No conclusion about behaviour at size may be drawn** |

The matrix reports which regime and asset-class pairs have only ever been tested
against an indifferent market. Those results say nothing about trading at size,
and they are the ones most likely to be quoted as though they did.

At current ring-fence size, indifferent is genuinely the right assumption for US
large caps and BTC/ETH. It is not the right assumption for the Gulf names or the
minor crypto assets, and it stops being right for anything as capital grows.

---

## Knowledge and wisdom

You raised having sufficient knowledge but needing the wisdom to apply it. In
this system the wisdom layer is concrete: it is **the set of measures that tell
you the limits of your own knowledge.**

| Measure | What it stops you doing |
|---|---|
| Detection power | Treating a blind test's negative result as a negative result |
| Effective breadth | Believing ten positions are ten bets |
| Reason for uncertainty | Acting on "I don't know" without knowing why |
| Coverage of the changed path | Reading "identical" as "no effect" when the code never ran |
| Counterparty mode | Quoting a small-size result at large size |
| Provisional markers | Forgetting which numbers were measured and which were placeholders |

Every one of them exists to prevent a true statement being used to support a
conclusion it does not carry. That is the whole of the wisdom layer, and it is
why each of them keeps reappearing in different guises.
