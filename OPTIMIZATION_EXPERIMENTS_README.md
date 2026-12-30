# First-stage QCA optimization experiments

Baseline: `P3 REV FIG 10  104 SEL main OK  .QCA` (104 cells). The `main` branch is unchanged.

These are **unverified experiment files**, not accepted optimized designs. They were derived only from the 104-cell reference.

- `P3_OPT_A_REMOVE_CELL56_103.QCA`: removes normal cell 56 at (300,400), a one-neighbor stub.
- `P3_OPT_B_R_OUTPUT_AT_CELL101_103.QCA`: relocates the R output marker from cell 102 to cell 101 (same clock phase), then removes cell 102.
- `P3_OPT_C_COMBINED_102.QCA`: combines A and B.

All variants retain 4 inputs, 4 outputs, and the G1 label. Fixed cells are not removed. No candidate is considered valid until QCADesigner 2.0.3 is run with the reference settings and the complete P, Q, R, and G1 traces are checked against the baseline and Fig. 11 timing/shape. In particular, compare all 32 input vectors and verify the two-clock latency.
