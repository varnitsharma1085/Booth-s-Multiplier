# Booth-s-Multiplier
Parameterized FSM-based signed Booth multiplier in pure Verilog with a self-checking directed/random testbench, overflow-safe guard bits, and Vivado simulation results.


FSM-Based Signed Booth Multiplier (Verilog)

This repository implements a parameterized, Finite State Machine (FSM)–driven signed two's-complement Booth multiplier in pure Verilog (booth_multiplier_fsm.v), accompanied by a self-checking testbench (tb_booth_multiplier_fsm.v) and Vivado simulation waveforms.

Booth's algorithm speeds up signed multiplication and reduces partial-product additions by inspecting adjacent multiplier bit pairs ({Q[0], q_prev}) to detect runs of 0s and 1s, performing conditional addition (+M), subtraction (-M), or arithmetic right shifts (>>> 1). A three-state controller (IDLE, CALC, DONE) coordinates datapath operations over WIDTH clock cycles, while a 1-bit sign-extended guard path prevents two's-complement overflow on boundary values such as -8. The testbench verifies both directed corner cases and randomized signed inputs, reporting pass/fail status and a final summary.

## Flowchart
![Booth Algorithm Flowchart](Flowdiagram_booth_multiplier.png)

## Simulation Waveform
![Vivado Simulation Waveform](waveform_booth_multiplier.png)

