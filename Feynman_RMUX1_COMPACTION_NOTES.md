# Feynman / RMUX1 path-compaction experiments

All files in this directory branch are derived from the 104-cell corrected reference on `main`. The `main` branch is unchanged.

## Candidate D — 100 cells
`P3_OPT_D_COMPACT_PORTS_100.QCA`

- Move P output from original cell 103 to adjacent cell 6 (same clock phase 1).
- Move C input from original cell 98 to adjacent cell 80 (same clock phase 3).
- Move R output from original cell 102 to adjacent cell 101 (same clock phase 1).
- Remove isolated normal cell 56.
- Keep SEL input at original cell 95.
- Keep Q and G1 unchanged; no fixed cell is deleted.

## Candidate E — 99 cells
`P3_OPT_E_COMPACT_PORTS_99.QCA`

Includes all D changes and also moves SEL input from original cell 95 to cell 48 (both phase 3). This is the higher-risk experiment because the selector port is moved to a branch node; test it separately from D.

## Required validation before acceptance
These files are structural drafts, not simulated results. Run QCADesigner 2.0.3 with the same settings and vector file as the reference. Compare:
1. all 32 vector rows;
2. P, Q and R against the paper's truth table;
3. G1 presence and its original trace;
4. two-clock output latency and the waveforms against Fig. 11;
5. polarization amplitude and stability.

Do not merge either file into `main` unless the full comparison passes. The 104-cell reference remains the baseline.


## Further internal bypass experiments (derived from Candidate D)

These variants add one or two single-cell removals to the 100-cell port-compacted draft. They are deliberately isolated tests, not accepted optimizations:

- `P3_OPT_F_Feynman_Area_Remove_240_180_99.QCA`: remove the normal cell at (240,180) in the upper input/XOR region.
- `P3_OPT_G_RMUX1_Area_Remove_320_300_99.QCA`: remove the normal cell at (320,300) in the central selector region.
- `P3_OPT_H_Feynman_RMUX1_Combined_98.QCA`: apply both removals.

Structural checks passed for each: one connected component, 4 inputs, 4 outputs, labels A/B/C/sel/P/Q/R/G1 once each, and all 9 fixed cells retained. These checks do not prove correct QCA polarization or logic. Simulate each with QCADesigner 2.0.3 before accepting it.
