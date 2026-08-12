---
title: "Systematic Market Making & Execution Research"
weight: 10
period: "July 2024 — present"
status: "Active"
summary: "End-to-end research and infrastructure for liquidity provision in digital order-book markets — centralised crypto venues and on-chain CLOB prediction markets."
---

## Infrastructure

**Market data.** WebSocket-only ingestion with L2 order-book reconstruction,
deterministic replay, and parity testing between replay and live code paths. No
strategy runs live until replay and live agree event for event.

**Execution measurement.** Adverse selection at fill, markout curves at multiple
horizons, queue position, fill ratio, and realised versus quoted spread,
measured against live venues in shadow mode.

**Risk and controls.** Inventory and exposure caps, kill switches, and a staged
gating process a strategy must clear before any capital is committed.

## Research

Reconstructing the behaviour of observed liquidity providers from public fill
data, to infer strategy class — directional versus relative-value — rather than
to replicate it.

Cost-aware validation: a model only advances if it survives fees, funding and
slippage on out-of-sample data, and then again in shadow execution.

## What I optimise for

Falsifiability. Every stage is built so a strategy can fail it, and several
have — including a market-making programme I concluded was not worth joining,
and the evidence that closed it.

**Stack.** Rust · async WebSocket infrastructure · deterministic replay
harnesses · cloud deployment.

Signal logic, parameters and venue configuration are intentionally omitted.
