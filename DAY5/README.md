# Day 05 – Arithmetic Circuits in Verilog

## Overview

Day 05 focuses on arithmetic circuit implementation using Verilog HDL, progressing from basic adders to multi-bit addition, signed overflow detection, and BCD addition.

## Topics covered

1. **Half Adder** – Generates sum and carry from two 1-bit inputs.
2. **Full Adder** – Adds two input bits and a carry-in.
3. **3-bit Binary Adder** – Connects full-adder stages to form a ripple-carry adder.
4. **4-bit Adder** – Uses a half-adder stage and full-adder stages.
5. **Signed Addition Overflow** – Detects overflow in 8-bit signed addition.
6. **100-bit Binary Adder** – Adds two 100-bit inputs and a carry-in.
7. **4-digit BCD Adder** – Chains four BCD full-adder blocks.

## Key Verilog concepts

- XOR (`^`) and AND (`&`) operations for sum and carry.
- Carry propagation between full-adder stages.
- Hierarchical design and module instantiation.
- Vector arithmetic and concatenation.
- Two's-complement signed overflow detection.
- Cascading BCD adder stages.

## Important logic

### Half adder

```verilog
assign sum  = a ^ b;
assign cout = a & b;
```

### Full adder

```verilog
assign sum  = a ^ b ^ cin;
assign cout = (a & b) | (a & cin) | (b & cin);
```

### Signed addition overflow

For two's-complement addition, overflow occurs when the inputs have the same sign but the result has a different sign.

```verilog
assign overflow = (~(a[7] ^ b[7])) & (a[7] ^ s[7]);
```

## Learning outcomes

- Building half-adder and full-adder logic.
- Connecting arithmetic modules hierarchically.
- Understanding carry propagation in ripple-carry adders.
- Detecting signed overflow in two's-complement addition.
- Performing wide-vector addition.
- Connecting multiple BCD adder stages.

## Source file

- `VERILOG_DAY5.txt`

## Simulation checks

- Confirm that each submodule's positional port order matches its module declaration.
- In the 3-bit adder, check that the final carry is connected to the intended output.
- Verify the least-significant bit sum and carry logic in the 4-bit adder.
- Test carry propagation across the full width of the 100-bit adder.
- The BCD adder requires the `bcd_fadd` module with the expected port order.
- Each HDLBits exercise may define a separate `top_module`; simulate them separately or rename modules before combining them.
