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
│   └── Practice files
├── Day-03/
│   ├── README.md
│   └── VERILOG_DAY3.txt
├── Day-04/
│   ├── README.md
│   └── VERILOG_DAY4.txt
├── Day-05/
│   ├── README.md
│   └── VERILOG_DAY5.txt
├── Day-06/
│   ├── README.md
│   └── VERILOG_DAY6.txt
└── Day-07/
|   ├── README.md
|   └── VERILOG_DAY7.txt
└── Day-08/
|  ├── README.md
|   └── VERILOG_DAY8.txt
└── Day-09/
    ├── README.md
    └── VERILOG_DAY9.txt
```

## Practice Log

| Day | Topics |
|---|---|
| Day 01 | Verilog fundamentals: wires, logic gates, vectors, bit selection, bitwise and reduction operators, concatenation, replication, and vector reversal. |
| Day 02 | Module hierarchy and instantiation, arithmetic circuits, adders, adder-subtractor, procedural blocks, `if`/`case`, priority encoders, latch avoidance, operators, and loops. |
| Day 03 | Combinational logic, gate-level/dataflow modelling, Boolean expressions, comparators, ringer-or-vibrate control logic, and population count. |
| Day 04 | Multiplexers: 2:1 scalar and bus muxes, 9:1 16-bit mux, 256:1 1-bit mux, and 256:1 4-bit mux using indexed part-select. |
| Day 05 | Half/full adders, multi-bit binary adders, signed overflow detection, 100-bit addition, and four-digit BCD addition. |
| Day 06 | Boolean functions, K-map-derived logic, minimum SOP/POS forms, and K-map implementation using a multiplexer. |
| Day 07 | D flip-flops, positive- and negative-edge triggering, synchronous/asynchronous resets, reset values, and byte-enable control. |
| Day 08 | D latch, synchronous and asynchronous reset flip-flops, XOR feedback, and a multiplexer connected to a D flip-flop. |
| Day 09 | Mux and DFF combination, DFFs with logic gates, JK flip-flop behaviour, positive-edge detection, and both-edge detection. |

## Notes

- Exercises are organized by day to track learning progress.
- HDLBits-style exercises may use the module name `top_module`; compile separate exercises independently unless module names are changed.
- In Verilog, signals assigned inside an `always` block must be declared as procedural variables (`reg` in Verilog-2001; `logic` in SystemVerilog).
- Use nonblocking assignments (`<=`) for clocked sequential logic.
- Check module port order carefully when using positional instantiation.
- Verify combinational expressions against a truth table or K-map where applicable.
- For edge-detection circuits, remember that the previous-input register needs a defined initial/reset state if deterministic behaviour is required from startup.
