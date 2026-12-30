# P3 89-cell structural candidate — route screen

Date: 2026-12-31

## Status

Experimental QCADesigner layout only. This file is **not functionally validated** and no matching .SIM result is claimed. It is not a replacement for the 104-cell `main` reference.

Source: `main/P3 REV FIG 10  104 SEL main OK  .QCA`  
Source blob SHA: `168233b631379341cd108cc02b9aa2b66f6333e8`

## Construction

The candidate is derived directly from the 104-cell reference by deleting 15 cells only. No cell was moved or relabelled. All deleted cells were `QCAD_CELL_NORMAL`; all 9 fixed cells were retained.

Removed source cell IDs and centers (nm):

| Source ID | Center (x,y) | Clock |
|---:|---:|---:|
| 6 | (280,140) | φ1 |
| 8 | (280,220) | φ0 |
| 10 | (320,220) | φ1 |
| 11 | (340,220) | φ2 |
| 12 | (360,220) | φ2 |
| 14 | (200,180) | φ1 |
| 25 | (200,400) | φ2 |
| 45 | (320,300) | φ1 |
| 51 | (400,340) | φ3 |
| 55 | (340,400) | φ1 |
| 56 | (300,400) | φ0 |
| 87 | (440,300) | φ0 |
| 89 | (440,260) | φ0 |
| 94 | (380,220) | φ3 |
| 99 | (200,420) | φ3 |

## Structural checks

- Cell count: 89.
- Fixed cells: all 9 of 9 retained.
- Ports: all 4 inputs and all 4 outputs retained at the original coordinates and clock phases.
- Phase counts (re-read from the committed .QCA file): φ0=25, φ1=34, φ2=19, φ3=11.
- Cell types: 72 normal, 9 fixed, 4 inputs, 4 outputs.
- Final read-back confirmed all port labels, coordinates, and clock phases match the 104-cell reference.
- At center-distance ≤20.1 nm, the layout is not a single component; it depends on diagonal QCA adjacency.
- At center-distance ≤28.4 nm, the retained cells form one connected component.
- If edges with a 180-degree clock-phase difference are excluded from the 28.4 nm connectivity graph, the remaining graph is still one component.

Important diagonal transitions include:
- A (280,160, φ0) → P (300,140, φ1)
- (220,180, φ0) → (200,200, φ1), entering the Q output route
- (200,380, φ2) → (220,400, φ1)
- (240,400, φ1) → (260,380, φ0)
- (360,280, φ0) → (380,260, φ0)

These are geometric adjacency candidates for 45-degree QCA wires, not a substitute for QCADesigner polarization simulation. The physical coupling radius, polarization, and possible cross-coupling must be checked in the simulator.

## What is not verified

No claim is made yet that the candidate:
- preserves the full reversible truth table;
- preserves the G1 garbage-output waveform;
- reproduces the Figure 11 waveforms or two-clock latency;
- preserves the exact internal behavior of both Feynman gates and RMUX1.

The next validation must use the reference `.SIM` settings and the same 32-vector schedule, then compare P, Q, R, and G1. Until that simulation passes, this remains a route-screened structural experiment only.
