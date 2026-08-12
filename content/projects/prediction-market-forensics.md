---
title: "Prediction Market Microstructure — On-Chain Execution Forensics"
weight: 15
period: "2026 — present"
status: "Active"
summary: "On-chain CLOB venues expose every fill a participant has ever made. Reconstructing that history exactly turns out to be the easy part; knowing what it can and cannot tell you is the research."
---

On-chain prediction markets have a property no centralised venue has: the
complete execution history of every participant is public and permanent. Fills,
sizes, prices, settlement and redemption are all recoverable from the chain.

That makes them an unusually clean laboratory for execution research — and an
unusually good place to learn how far reconstruction can actually be pushed
before it stops being evidence.

## The reconstruction pipeline

Reconstructing a participant's complete activity requires joining five
independent sources, each incomplete on its own:

| Source | Provides |
|---|---|
| Public activity feed | trade rows, timestamps, condition identifiers |
| CLOB event stream | order lifecycle, maker/taker classification |
| Order-book depth | best bid/offer and depth at the moment of each fill |
| On-chain receipts | transfers, settlement, redemption, cash reconciliation |
| Decoded calldata | signed order parameters, EIP-712 hashes, original size |

Each fill is then reconciled across all five, so that no economic event is
inferred where it can be observed directly.

## Evidence tiering

Not all reconstructed facts have the same standing, and treating them as if they
do is the single most common failure in this kind of work. Every item is
classified before it is used:

```
LEVEL A   direct evidence
          on-chain receipts, decoded calldata with matching EIP-712
          hashes, verified cash identities

LEVEL B   strong causal reconstruction
          book state immediately before a fill, economic role of a fill
          given current inventory, temporal sequencing

LEVEL C   proxy or conditioned inference
          queue proxies, placement candidates inferred from level jumps,
          cancellation candidates

LEVEL D   must not be used as ground truth
          capped API exports, contaminated joins, any forward-looking
          feature, the observed participant's own actions as a trigger
```

Level C figures are useful as prior ranges for simulation. They are not
discovered policy, and the distinction matters more than it sounds.

## Finding I — the limit of on-chain forensics

Public data reconstructs **what happened after a fill** with near-perfect
fidelity. Receipt completeness in the working corpus is 5,428 of 5,428, with
zero receipt errors and no activity row lacking its corresponding on-chain fill
event.

What it does not expose, at all:

- orders submitted but never filled
- true quote / no-quote snapshots
- probative submit and acceptance timestamps
- individual queue position
- cancellations that never produced a fill
- complete order lifetime
- the quantity actually authorised to fill, as opposed to signed capacity
- the trigger that selected a passive or an aggressive route

The consequence is structural, not incidental. On-chain data identifies the
**economic role** of every action taken. It cannot identify the **decision
function** that produced them, because the decisions that produced no fill leave
no trace.

Anyone claiming to have recovered another participant's policy from public data
alone has recovered a subset conditioned on execution — which is exactly the
subset that is not representative.

## Finding II — aggregate agreement is not validation

This is the result I would keep if I could keep only one.

A simulation reproduced the observed activity to within a few per cent on every
aggregate anyone would normally check:

| Metric | Simulation / observed |
|---|---:|
| Order count | 0.962 |
| Quantity | 0.961 |
| Cost | 0.979 |
| Paired quantity | 0.968 |
| Residual quantity | 1.006 |

Every ratio between 0.96 and 1.01. On this evidence the model looks correct.

At window level it was not:

```
PnL correlation ................. 0.915
PnL WMAPE ....................... 0.385
Sign agreement .................. 87.2%
Overfill correlation ............ 0.348
Overfill WMAPE .................. 1.034
Windows with material error ..... 97
```

Decomposing the error explains how both things are true at once: two large
component errors of opposite sign partially cancelled, leaving a plausible
total. The simulator was matching totals while getting the causal path and the
per-window state wrong.

**Aggregate ratios near unity are consistent with a model that is wrong in every
individual case.** Validation has to run at window and state level, on
economically meaningful quantities, or it validates nothing. None of the seven
days in the holdout passed the gates once it did.

## Anti-leakage protocol

The rules the research operates under, adopted after the failure above:

1. No observed participant's event, timestamp, route or fill may act as a trigger.
2. No observed executed quantity may be used as ex-ante capacity.
3. No forward-looking label may appear among the features.
4. Training, validation and diagnostic sets fully separated; no retuning on the diagnostic set.
5. Every book event processed, not only windows where something happened.
6. Replay, shadow and live must run the same economic engine.

Rule 5 is the one most often skipped, and skipping it silently conditions the
whole study on outcomes.

## Holdouts

Validation splits by asset, by time-of-day session, by volatility and liquidity
regime, and across at least three consecutive activity regimes — with a blind
diagnostic set that is never used for tuning.

---

*Strategy logic, activation rules, sizing, parameters, venue configuration and
the identity of any observed participant are intentionally omitted. The
methodology and its failure modes are the publishable part; the policy is not.*
