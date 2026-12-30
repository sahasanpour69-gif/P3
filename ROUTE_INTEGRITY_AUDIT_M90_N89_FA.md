# Route integrity audit — M90 and N89

Date: 2026-12-31

## Decision

Both `P3_OPT_M_DENSE_90.QCA` and `P3_OPT_N_DENSE_89.QCA` are rejected as incomplete layouts. They are not accepted design candidates and must not be used as the starting point for further compaction.

The 104-cell file on `main` remains the immutable reference.

## Audit method

Parsed the actual QCADesigner cell centers and clock phases from the three .QCA files. Checked the geometric nearest-neighbor graph using the native 20 nm layout pitch (center separation <=20.1 nm). This is a conservative structural continuity screen, not a QCADesigner polarization simulation and not a claim about a particular radius-of-effect setting.

Results:
- Reference 104: 1 connected component across all 104 cells.
- M90: 8 connected components; its required ports are distributed across separate components.
- N89: 9 connected components; its required ports are distributed across separate components.

At 28.4 nm, M90 still has 5 components and N89 still has 6 components. The earlier 65 nm single-component test was too permissive and did not establish a viable QCA wire.

## Confirmed route discontinuities

### Q output / left vertical route
Both M90 and N89 leave the Q output cell at (200,300) isolated at the 20 nm nearest-neighbor pitch. Along the former vertical Q route at x=200, the retained centers include y=180, 220, 260, and 300, producing 40 nm gaps after removal of the intermediate cells. Q is therefore not continuously connected to the logic block in either file.

### Central Feynman / RMUX1 bridge
Both candidates leave a 63.25 nm gap between the retained cells at (280,360) and (340,340). The central logic region and the downstream right-hand region become separate components. A permissive 65 nm component check hid this cut; it did not establish adequate nearest-neighbor coupling or polarization propagation.

### Upper-left branch
Both candidates remove the (240,180) cell, leaving the fixed-cell pair at (240,140)/(240,160) separated from the upper A/B branch that starts at (260,180). The gap is 28.28 nm, so the branch is not continuous at the 20 nm grid-neighbor pitch.

### Additional N89 cut
N89 also removes (440,280), leaving a separate two-cell fragment at (420,260)/(440,260) on the upper-right route. M90 retains this bridge cell.

## Port-component evidence

At the 20.1 nm nearest-neighbor screen:

- M90:
  - P, A, B: component 1
  - Q: isolated component 5
  - C, SEL, R: component 7
  - G1: component 6
- N89:
  - P, A, B: component 1
  - Q: isolated component 5
  - C, SEL, R: component 7
  - G1: component 6
  - upper-right cut fragment: component 8

This is sufficient to reject both as incomplete layouts before any logic or waveform claim is made.

## Rebuild constraints

The next layout must be rebuilt from the 104-cell reference, not from M90/N89 or the older 93/98-cell drafts.

1. Keep the 104-cell file unchanged on `main`.
2. Preserve all four inputs A, B, C, SEL and all four labelled outputs P, Q, R, G1.
3. Do not delete a cell unless its signal route is explicitly re-routed and the new route is continuous at the actual QCA grid/coupling constraints.
4. Preserve clock-zone progression on each signal path; no 0-to-2 or 1-to-3 phase jumps are permitted without an independently validated clocking design.
5. Rebuild the Q path, upper-left A/B input branch, central Feynman/RMUX1 connection, and upper-right/downstream R path as continuous routes before attempting further cell-count reduction.
6. Run QCADesigner with exactly the reference simulation settings and vector schedule. Compare all 32 input intervals, the P/Q/R/G1 waveforms, polarization margins, and the reference two-clock latency.

## Status

This report is a structural audit only. Neither M90 nor N89 has a QCADesigner validation result. No replacement under 90 cells is claimed by this commit.
