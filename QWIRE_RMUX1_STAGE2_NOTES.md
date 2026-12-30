# Q-wire and RMUX1 compaction — Stage 2

Source: `P3_OPT_H_Feynman_RMUX1_Combined_98.QCA` (98-cell experimental baseline), derived from the corrected 104-cell design. The original `main` reference is unchanged.

## Candidate I — 94 cells
`P3_OPT_I_QWIRE_COMPACT_94.QCA`
Removes four interior cells from the straight, clock-1 vertical Q wire at (200,200), (200,240), (200,280), and (200,320). The Q output cell itself at (200,300) is retained. Remaining Q-wire centers are no more than 40 nm apart.

## Candidates J–L — 93/92 cells
- J removes only (300,360) from the lower central route.
- K removes only (320,340), an alternate bypass test.
- L removes both; the direct bridge between (280,360) and (340,340) is about 63.2 nm and is therefore a high-risk coupling test.

## Candidates M–N — 90/89 cells
M additionally removes (400,260) along the phase-0 upper horizontal route and (340,400), a same-phase side-support cell.
N also removes (440,280), a phase-0 elbow-support cell. This makes N the most aggressive candidate and the most likely to lose polarization margin.

## Structural checks only
All six files retain:
- 4 input cells and 4 output cells;
- labels A, B, C, sel, P, Q, R, and G1 exactly once;
- all 9 fixed cells;
- one connected component when geometric influence is checked at 65 nm.

These checks are only geometric/format checks. They do **not** establish logic correctness, reversibility, polarization stability, two-clock latency, or Fig. 11 waveform equivalence. The 65 nm connection check is a screening assumption, not a substitute for the exact QCADesigner radius-of-effect setting. Run QCADesigner 2.0.3 with the reference settings and the same 32-state vector file before accepting any candidate. Compare all P/Q/R/G1 traces against the 104-cell reference; reject any candidate that changes the two-clock delay, truth table, or stable output levels.
