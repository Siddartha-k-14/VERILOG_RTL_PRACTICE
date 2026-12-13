# Day 04 – Multiplexers in Verilog

## Overview

Day 04 focuses on implementing multiplexers (MUX) using Verilog HDL. The exercises progress from a simple 2:1 multiplexer to bus multiplexers and larger selection circuits.

## Topics covered

1. **1-bit 2:1 Multiplexer** – Selects between two 1-bit inputs using a select signal.
2. **100-bit 2:1 Bus Multiplexer** – Selects one of two 100-bit input buses.
3. **16-bit 9:1 Multiplexer** – Uses a `case` statement to select one of nine 16-bit inputs.
4. **1-bit 256:1 Multiplexer** – Selects one bit from a 256-bit input vector using variable bit indexing.
5. **4-bit 256:1 Multiplexer** – Selects one 4-bit word from a packed 1024-bit input vector using indexed part-select.

## Key Verilog concepts

- Ternary conditional operator (`?:`)
- Procedural `always @(*)` block
- `case` statement and `default` branch
- Variable bit-select: `in[sel]`
- Indexed part-select: `in[sel*4 +: 4]`

## Important code patterns

### 2:1 multiplexer

```verilog
assign out = sel ? b : a;
```

When `sel` is `0`, the output is `a`; when `sel` is `1`, the output is `b`.

### 1-bit selection from a packed vector

```verilog
assign out = in[sel];
```

The 8-bit `sel` selects one bit from `in[255:0]`.

### 4-bit selection from a packed vector

```verilog
assign out = in[sel*4 +: 4];
```

This selects four consecutive bits starting at bit position `sel*4`. For example, `sel = 0` selects `in[3:0]`, and `sel = 1` selects `in[7:4]`.

## Learning outcomes

After completing these exercises, I practiced:

- Describing mux behaviour using the ternary operator.
- Selecting between multi-bit buses.
- Writing combinational selection logic with `case`.
- Using variable bit indexing and indexed part-select.
- Understanding how a packed vector can represent multiple smaller input words.

## Source file

- `VERILOG_DAY4.txt`

## Simulation notes

- The 9:1 mux uses a 4-bit select input, so the first case item should be written as `4'b0000` (four bits), followed by `4'b0001` through `4'b1000`.
- The output assigned inside `always @(*)` must be declared as `output reg` in Verilog, or `output logic` in SystemVerilog.
- Each HDLBits exercise may define its own `top_module`; test each exercise separately or rename modules before combining them.
- Check for an extra `endmodule` when preparing the source file for compilation.
