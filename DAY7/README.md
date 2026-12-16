# Day 07 – Sequential Logic and D Flip-Flops

This practice session focuses on clocked sequential circuits using D flip-flops. The exercises explore different clock edges, reset behaviours, reset values, and byte-enable control.

## Topics covered

### 1. Basic 1-bit D flip-flop
- Uses a positive edge of the clock (`posedge clk`).
- Captures input `d` and updates output `q` on the active clock edge.
- Uses a non-blocking assignment (`<=`).

### 2. 8-bit D flip-flop
- Extends the basic D flip-flop to an 8-bit bus.
- Captures all eight input bits on the positive clock edge.

### 3. D flip-flop with synchronous reset
- Uses a positive-edge-triggered clock.
- When `reset` is asserted at the active clock edge, the output is cleared to zero.
- Otherwise, the output captures `d`.

### 4. Negative-edge-triggered D flip-flop with reset value
- Updates on the negative edge of the clock (`negedge clk`).
- When reset is asserted at that edge, the output is loaded with `8'h34`.
- Otherwise, the output captures `d`.

### 5. D flip-flop with asynchronous reset
- Uses both `posedge clk` and `posedge areset` in the sensitivity list.
- The active-high asynchronous reset clears the output without waiting for a clock edge.
- When reset is not asserted, the output captures `d` on the positive clock edge.

### 6. D flip-flop with byte enable
- Implements a 16-bit register divided into two 8-bit lanes.
- `byteena[1]` controls updates to `q[15:8]`.
- `byteena[0]` controls updates to `q[7:0]`.
- `resetn` is active-low; when it is low, the entire output is cleared.
- When a byte enable is low, that byte retains its previous value.

## Verilog concepts practiced

- Clocked `always` blocks
- Positive-edge and negative-edge triggering
- Non-blocking assignments (`<=`)
- Synchronous and asynchronous reset
- Active-high and active-low reset signals
- Bus registers and part-select assignments
- Byte-enable logic and register hold behaviour

## Important coding note

In Verilog, an output assigned inside a procedural `always` block must be declared as a variable type such as `reg`. For example:

```verilog
output reg [7:0] q;
```

In SystemVerilog, `logic` can be used instead:

```systemverilog
output logic [7:0] q;
```

The uploaded practice source declares `q` as an ordinary output net in exercises 2–6 while assigning it in an `always` block. Update the declaration to `output reg` for Verilog or `output logic` for SystemVerilog before compiling those exercises.

## Simulation checklist

- Confirm that the 1-bit and 8-bit registers capture data only on the specified active clock edge.
- Check that the synchronous reset takes effect only at the active clock edge.
- Check that the negative-edge-triggered design updates on the falling edge and loads `8'h34` when reset is asserted.
- Assert the asynchronous reset between clock edges and verify that the output clears immediately.
- For the byte-enable design, test each byte enable independently and confirm that a disabled byte retains its previous value.
- Verify that active-low `resetn` clears both bytes.

## Source file

`VERILOG_DAY7.txt`

## Learning outcome

Practiced modelling clocked registers and understanding how clock edges, reset behaviour, and enable signals control state updates in sequential RTL.
