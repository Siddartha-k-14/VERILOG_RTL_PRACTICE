# Day 08 – Latches, Flip-Flops, and Sequential Logic

This practice session explores level-sensitive storage, edge-triggered storage, reset behaviour, feedback logic, and a multiplexer connected to a D flip-flop.

## Topics covered

### 1. D latch
- Uses `ena` as the enable signal.
- When `ena` is high, the latch output follows input `d`.
- When `ena` is low, the latch retains its previous value.
- This is level-sensitive storage.

### 2. D flip-flop with asynchronous reset
- Triggers on `posedge clk` or `posedge ar`.
- When `ar` is high, the output is cleared asynchronously.
- Otherwise, the output captures `d` on the positive clock edge.

### 3. D flip-flop with synchronous reset
- Triggers on `posedge clk`.
- When `r` is high at the clock edge, the output is cleared.
- Otherwise, the output captures `d`.

### 4. D flip-flop with XOR feedback
- Forms a combinational XOR expression from `out` and `in`.
- Feeds the XOR result into the D input of a clocked register.
- The intended next-state relation is `out_next = out_current ^ in`.

### 5. Multiplexer and D flip-flop
- Uses `L` as the select signal of a 2:1 multiplexer.
- Selects `r_in` when `L` is high, otherwise selects `q_in`.
- Stores the selected value in `Q` on the positive clock edge.

## Verilog concepts practiced

- Level-sensitive latch inference
- Edge-triggered D flip-flops
- Asynchronous and synchronous resets
- Combinational feedback logic
- XOR operation
- Multiplexer selection using the conditional operator
- Non-blocking assignments in sequential logic

## Important coding corrections

The uploaded source declares `q` or `out` as ordinary output nets in exercises 1–4, while assigning them in procedural `always` blocks. In Verilog, declare these outputs as `output reg`; in SystemVerilog, use `output logic`.

For exercise 1, `output reg q` is suitable. The incomplete assignment when `ena` is low is intentional because it describes storage.

For exercises 2 and 3, declare `q` as `output reg q` (Verilog) or `output logic q` (SystemVerilog).

For exercise 4:
- Declare `out` as a procedural variable (`reg` in Verilog or `logic` in SystemVerilog).
- The `if (clk)` condition inside `always @(posedge clk)` is redundant because the block already executes on the rising edge.
- Use a non-blocking assignment (`<=`) for the sequential update.
- The intended feedback equation is `d = out ^ in`; the register captures this value at each rising clock edge.

Exercise 5 already declares `Q` as `output reg` and uses a non-blocking assignment.

## Simulation checklist

- Verify that the latch follows `d` while `ena` is high and holds its previous value while `ena` is low.
- Assert `ar` between clock edges and verify that the asynchronous-reset output clears immediately.
- Assert `r` between clock edges and verify that the synchronous-reset output changes only at the next positive clock edge.
- For XOR feedback, test `in=0` (state holds) and `in=1` (state toggles at each active clock edge).
- For the mux-plus-register circuit, test both values of `L` and confirm that the selected input is captured on the positive clock edge.

## Source file

`VERILOG_DAY8.txt`

## Learning outcome

Practiced distinguishing latches from flip-flops and understanding how reset signals, feedback logic, and input-selection logic affect sequential circuit behaviour.
