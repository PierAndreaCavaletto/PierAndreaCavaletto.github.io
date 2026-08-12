---
title: "At decision time you don't compute, you look up"
date: 2026-08-12
summary: "Tiering is usually presented as a storage technique. It is better understood as a discipline about what must already exist by the time you need it — and it applies to computation before it applies to data."
tags: ["execution", "infrastructure", "market data", "latency"]
---

There is a deadline. When the event arrives that requires a quote, a
cancellation or a crossing, you have a window — microseconds, perhaps
milliseconds, depending on the venue. **Any computation inside that window is a
computation you cannot afford.**

So the design principle inverts. It is not *compute quickly*. It is **have
already computed**. At decision time the only admissible operation is a lookup
followed by a comparison.

Everything else in this note follows from that, including how the data is
stored.

## Tiering the computation

Before tiering data, tier the work. Every quantity a decision depends on sits in
one of three places, and which one it sits in is a design choice rather than an
accident.

```
LEVEL 0 — PRECOMPUTED AT BUILD OR STARTUP
   tick grids, instrument metadata, fee schedules,
   model coefficients, risk limits, lookup tables
   → depends on nothing live. Loaded once, never
     recomputed.

LEVEL 1 — MAINTAINED ON EVERY EVENT
   book state, queue position, inventory, running
   estimates
   → updated INCREMENTALLY as events arrive, never
     rebuilt from history

LEVEL 2 — COMPUTED AT THE DECISION
   the final comparison, and nothing else
   → must be O(1), with no allocation and no I/O
```

The rule that falls out of this: if answering *"what is my inventory right
now"* or *"what is the current estimate"* requires iterating over anything, the
design has already failed. Every quantity the decision needs must be maintained
while the events arrive, not reconstructed when it is wanted.

And the corollary that binds this to storage:

> **The live path must never touch disk.** If it does, the design is broken. The
> warm and cold tiers exist precisely so that the hot path never reaches them.

## Tiering the data

Storage tiers serve research, not the decision. That distinction matters,
because it changes the criterion by which data is assigned to a tier.

The conventional approach uses age: untouched for thirty days, demote. That
works for logs and backups, where the past is dead. For research it is simply
wrong. A recording from six months ago that underpins a question still open is
hot — you will return to it next week. Yesterday's data from a closed experiment
is cold, and you will never reopen it.

> The variable is not age. It is **probability of re-read**, which is governed by
> which questions are still open.

That has a practical consequence: **the tier is not set by a scheduled job. It
is set by you, when you close or reopen a line of research.**

The three tiers are then defined by what you can do with them, not by where they
live:

```
HOT     iterated over many times a day
        already decoded, in the exact form the replay
        engine consumes
        acceptable latency: milliseconds

WARM    reread when a question reopens
        compressed, but locally decodable in minutes

COLD    reread only to reproduce a result, or to answer
        a challenge to one
        immutable, content-hashed, manifest inside
        acceptable latency: hours
```

The question to ask when assigning a dataset is not how old it is. It is: **if I
had to reread this tomorrow, how long would I be willing to wait?**

## What the structure of market data gives you

Order-book recordings compress far better than a general-purpose compressor can
extract, because the stream is not random:

```
timestamps   monotonically increasing, small regular deltas
             → delta encoding plus varint

prices       live on a tick grid
             → integers (tick counts), not floats

sizes        repeat heavily
             → dictionary encoding

book state   changes little between consecutive events
             → encode the diff, not the snapshot
```

A generic compressor knows none of this. It sees bytes. An encoder that knows
the structure achieves ratios the generic one does not reach, with no loss.

Compression level should also differ by tier, because compression costs CPU:

```
HOT    none, or a fast codec
       test: decompression must cost less than the disk
       read it saves. If it doesn't, don't compress.

WARM   mid-level general compression
       balance between space and time-to-reopen

COLD   high level plus domain encoding
       CPU does not matter: written once
```

Stated compactly: **in the hot tier compression saves I/O; in the cold tier it
saves space.** Different objectives, different choices.

## Why cold is not a backup

A backup exists to restore a service. The cold tier of a research archive exists
for something else: it is **the reproducibility substrate of a published
result**.

If you claim a strategy does not clear its costs, that claim rests on data. If
you cannot reread that data byte for byte identical, the result is not
falsifiable — and a result that cannot be falsified is not a result.

Three requirements follow that an ordinary backup does not have:

**Immutability.** Write once. If cold data can be edited, every conclusion
derived from it can be invalidated silently.

**Verifiable integrity.** Content hashes, checked on reread. A bit flip in an
archive you have not opened in a year announces itself to nobody.

**The manifest inside the archive, not beside it.** If it sits outside, it will
eventually drift: you move the file, rename the directory, and the manifest now
describes something else. This sounds pedantic until it happens.

## The latency budget

The time between the event that forces a decision and the order leaving
decomposes into stages. Some you are subject to, some you control, and the
distinction is the whole argument.

```
                                   GOVERNED BY   TYPICAL ORDER

  event on the venue
        │
        │  network propagation      IMPOSED       milliseconds
        ▼
  message arrives
        │
        │  frame decode             YOURS         microseconds
        │  book update              YOURS         microseconds
        │  state and estimates      YOURS         microseconds
        │  decision                 YOURS         should be ~0
        │  order construction       YOURS         microseconds
        │  cryptographic signature  YOURS         hundreds of µs
        ▼
  order emitted
        │
        │  network propagation      IMPOSED       milliseconds
        ▼
  order accepted
```

*Orders of magnitude are those typical of this class of venue, not measurements
of any particular system.*

In absolute terms the network dominates everything: two legs of milliseconds
against a handful of microseconds of processing. It would seem that optimising
your own path is irrelevant.

The opposite is true, for a simple reason: **everyone is subject to the same
network.** No participant without colocation has a better leg than yours. That
portion of the budget is not competitive.

What separates you is only the middle — the one part you control, and the only
part where the difference between two participants materialises.

> Time you are subject to puts you in the queue with everyone else.
> Time you control is the only kind you can win on.

### The signature is a stage not everyone has

On an on-chain venue with signed orders, there is a stage that does not exist on
centralised venues: the **cryptographic signature**. It is the most expensive
operation on the entire controlled path, orders of magnitude above decoding or
updating the book.

A design consequence follows: **if you sign at decision time, the signature is
your budget.** Everything else becomes noise. Precomputation here means
something very concrete — preparing in advance whatever can be prepared, so that
what remains at the decision is the irreducible minimum.

## How it breaks: the backtest hides the deadline

This is the failure mode worth stating clearly, because it is invisible in
exactly the place you would look for it.

A feature computed by scanning the last five minutes of trades runs perfectly in
replay. Time is simulated; the clock advances when you decide it does. Live,
that scan costs real microseconds and the quote is gone.

The subtle part: **replay/live parity does not protect you from this.** Parity
verifies that the same events produce the same decisions. It does not verify
that you arrived in time to take them.

They are two separate disciplines:

```
PARITY   same input → same decision
BUDGET   decision taken within the deadline
```

The second requires something replay cannot give you: measuring the time from
event arrival to order emission on the real path, and treating an overrun as a
failure rather than as slowness.

> A correct system that answers late is indistinguishable from an incorrect one.

## What it buys

Not disk space. Storage is cheap and getting cheaper.

```
RESEARCH   iteration latency
           how many questions you close per day

LIVE       decision latency
           whether you are inside the window or outside
```

The same discipline against two deadlines — one measured in minutes, the other
in microseconds. In both cases the lever is identical: **move the work from the
moment it is needed to the moment there is time.**

For research that reframes the design criterion. Not *how much space do I save*
but *how many hypotheses can I close today* — and the number of iterations per
day is, in practice, what determines how quickly something is found. Far more
than the quality of any individual idea.

For live execution it is starker. Every microsecond spent computing something
you could have known is a microsecond given to whoever already knew it.
