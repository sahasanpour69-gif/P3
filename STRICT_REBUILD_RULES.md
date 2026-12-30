# Strict rebuild from the 104-cell reference

This branch starts directly from the untouched `main` reference:
`P3 REV FIG 10  104 SEL main OK  .QCA`.

## Retirement of earlier experiments

All candidate files in the previous experimental branches are unverified and are not accepted designs. In particular, H and the later I–N candidates must not be used as a basis for further optimization. They were created by retagging ordinary cells as ports, moving output/input labels, and deleting internal cells without QCADesigner validation.

## Immutable constraints

1. Preserve the original 104-cell file and all its original cell coordinates, clock phases, cell types, input/output ports, fixed cells, and labelled signals as the baseline.
2. Preserve the logical reversible architecture described in the paper: two Feynman gates and one RMUX1 gate.
3. Preserve every required primary input and output. Do not move P, Q, R, or G1 onto a different cell as a shortcut. Do not drop either garbage-output function or alter the reversible input/output mapping.
4. Preserve the complete B-to-R data dependency through the RMUX1/Feynman architecture; geometric connectivity alone is not proof of correct propagation.
5. No left-side or right-side functional block may be cut, bypassed, or merged unless the logical gate mapping and QCA polarization simulation demonstrate equivalence.
6. The original latency is two clock cycles. Candidate designs must retain it.
7. Candidate changes must be isolated: one internal structural change per file, derived from the 104-cell baseline, with no simultaneous port relocation.

## Required validation

Run the baseline and each candidate in QCADesigner 2.0.3 using exactly the baseline simulation settings and the same vector file.

For every candidate, validate:
- all 32 combinations of SEL,A,B,C (16 combinations per selector value);
- P, Q and R against the truth table in the paper;
- G1 and every other required garbage output against the reference;
- output arrival after exactly two clock cycles;
- stable polarization levels, waveform transition order and relative timing against Fig. 11;
- unchanged reversible input/output mapping.

A candidate is not an optimization result until these tests pass. No candidate is accepted on a geometric-neighbour or connected-component test alone.

## Known paper-level logic

- SEL=0: P=A, Q=A XOR B, R=B XOR C.
- SEL=1: P=A, Q=A XOR B, R=A XOR B XOR C.

The paper's reversible implementation uses two Feynman gates and one RMUX1 block and reports 104 cells and two-clock latency. See the source article: https://doi.org/10.1016/j.ijleo.2021.168464.
