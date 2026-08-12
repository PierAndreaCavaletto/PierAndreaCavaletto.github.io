---
title: "The fill you win is the one nobody faster wanted"
date: 2025-12-18
summary: "On major venues the constraint is not finding an edge. It is that fills are allocated by speed, so the ones that reach you are selected against you — and rebates do not repair that."
tags: ["market making", "adverse selection", "market structure", "execution"]
---

There is a way of describing systematic trading that goes: find a statistical
edge, size it, execute it. It is how most material presents the problem, and on
the major centralised venues it is close to useless, because it treats execution
as a cost to be subtracted at the end rather than as the thing that determines
whether the edge exists at all.

The constraint is not finding a signal. Signals are abundant, and most of them
are real in the sense that they would have made money if executed at the mid
price with no queue and no fees. The constraint is that on a crowded venue you
do not get to choose which of your intended trades actually happen. That choice
is made for you, by a mechanism that selects against you.

## What you are actually competing against

The participants who set the best bid and offer on a major venue are not
generic. They are firms with colocated hardware inside the exchange's data
centre, kernel-bypass networking, FPGA or hand-tuned C++ order paths, direct
feeds rather than consolidated ones, and tick-to-trade latencies measured in
hundreds of nanoseconds to low microseconds.

That infrastructure exists because it pays for itself, and it pays for itself
through a specific mechanism, not through being generally clever. It buys the
right to be first — first to cancel a stale quote, first to take a mispriced
one, first into the queue at a new level.

None of this is a complaint about fairness. It is a description of the
production function of that particular business. The relevant question is not
whether it is fair but what it implies for anyone operating without it.

## Queue position is a latency outcome

Consider a limit order resting at the best bid. Whether it fills depends on
queue position: the exchange matches in price-time priority, so the orders ahead
of you fill first. Getting near the front of a queue requires arriving early —
which means reacting to the event that created the level faster than everyone
else who wants to be there.

So latency does not merely determine *how many* fills you get. It determines
*which* fills you get, and those are different problems. A slow participant does
not receive a uniformly sampled subset of the fills a fast participant would
receive. They receive a specific, biased subset: the ones remaining after every
faster participant has already decided they did not want them.

## Conditional on being filled

This is the part worth stating precisely, because it inverts the intuition that
a higher fill rate is good news.

Suppose you are quoting a bid. Two things can happen. Either the price is about
to move away from you, in which case your quote is fine and probably will not
fill — the flow goes elsewhere. Or the price is about to move through you, in
which case your quote is about to be wrong, and it is exactly then that the
faster participants ahead of you in the queue cancel.

Their cancellation promotes you toward the front. You fill. Then the price
continues moving in the direction that made them cancel.

The fill arrives *because* it was about to become a bad fill. Conditional on
being executed, the expected price movement against you is not zero — it is
negative, systematically, and it is negative by construction rather than by
misfortune. The population of fills that reaches a slow participant is the
population that fast participants declined.

This is what markout measures. Take the mid price at your fill, take it again
at some horizon afterwards, and compute the difference signed by your side:

```
markout(Δ) = side × ( mid(t + Δ) − fill_price(t) )
```

Run it across horizons — a hundred milliseconds, a second, ten seconds, a
minute. On a crowded venue, without the infrastructure to compete for queue
position, the curve comes out negative and gets more negative as the horizon
extends. That is not a bug in the strategy sitting on top. It is a property of
the fills themselves.

## The rebate does not save you

Maker rebates are the obvious response, and they look like they solve the
problem. The venue pays you for providing liquidity. If you are getting paid to
be there, surely the economics work?

I have run this. The answer, on the venues I looked at, was no, and the reason
is structural rather than a matter of tuning.

The rebate is a **fixed** quantity — some number of basis points, known in
advance, identical on every fill. Adverse selection is a **variable** cost,
determined by the composition of the flow that reaches you. On a crowded venue
that composition is precisely the toxic tail, for the reason above.

The accounting is then simple:

```
net edge  =  spread captured
           + maker rebate
           − taker/maker fees
           − adverse selection
           − slippage on the exit
```

The first two terms are bounded and known. The fourth is unbounded and, in the
regime described, larger. Measured over enough fills, the rebate line was
positive, the markout line was negative, and the sum was negative. Being paid to
provide liquidity did not compensate for being the venue's designated
counterparty of last resort.

That was the finding that changed how I frame the problem. The rebate is not
compensation for adverse selection — it is compensation for *inventory risk and
capital commitment*, which is a different service. If your fills are toxic, you
are being paid the wrong fee for the wrong service.

## The arithmetic is unforgiving

The other thing that becomes obvious once you measure rather than assume is how
small the surviving edge has to be measured against.

A strategy with a genuine but modest per-trade edge is competing against costs
that apply on every single trade, with certainty, regardless of whether the
prediction was right. Fees are certain. Adverse selection is close to certain in
the regime described. The edge is probabilistic.

Multiply by turnover and the asymmetry compounds: a high-frequency strategy pays
its costs at high frequency too. Many strategies that look profitable on mid
prices are not merely less profitable after costs — they change sign. The gross
result and the net result are not the same object with a haircut. They are
qualitatively different conclusions.

## Where this pushes the research

If the binding constraint on a venue is latency, and you cannot win a latency
race, then improving the signal is the wrong direction of effort. A better
forecast still gets the same selected fills.

The productive direction is to look for venues where the constraint is something
else. Concretely, markets where:

- fewer participants have colocation, or colocation is not available at all;
- the settlement or matching mechanism is not a pure speed race;
- informed flow is less systematic, because the informational edge is not
  mechanically extractable from a faster feed;
- the fee and rebate structure is different, sometimes fundamentally so;
- the market is small enough that the largest firms cannot deploy capital into
  it at a size that justifies their fixed costs.

That last point does most of the work. The firms with the best infrastructure
have enormous fixed costs to amortise, which imposes a minimum viable market
size. Below that threshold the competition is not absent, but it is not the same
competition.

This is the reasoning that moved my own work toward on-chain and
prediction-market venues rather than the major crypto exchanges. Not because the
problems there are easier — see below — but because the binding constraint is
one I can actually act on.

## What you trade it for

I want to be honest about the other side of this, because "go where the big
players aren't" is the kind of advice that sounds like a solution and is really
a change of problem.

Less crowded venues bring: wider spreads, thinner books, worse fills on size,
sparse and irregular data, settlement and resolution risk, counterparty and
protocol risk, sometimes an unclear regulatory position, and far less
infrastructure to build on. You lose the ability to assume any of the
conveniences that a mature exchange provides.

Above all you lose the comfort of a large sample. On a venue with fewer
participants and fewer events, the statistics that tell you whether an edge is
real converge slowly, and the temptation to conclude too early from too little
is severe.

The trade is real, and it is not obviously favourable. What it does is replace a
constraint I cannot move — the speed of light, and other people's hardware
budgets — with constraints I can work on: better measurement, more careful
validation, more patience with sample size.

That seems to me the right trade for an independent researcher. It is not the
right trade for everyone, and it is not the same as saying the opportunity is
larger.

---

*This note describes measurement and market structure. It does not describe any
strategy, and the figures behind the rebate finding are not published.*
