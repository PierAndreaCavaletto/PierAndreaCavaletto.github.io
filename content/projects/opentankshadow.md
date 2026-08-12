---
title: "OpenTankShadow — Physics-Based Measurement from Satellite Imagery"
weight: 20
period: "February 2026 — present"
status: "Open source · v0.4.0"
summary: "Provider-neutral, physics-first software for measuring above-ground storage-tank geometry from native optical imagery and complex SAR. Learned models produce evidence; deterministic sensor geometry produces measurements."
---

OpenTankShadow separates two responsibilities that must not be confused:

1. **learned models produce inspectable evidence** in native image coordinates;
2. **deterministic sensor geometry and physical solvers produce metric
   measurements and uncertainty.**

A neural model tells you there is a tank in the scene, and that is fine. It does
not tell you how tall it is. That is a different question and it deserves a
different answer.

It does not produce trading signals, oil-price forecasts, inventory claims, or
promises of financial return.

## Release state

```
GLOBAL_EXPLORER_PRE_PROVIDER
```

Version 0.4.0 preserves the v0.3 provider-neutral scientific stack and adds a
local-first Global Explorer, provider manager, scene viewer, job orchestrator
and Calibration Lab. The following are executable and tested:

- immutable dataset and ground-truth contracts;
- leakage-safe train/validation/test grouping;
- subpixel rim and shadow annotation service;
- multi-task optical detector/segmenter/classifier with uncertainty and OOD embedding;
- deterministic training, checkpoint registry, calibration and export;
- native-image RPC/rigorous-model geometry;
- joint fit of tank centre, radius, roof plane and vertical separation;
- spherical stratified atmospheric ray tracing;
- DEM/DSM local-horizon construction;
- complex-SLC SAR calibration, coherent-scatterer extraction and constrained arc geometry;
- causal multisensor fusion and separately labelled retrospective smoothing;
- provider delivery validation, plugin contracts and provenance;
- qualification evidence packs that cannot be self-certified by synthetic data;
- CLI, FastAPI, annotation UI, Workbench UI, versioned JSON Schemas and full acceptance suites.

## What is intentionally not claimed

```
real provider training performed  = NO
real optical sensor qualified     = NO
real SAR sensor qualified         = NO
field accuracy established        = NO
```

Those claims require native provider products, original sensor models and
independent time-aligned ground truth. None of them can be established by
synthetic data, and the qualification evidence packs are built so that they
cannot be self-certified.

## Scientific architecture

```
                    ┌──────────────────────────────┐
Native optical ────>│ learned observation evidence │
                    │ masks / rim / shadow / OOD   │
                    └──────────────┬───────────────┘
                                   │ native pixels + covariance
                                   v
                    ┌──────────────────────────────┐
RPC / rigorous ────>│ deterministic optical solver │<──── Sun + atmosphere
sensor model        │ joint 3-D geometry + gates   │<──── DSM horizon
                    └──────────────┬───────────────┘
                                   │ metric observation + uncertainty
                                   v
                          ┌─────────────────┐
Complex SAR SLC ─────────>│ temporal fusion │<──── survey/operator truth
coherent arcs             │ causal / smooth │
                          └─────────────────┘
```

### Optical path

The neural network never directly declares tank height in metres. It emits:

- instance, rim, shadow and occlusion probability maps;
- subpixel boundary points and local uncertainty;
- centre and radius proposals;
- roof-type probabilities;
- cloud, haze and OOD evidence;
- a calibrated embedding.

The authoritative solver then projects candidate 3-D geometry through the
original sensor model for every evaluation. It fits the observed native-pixel
curves and propagates detector, sensor-model, atmospheric and model-discrepancy
uncertainty.

### SAR path

SAR is treated as active side-looking radar, not as a solar-shadow image. The
SLC path includes:

- complex calibration and noise removal;
- multilook/sublook and coherence utilities;
- persistent-scatterer scoring and CFAR;
- physically constrained semicircular/elliptical arc fitting;
- bottom, shell-top and floating-roof association;
- radius, shell height and roof-height geometry;
- observability and quality flags.

### Atmosphere and horizon

The optical path can use a vertically stratified moist-air profile. Rays obey
the spherical Bouguer invariant and are solved by monotonic bisection. A DSM
horizon is constructed by azimuth and includes Earth curvature and an explicit
effective-refraction coefficient.

Atmospheric correction does not pretend to recover a shadow destroyed by cloud,
haze or saturation. Those remain **abstention gates** — the system declines to
measure rather than producing a number it cannot support.

## Global Explorer Workbench

A local browser application with a black terminal-style interface, providing a
world map and searchable tank index, scene timelines and previews, one-click
analysis jobs against a selected scene and compatible calibration profile, a
Calibration Lab, provider and plugin manager, job monitor, and downloadable
provenance reports.

Marker colour is deliberately narrow in meaning:

```
RED    = no available scene from a connected provider
GREEN  = at least one available scene from a connected provider

GREEN != calibrated, qualified, accurate or publishable
```

The bundled map contains synthetic visual fixtures, not a complete or
authoritative real-world tank inventory. Commercial imagery, provider
credentials and qualified real-sensor profiles are not included.

The Workbench binds to loopback by default; a non-loopback bind is refused
unless made explicit, and production deployment still requires authentication,
TLS and a private asset store.

## Provider integration boundary

The release is ready to begin provider integration, not preconnected to
commercial vendors. Two integration surfaces are supported:

1. **Local delivery manifest** — place `opentankshadow-provider.json` inside a
   licensed delivery root and connect that directory from the UI. Paths escaping
   the root are rejected.
2. **Provider plugin** — install a separate package exposing an entry point in
   the `opentankshadow.providers` group.

A real provider adapter remains responsible for authentication, catalogue
search, download, licence enforcement, native-product validation and
normalization of proprietary metadata and RPC files.

## Why it matters beyond remote sensing

Floating-roof tank geometry is a direct observable for stored volume, which
makes it one of the standard alternative-data inputs in commodity markets.

The methodological point is the one that generalises: the separation between a
model that proposes and a solver that measures, with abstention gates where the
physics does not support an answer, is the same discipline that governs the
execution research on the rest of this site.

**Stack.** Python · TypeScript · FastAPI · optical and SAR processing ·
open source.

<!-- TODO: replace with the real repository URL -->
[Source on GitHub](https://github.com/PierAndreaCavaletto)
