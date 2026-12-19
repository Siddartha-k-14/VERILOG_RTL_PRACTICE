# Day 09 – Sequential Logic and Edge Detection

This folder contains the Verilog practice exercises from `VERILOG_DAY9.txt`.

## Topics Covered

### 1. Multiplexer and D Flip-Flop
- Combines enable and load selection with a clocked storage element.
- Selects between input data `w`, the current state `Q`, and load data `R`.
- Uses control signals `E` and `L`.

### 2. D Flip-Flops and Logic Gates
- Uses three clocked state variables (`d1`, `d2`, and `d3`).
- Applies XOR, AND with an inverted feedback term, and OR with an inverted feedback term.
- Combines the stored values to generate output `z`.

### 3. JK Flip-Flop Using a Truth Table
- Implements the four JK input combinations with a `case` statement:
  - `J=0, K=0`: hold the current state.
  - `J=0, K=1`: reset.
  - `J=1, K=0`: set.
  - `J=1, K=1`: toggle.
- Updates the state on the positive clock edge.

### 4. Positive-Edge Detection
- Stores the previous 8-bit input in `in_prev`.
- Detects a low-to-high transition with `in & ~in_prev`.
- Produces an 8-bit pulse for bits that changed from 0 to 1.

### 5. Both-Edge Detection
- Stores the previous 8-bit input in `in_prev`.
- Uses `in ^ in_prev` to detect either a rising or falling transition.
- Produces an 8-bit pulse for bits that changed in either direction.

## Key Learning Outcomes

After these exercises, the practice covers:
- Combining mux-based selection with sequential storage.
- Describing feedback-based sequential circuits.
- Translating a JK flip-flop truth table into Verilog.
- Comparing rising-edge detection with both-edge detection.
- Understanding why previous-cycle input state is needed for transition detection.

## Important Verilog Checks

The uploaded source contains several output signals assigned procedurally inside clocked `always` blocks. For Verilog-2001, declare those outputs as `output reg`:
- Exercise 1: `Q`
- Exercise 3: `Q`
- Exercise 4: `pedge`
- Exercise 5: `anyedge`

For Exercise 1, the internal signal `i` is assigned inside an `always` block, so it must also be declared as `reg` in Verilog-2001. A clearer sequential implementation can combine the mux conditions directly into the next-state expression and use a nonblocking assignment for `Q`.

For Exercises 4 and 5, `in_prev` has no reset or initial value in the supplied code. Its value may therefore be unknown at startup in simulation; consider adding a reset if the design specification requires deterministic initial edge detection.

Exercise 2 uses nonblocking assignments for the three state registers and a continuous assignment for `z`. This is consistent with the intended separation between sequential state and combinational output logic.

## Source File

- `VERILOG_DAY9.txt`

## Simulation Checklist

- Test all combinations of `E` and `L` in the mux/DFF exercise.
- Check the JK flip-flop hold, reset, set, and toggle cases.
- Apply low-to-high transitions to individual bits to test `pedge`.
- Apply both low-to-high and high-to-low transitions to test `anyedge`.
- Account for the initial state of `in_prev` when interpreting the first simulation cycle.
