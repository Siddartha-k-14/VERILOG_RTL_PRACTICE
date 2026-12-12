# Day 03 – Combinational Logic

This folder contains my Day 03 Verilog HDL practice, focused on implementing and understanding combinational logic circuits.

## Topics covered

1. Wire connection and constant logic (`1'b0`)
2. NOR gate using gate-level and dataflow modelling
3. Basic Boolean logic using AND, OR, XOR, NAND, NOR, XNOR, and AND-not
4. Multi-input NAND logic based on the 7420 chip
5. Implementing a Boolean function from a truth table / K-map
6. Two-bit equality comparator
7. Simple combinational circuits
8. Combining the outputs of two logic circuits
9. Ringer-or-vibrate control logic
10. 3-bit population-count circuit

## File

- `VERILOG_DAY3.txt` – Practice notes and Verilog solutions for the exercises listed above.

## Key learning outcomes

- Practiced gate-level and dataflow descriptions of combinational logic.
- Translated Boolean expressions into Verilog continuous assignments.
- Used equality comparison and conditional logic.
- Built a control circuit that selects either the ringer or vibration motor, not both.
- Practiced counting the number of logic 1s in a 3-bit input vector.

## Simulation notes

- Several exercises use the module name `top_module`. Compile and simulate each exercise separately, or rename modules before combining them in one project.
- In the two-bit equality example, `z` is assigned inside an `always` block. In Verilog, declare `z` as `output reg` for that style, or use the commented continuous-assignment approach with `output wire`.
- In the population-count example, `w` is assigned inside an `always` block, so declare it as `reg` (or `logic` in SystemVerilog). The output `out` must also be a variable type for procedural assignment. The use of `int` makes this example suitable for SystemVerilog; for Verilog-2001, use `integer` for the loop variable.
- Run a syntax check and simulation before treating an exercise as verified.

## Learning resource

- HDLBits: https://hdlbits.01xz.net/wiki/Main_Page
