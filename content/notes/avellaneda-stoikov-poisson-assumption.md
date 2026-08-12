---
title: "The Poisson assumption underneath Avellaneda–Stoikov"
date: 2025-07-18
summary: "Working through the optimal market-making spread, and the one assumption in it that can be falsified with a single statistic. Notes from current reading, not a result."
tags: ["market making", "avellaneda-stoikov", "point processes"]
---

I have been working through Avellaneda–Stoikov properly rather than using it as
a black box, and the exercise keeps returning to a single line in the setup. This
note is where I am with it. It is not a study with an answer.

## What the model says

Three equations. Mid-price is arithmetic Brownian motion:

```
dS = σ dW
```

The market maker quotes a bid at `S − δᵇ` and an ask at `S + δᵃ`. Orders arrive
at those quotes as a **Poisson process** whose intensity decays exponentially
with distance from the mid:

```
λ(δ) = A · exp(−k δ)
```

Maximising exponential utility over terminal wealth gives two results. First the
reservation price — the price at which the maker is indifferent to holding
inventory `q`:

```
r(s, q, t) = s − q γ σ² (T − t)
```

Inventory does not widen the quoted spread; it **shifts the centre**. Long
inventory pushes the reservation price down, both quotes move down, and the
maker becomes more willing to sell. That is the inventory skew, and it is the
part of the model I find most useful and least often implemented.

Second, the optimal total spread:

```
δᵃ + δᵇ  =  γ σ² (T − t)  +  (2/γ) · ln(1 + γ/k)
```

Two terms doing two different jobs:

| Term | Driven by | Compensates for |
|---|---|---|
| `γ σ² (T − t)` | risk aversion, volatility, time remaining | holding inventory |
| `(2/γ) ln(1 + γ/k)` | the arrival model | being picked off |

The whole second term depends on `k` alone — the decay parameter of the arrival
intensity. Everything the spread charges for adverse selection is inherited from
the arrival model.

## The assumption underneath

`λ(δ) = A exp(−kδ)` is a Poisson intensity. That carries a property which makes
it unusually easy to falsify: over a fixed window, the variance of the event
count equals its mean. The index of dispersion, or Fano factor:

```
D = Var[N(Δ)] / E[N(Δ)]
```

```
D = 1   Poisson
D < 1   under-dispersed, more regular than random
D > 1   over-dispersed, clustered
```

This is what interests me. Almost every empirical description of order flow —
and everything I have seen looking at book data directly — points the same way:
arrivals cluster. A trade makes the next trade more likely, cancellations
cascade, information arrives in bursts. That is self-excitation, and it inflates
`D` above one.

If that holds, the second term of the spread is estimated under a model that
does not describe the process generating the fills.

## Why the direction of the error matters

Assuming this is right, the failure is not symmetric, which is what makes it
worth chasing rather than noting and moving on.

**Inventory should accumulate faster than the model expects.** Under Poisson, a
long run of same-side fills is improbable. Under clustered arrivals it is
ordinary. The inventory path would have heavier tails than the one the
optimisation was solved for.

**The spread should be systematically too tight.** A `k` fitted under a Poisson
assumption absorbs the clustering into an average, producing a spread calibrated
for a world where fills arrive independently.

**Adverse selection should concentrate where the model is least accurate.**
Bursts of same-side flow are the ones most likely to be informed. The model
treats them as coincidence.

All three consequences push the same way — toward quoting too tight exactly when
it is most expensive to do so. That asymmetry is the reason I want to measure
`D` rather than assume it.

## Where I am taking this

The natural repair is a self-exciting intensity. A Hawkes process makes the
intensity depend on the history of the process itself:

```
λ(t) = μ + Σ  α · exp(−β (t − tᵢ))
          tᵢ<t
```

Each event lifts the intensity by `α`, and the excitation decays at rate `β`.
The branching ratio `α/β` measures how much of the flow is endogenous — order
flow reacting to order flow rather than to information.

The next step is the measurement: computing `D` across a range of window lengths
on recorded book data, and comparing the inter-arrival distribution against the
exponential that Poisson implies. It is a cheap test and I have not run it yet
in a form I would publish.

## What survives regardless

None of this makes the model useless, and I want to be careful not to overstate
what is at stake. The reservation-price result — inventory shifts the centre
rather than widening the spread — does not depend on the arrival model at all.
It is the spread formula that inherits the assumption, and only the second of
its two terms.

That distinction seems to me the useful thing to hold onto: the model has a part
that is structural and a part that is empirical, and they should not be trusted
to the same degree.

---

## Notation

Every symbol used above, what it is, and where the number comes from.

### Price process

```
dS = σ dW
```

| Symbol | Meaning | How it is obtained |
|---|---|---|
| `S`, `s` | mid-price | observed: `(best bid + best ask) / 2` |
| `dW` | increment of standard Brownian motion | not estimated — it is the noise driver of the model |
| `σ` | volatility of the mid-price, per unit time | realised volatility of mid returns over the relevant horizon; must be expressed in the same time unit as `T − t` |

### Arrival intensity

```
λ(δ) = A · exp(−k δ)
```

| Symbol | Meaning | How it is obtained |
|---|---|---|
| `δ` | distance of a quote from the mid | control variable — what you choose |
| `δᵃ`, `δᵇ` | that distance on the ask and bid side | control variables |
| `λ(δ)` | fill arrival rate at distance `δ`, events per unit time | count fills received while quoting at `δ`, divide by time actually spent quoting there |
| `A` | baseline intensity at `δ = 0` | intercept of the fit below |
| `k` | rate at which intensity decays with distance | slope of the fit below |

Taking logs makes the estimation a straight line:

```
ln λ(δ) = ln A − k δ
```

Regress `ln λ̂(δ)` on `δ` across quote distances. The intercept gives `ln A`,
the negated slope gives `k`. The quality of that fit is itself diagnostic: a
poor one is the first sign the exponential form does not hold.

### Reservation price and spread

```
r(s, q, t)  =  s − q γ σ² (T − t)

δᵃ + δᵇ     =  γ σ² (T − t)  +  (2/γ) · ln(1 + γ/k)
```

| Symbol | Meaning | How it is obtained |
|---|---|---|
| `r` | price at which the maker is indifferent to holding inventory | computed from the formula |
| `q` | signed inventory | read from your own position; positive long, negative short |
| `γ` | risk-aversion coefficient of the exponential utility | **chosen, not estimated** — see below |
| `T` | end of the trading horizon | set by the problem: session close, market expiry |
| `t` | current time | clock |
| `T − t` | time remaining | the term that makes the skew decay as expiry approaches |

`γ` is the awkward one. It has no empirical counterpart: it encodes how much you
dislike inventory risk, and it appears in both terms of the spread. Everything
else in the model can be measured; this one is a preference you assert. Any
implementation is really a family of strategies indexed by `γ`, and that is
worth being explicit about rather than tuning it until the backtest looks good.

### Index of dispersion

```
D = Var[N(Δ)] / E[N(Δ)]
```

| Symbol | Meaning | How it is obtained |
|---|---|---|
| `Δ` | length of the counting window | chosen; the test should be repeated across a range of `Δ` |
| `N(Δ)` | number of events in one window of length `Δ` | partition the record into non-overlapping windows of length `Δ` and count |
| `E[N(Δ)]` | mean count across windows | sample mean of the `N_i` |
| `Var[N(Δ)]` | variance of the count across windows | sample variance of the `N_i` |
| `D` | index of dispersion, or Fano factor | the ratio of the two |

`D = 1` is the Poisson signature. The dependence of `D` on `Δ` carries
information of its own: clustering that appears at short windows and washes out
at long ones points to a short excitation timescale.

### Hawkes intensity

```
λ(t) = μ + Σ  α · exp(−β (t − tᵢ))
          tᵢ<t
```

| Symbol | Meaning | How it is obtained |
|---|---|---|
| `μ` | baseline exogenous intensity | estimated jointly, below |
| `α` | jump in intensity caused by each event | estimated jointly, below |
| `β` | rate at which that excitation decays | estimated jointly, below |
| `tᵢ` | timestamps of past events | observed |
| `α/β` | branching ratio | derived; the share of events that are endogenous |

`μ`, `α` and `β` are estimated together by maximum likelihood on

```
ln L  =  Σ ln λ(tᵢ)  −  ∫ λ(t) dt
```

Stationarity requires `α/β < 1`. A branching ratio approaching one means almost
all activity is order flow reacting to order flow rather than to information —
and the closer it sits to one, the further the process is from anything a
Poisson model can represent.

---

**References.** Avellaneda & Stoikov (2008), *High-frequency trading in a limit
order book*, Quantitative Finance 8(3). Hawkes (1971), *Spectra of some
self-exciting and mutually exciting point processes*, Biometrika 58(1).
