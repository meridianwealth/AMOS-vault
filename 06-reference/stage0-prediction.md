# Predicting both routes — replay as a tool, not a ritual

---

## What changed

Replay on its own asks: **did it do the same thing twice?**

That is worth having and it is not understanding. A system can be perfectly
reproducible and entirely opaque.

Your version asks: **did it do what we said it would?**

Before every run, two things get written down:

- **Our route** — what we expect our own system to decide
- **Their route** — what we expect the market to do in response

Both are scored afterwards. The pair is far more informative than either alone.

## The rule that stops it becoming a ritual

**A replay result is not admissible unless a prediction was registered before
the run.**

Running a replay, seeing a match and stopping tests nothing — no claim was at
risk before it started. The framework refuses three ways of dodging this:

| | Why it is refused |
|---|---|
| No prediction registered | Nothing was at risk |
| Prediction too vague | Cannot be wrong, so cannot be right |
| Prediction written after the run | Written knowing the answer |

**A matching comparison is the beginning of the question, not the end of it.**

## Why predicting both sides matters

Where the two accuracies disagree is where the uncertainty actually lives.

| | Meaning |
|---|---|
| **Both predicted well** | The rarest state, and the only one where a result at size can be trusted. Check the prediction was not trivially easy before believing it |
| **Ours yes, theirs no** | We understand our system, not the market's response. **The normal healthy state early on.** Model risk is external — it sits in the impact and fill assumptions, not the logic. Fix by measuring realised fills, not by changing the strategy |
| **Theirs yes, ours no** | Treat with suspicion — usually the market prediction was trivial rather than skilful. If it holds up, the system is doing something its designer did not expect, which is the more urgent problem |
| **Neither** | Nothing built on this run is trustworthy. The next step is not a better strategy, it is a simpler system that can be predicted at all |

The second row is the one you should expect to sit in for a long time, and it
points at the right fix. Without splitting the two predictions, that diagnosis is
unavailable — a bad overall result looks the same whether the logic or the
market model is wrong.

## Two traps the scoring catches

**Aggregate right, sequence wrong.** In the worked example, one run predicted the
totals perfectly — two buys, two holds — while getting **every single decision in
the wrong order**. Aggregate agreement alone is weak evidence and easy to reach
by accident. Both are scored separately and the gap is flagged.

**Optimistic counterparty models.** In one run the realised market impact was
35bp against a predicted 10bp. Error in that direction costs money, so it is
called out explicitly rather than averaged into a single accuracy figure.

## How it fits §25

This is the predict-react-learn contract applied to the testing rather than only
to the trading. Every action already carries a prediction that gets scored. So
should every test run — and for the same reason.

## Order of operations

1. Write down what you expect. Ours and theirs. Specific enough to be wrong.
2. Run it.
3. **Score the prediction first.** Where were we wrong, and on which side?
4. Only then compare variants.

Step 3 is the one that gets skipped.
