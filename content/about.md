---
title: "About"
type: "page"
---

I am an independent quantitative researcher based in Turin, Italy. My work sits
at the intersection of market microstructure, liquidity provision and execution
quality — measured on live venues rather than assumed from models.

## What I work on

**Market data infrastructure.** WebSocket-only ingestion with L2 order-book
reconstruction, deterministic replay, and parity testing between the replay and
live code paths. No strategy runs live until replay and live agree event for
event.

**Execution measurement.** Adverse selection at fill, markout curves at multiple
horizons, queue position, fill ratio, and realised versus quoted spread —
measured against live venues in shadow mode.

**Strategy research.** Reconstructing the behaviour of observed liquidity
providers from public fill data, in order to infer strategy class — directional
versus relative-value — rather than to replicate it.

**Risk and controls.** Inventory and exposure caps, kill switches, and a staged
gating process a strategy must clear before any capital is committed.

## What I don't publish

Signal logic, parameters and venue configuration are intentionally omitted from
everything here. I am happy to discuss methodology and measurement.

## A note on this work

I am currently reading for a BSc in Mathematics. Everything on this site is
independent study — work I took on to understand these problems properly, not
commissioned research and not professional output. I do it because the problems
interest me.

I am not a senior engineer, and I would rather say so than have it inferred. A
substantial part of the more advanced code here was written with AI assistance,
Claude Code among other tools.

What I do claim is the rest of it: choosing what to measure, designing the
validation, reading the results honestly, and deciding what does not survive
them. Those judgements are mine, and they are the part I would defend in
conversation.

<!-- TODO: add contact email here once the domain is live -->
