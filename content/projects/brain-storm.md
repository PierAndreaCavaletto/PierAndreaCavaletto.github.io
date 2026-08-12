---
title: "Brain-Storm — Interactive Multi-Scale Neuroanatomical Atlas"
weight: 30
period: "January 2026 — present"
status: "Open source · Alpha v0.3"
summary: "Real MRI-derived 3D reconstruction of the human brain with continuous drill-down through the three meningeal layers, down to single molecules and Bohr-model atoms with quantum orbitals."
---

An interactive multi-scale neuroanatomical atlas. Real MRI-derived 3D
reconstruction of the human brain — MNI152, HCP-MMP1, Harvard-Oxford — with
continuous drill-down through the three meningeal layers, dura mater to
arachnoid to pia mater, and onward to single molecules and Bohr-model atoms with
quantum orbitals.

Built with Next.js 15, React Three Fiber, Three.js and WebGL 2. Runs in the
browser at 60 fps on a modern GPU.

## Project status

```
ALPHA v0.3 — WORK IN PROGRESS
```

This is an early-stage prototype under active development. The version currently
on GitHub is a snapshot of ongoing work: it still contains visual bugs,
incomplete drill-downs and unfinished cinematic transitions. Expected v1.0
(production stable) is targeted for Q3 2026, not committed.

### Known issues

- Some drill-down entities under L3 Pia Mater — single artery, vein, capillary,
  astrocyte, Virchow-Robin space, glutamate and GABA molecules — currently
  trigger only a camera fly-to, without a dedicated hero visualisation.
- Occasional frame drops when switching rapidly between distant drill-down
  scales, caused by heavy geometry rebuild.
- The "electron in orbit" orbital cloud can look subtle at some camera angles:
  SDF point sprites over a dark background.
- Camera lerp may briefly fight OrbitControls autorotate on state changes.
- Bloom postprocessing may saturate on very high-emissive materials, most
  visibly the fibroblast swarm at maximum density.
- Audio-modulated ROI activation is wired, but many mappings are still
  literature-prior defaults rather than dataset-calibrated.
- Labels can overlap the scene when the camera is inside a mesh. Distance-based
  label fade is planned.

### Complete and shippable

- **L1 Macrocosm** — brain, connectome and ROI hubs.
- **L1 Dura Mater** — four scales, roughly ten drill-down entities,
  single-fibroblast interior with organelles and Ca²⁺ waves, Bohr atom with
  periodic-element cycle, quantum orbitals 1s / 2p / 3d.
- **L2 Arachnoid** — five scales, pulsatile CSF flow, Pacchioni granulation
  hero, hydrated ions.
- **L3 Pia Mater** — skeleton only: vessels and astrocytes visible, drill-down
  heroes pending.
- 15-second scripted demo recorder, auto-saving WebM.
- Full MIT licence with attributions to MNI152, HCP-MMP1 and Harvard-Oxford.

### In progress and planned

- L3 Pia hero drill-downs, roughly seven new components.
- L4 Glia Limitans — astrocyte end-feet barrier, aquaporin-4, glymphatic
  clearance.
- L5 Cerebral cortex — six laminae, pyramidal and GABAergic neurons, cortical
  columns.
- L6 Synapse — vesicle exocytosis, neurotransmitter binding.
- Dataset-calibrated audio-to-ROI activation mappings.
- Performance pass: geometry merging for tube meshes, targeting roughly a 90%
  reduction in draw calls.

## What the atlas contains

### L1 · Macrocosm — whole brain

MNI152 pial mesh, subcortical structures, Yeo-7 network ROI hubs, connectome
streamlines.

### L1 · Dura Mater — 6 mm outside cortex

Falx cerebri, tentorium, superior sagittal sinus, straight and transverse
sinuses, middle meningeal artery, bilaminar dura (periosteal and meningeal).

**Living Workshop — cellular.** Approximately 7,800 fibroblasts as fusiform
lathe geometry, 40 capillaries with pulsatile blood flow, 35 sensory nerves,
mast cells and macrophages, 1,040 meningothelial cells.

**Mechanical Core — molecular.** Triple-helix collagen with Gly-Pro-Hyp knobs,
lysyl-oxidase cross-links and 67 nm D-banding.

**Atomic Cloud — atomic.** 31,000 instanced C/H/O/N/Ca atoms, with Bohr atom
drill-down: proton and neutron nucleus, shell electrons cycling through the
periodic table.

### L2 · Arachnoid — 3.4 mm

Arachnoid shell, trabecular network, 2,500 CSF particles with cardiac
pulsatility, 24 Pacchioni granulations.

**Molecular detail.** H₂O molecule with sp³ orbital lobes; hydrated Na⁺/K⁺ ions
in octahedral shell; a single Pacchioni villus with internal CSF flow; a single
arachnoid cell interior with tight junctions.

### L3 · Pia Mater — 0.8 mm

Pial vascular plexus of arteries and veins, penetrating capillaries into cortex,
astrocyte end-feet, Virchow-Robin perivascular spaces.

### Quantum orbitals — subatomic

1s spherical, 2p dumbbell along x / y / z, 3d z² torus, 3d xy cloverleaf —
sampled from real hydrogen-like wavefunctions.

## Grounding

Every entity is anatomically or physically grounded. There is no decorative
geometry.

Fibroblast density approximates the roughly 25 million cells actually present in
the dura. The collagen D-banding is a pedagogical enlargement of the real 67 nm
periodicity. The Bohr atom cycles through the C, H, O, N and Ca elements present
in biological tissue.

Where a figure is an approximation or an enlargement for legibility, it is
labelled as one. That distinction — between what is measured and what is
rendered for the viewer — is the same one that governs the measurement work
elsewhere on this site.

Feedback, bug reports and scientific corrections are welcome as issues on the
repository.

**Stack.** TypeScript · Next.js 15 · React Three Fiber · Three.js · WebGL 2 ·
MIT licence.

<!-- TODO: replace with the real repository URL -->
[Source on GitHub](https://github.com/PierAndreaCavaletto/Brain-Storm)
