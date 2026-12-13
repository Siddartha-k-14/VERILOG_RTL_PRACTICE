# Verilog RTL Practice

A personal repository documenting my Verilog HDL learning and RTL practice for VLSI design and Design Verification.

## Repository structure

```text
Verilog-RTL-Practice/
├── README.md
├── LICENSE
├── Day-01/
│   ├── README.md
│   └── VERILOG_DAY1.txt
├── Day-02/
│   ├── README.md
│   └── Verilog practice files
├── Day-03/
│   ├── README.md
│   └── VERILOG_DAY3.txt
└── Day-04/
    ├── README.md
    └── VERILOG_DAY4.txt
```

## Practice log

- **Day 01:** Verilog fundamentals, wires, logic gates, vectors, bit selection, bitwise and reduction operators, concatenation, replication, and vector reversal.
- **Day 02:** Module hierarchy and instantiation, arithmetic circuits, adders, adder-subtractor, procedural blocks, `if`/`case`, priority encoders, latch avoidance, operators, and procedural loops.
- **Day 03:** Combinational logic, gate-level and dataflow modelling, Boolean expressions, comparators, ringer-or-vibrate control logic, and population count.
- **Day 04:** Multiplexers, including 2:1 scalar and bus multiplexers, a 9:1 16-bit multiplexer, a 256:1 1-bit multiplexer, and a 256:1 4-bit multiplexer using indexed part-select.

## Tools and practice resources

- Verilog HDL
- HDLBits
- Text editor / HDL simulator

## Notes

- The practice problems are organized by day to track learning progress.
- Many HDLBits exercises use the module name `top_module`. Compile or simulate each exercise separately unless the modules have been renamed.
- Check port declarations and signal types when using procedural blocks. In Verilog, signals assigned inside an `always` block should be declared as `reg`; in SystemVerilog, `logic` is commonly used.
- For the 9:1 multiplexer, the first case item should be `4'b0000` (not `4'b000`) because `sel` is 4 bits wide.
- Keep only one matching `endmodule` for each module when preparing a source file for simulation.

This repository is part of my continuous learning journey in RTL design and VLSI.
