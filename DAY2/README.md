# Day 02 – Verilog Practice

This folder contains my Day 02 Verilog practice, organized by topic.

## Topics covered

1. Module hierarchy and instantiation
2. Named and positional port mapping
3. Arithmetic circuits: full adder, 32-bit adder, carry-select adder, adder-subtractor
4. Combinational and clocked `always` blocks
5. `if-else` and `case` statements
6. Priority encoders using `casez`
7. Avoiding unintended latches
8. Ternary and reduction operators
9. Vector reversal and population count using procedural loops
10. A 100-bit ripple-carry adder using a procedural loop

## Files

| File | Contents |
|---|---|
| `module_hierarchy.v` | Module instantiation and port connections |
| `arithmetic_adders.v` | Full adder, 16-bit adder, 32-bit adder, carry-select adder |
| `adder_subtractor.v` | 32-bit adder/subtractor |
| `procedural_blocks.v` | Combinational and clocked procedural blocks, if/case examples |
| `priority_encoder.v` | Priority encoder using `casez` |
| `latch_avoidance.v` | Combinational defaults to avoid unintended latches |
| `verilog_operators.v` | Ternary and reduction operators |
| `procedural_loops.v` | Vector reversal and population count |
| `ripple_carry_100bit.v` | 100-bit ripple-carry adder using a procedural loop |

## Notes

- The examples use Verilog-2001-compatible declarations.
- Each file contains separate example modules. Compile the module you want to test as the top-level design.
- This is a learning repository. Run simulation and inspect waveforms before treating any design as verified.
- The 100-bit adder uses a procedural `for` loop; it is not a `generate for` construct.

## Learning outcome

Practised hierarchical RTL design, arithmetic circuits, procedural blocks, priority encoding, reduction operators, and loop-based vector operations.
