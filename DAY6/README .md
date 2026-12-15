# Day 06 – Karnaugh Maps to Circuit Implementation

## Overview

Day 06 focuses on translating Karnaugh map (K-map) results into Verilog Boolean expressions and circuit implementations.

## Topics covered

1. **3-variable Boolean function** – Implements a simplified function using a sum-of-products expression.
2. **4-variable Boolean function 1** – Implements a Boolean expression using complemented and non-complemented input variables.
3. **4-variable Boolean function 2** – Implements a simplified expression using OR and AND operations.
4. **4-variable Boolean function 3** – Implements a Boolean function as a sum of product terms.
5. **Minimum SOP and POS** – Writes two output functions using sum-of-products and product-of-sums forms.
6. **Karnaugh Map 1** – Implements a 4-variable function using selected input bits.
7. **Karnaugh Map 2** – Implements another 4-variable function with multiple product terms.
8. **K-map implemented with a multiplexer** – Generates the four data inputs for a multiplexer using `c` and `d`.

## Key Verilog concepts

- Boolean operators: AND (`&`), OR (`|`), and NOT (`~`).
- Sum-of-products (SOP) representation.
- Product-of-sums (POS) representation.
- Translating K-map simplifications into continuous assignments.
- Using conditional expressions to define multiplexer data inputs.

## Example code patterns

### Boolean expression using continuous assignment

```verilog
assign out = a | (~b & c);
```

### Multiplexer data-input generation

```verilog
assign mux_in[0] = c ? 1'b1 : d;
assign mux_in[1] = 1'b0;
assign mux_in[2] = d ? 1'b0 : 1'b1;
assign mux_in[3] = c & d ? 1'b1 : 1'b0;
```

These assignments define the four data inputs for the multiplexer exercise.

## Learning outcomes

- Converting K-map simplifications into Verilog expressions.
- Implementing Boolean functions with SOP and POS forms.
- Using complemented and non-complemented variables in logic expressions.
- Describing combinational logic using continuous assignments.
- Preparing multiplexer input functions from Boolean conditions.

## Source file

- `VERILOG_DAY6.txt`

## Practice and verification notes

- Verify each Boolean expression against its corresponding K-map or truth table.
- Use parentheses to make operator grouping clear, especially in longer expressions.
- Check that all input variables are used as intended by the original exercise.
- The source contains multiple exercises named `top_module`; compile or simulate them separately, or rename modules before combining them.
- The final multiplexer exercise defines `mux_in[3:0]`; connect these four data inputs according to the selector arrangement in the original problem.
