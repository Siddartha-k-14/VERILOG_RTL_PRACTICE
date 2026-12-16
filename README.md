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
    ├── README.md
    └── VERILOG_DAY7.txt
```

## Practice log

- **Day 01:** Verilog fundamentals, wires, logic gates, vectors, bit selection, bitwise and reduction operators, concatenation, replication, and vector reversal.
- **Day 02:** Module hierarchy and instantiation, arithmetic circuits, adders, adder-subtractor, procedural blocks, `if` and `case`, priority encoders, latch avoidance, operators, and procedural loops.
- **Day 03:** Combinational logic, gate-level and dataflow modelling, Boolean expressions, comparators, ringer-or-vibrate control logic, and population count.
- **Day 04:** Multiplexers: 2:1 scalar and bus muxes, 9:1 16-bit mux, 256:1 1-bit mux, and 256:1 4-bit mux using indexed part-select.
- **Day 05:** Arithmetic circuits: half adders, full adders, multi-bit binary adders, signed overflow detection, 100-bit addition, and a four-digit BCD adder.
- **Day 06:** K-map-based Boolean circuit implementation, 3-variable and 4-variable functions, minimum SOP/POS forms, and K-map implementation using a multiplexer.
- **Day 07:** Sequential logic and D flip-flops, including positive-edge and negative-edge triggering, synchronous and asynchronous resets, reset values, and byte-enable control.

## Learning notes

- HDLBits exercises may use the module name `top_module`; compile each exercise separately unless module names are changed.
- In Verilog, signals assigned in a procedural `always` block must be declared as `reg`. In SystemVerilog, `logic` is commonly used.
- Use non-blocking assignments (`<=`) for clocked sequential logic.
- Check clock edge sensitivity carefully: `posedge` and `negedge` describe different triggering behaviour.
- A synchronous reset is sampled on the active clock edge. An asynchronous reset can take effect independently of the clock.
- Check reset polarity and reset priority when implementing sequential circuits.
- Verify carry propagation, submodule port order, and Boolean expressions against the intended truth table or specification.

## Goal

Build a strong foundation in Verilog RTL coding through regular practice, careful debugging, and progressively more complex digital design exercises.
