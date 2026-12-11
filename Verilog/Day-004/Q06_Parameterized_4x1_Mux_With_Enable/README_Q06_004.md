# V06 – Parameterized 4:1 Multiplexer with Enable

## 1. Overview

This project implements a **parameterized 4:1 Multiplexer (MUX)** with an enable control signal using Verilog HDL.

A multiplexer is a combinational digital circuit that selects one input from multiple available inputs and forwards it to a single output based on its select lines.

The design supports four parallel input channels, a 2-bit select signal, and an enable control.

## 2. Design Specifications

| Parameter / Signal | Description |
|---|---|
| `N` | Input/output data width (default: 8 bits) |
| `M` | Number of input channels (default: 4) |
| `K` | Select width, calculated using `$clog2(M)` |
| `in[M]` | Four parallel input channels |
| `sel[K-1:0]` | Input selection signal |
| `en` | Active-high enable |
| `out[N-1:0]` | Multiplexer output |

### Functional Behavior

- When `en = 1`, the selected input is transferred to the output.
- When `en = 0`, the output is forced to zero.
- The design is purely combinational and does not require a clock.

## 3. Selection Table

| Enable (`en`) | Select (`sel`) | Output |
|---|---|---|
| 0 | XX | `8'h00` |
| 1 | 00 | `in[0]` |
| 1 | 01 | `in[1]` |
| 1 | 10 | `in[2]` |
| 1 | 11 | `in[3]` |

## 4. RTL Implementation

The design uses:

- `always @(*)` for combinational logic.
- `case` statement for input selection.
- An enable condition to control the output.
- A default assignment to prevent unintended latch inference.

The output is assigned zero whenever the enable signal is inactive.

**Important:** Although the data width and input array size are parameterized, the current selection logic explicitly supports four inputs.

## 5. Verification Strategy

A self-checking testbench was developed to compare the expected output against the actual DUT output.

The comparison uses the case inequality operator `!==`, which also detects unknown (`X`) and high-impedance (`Z`) mismatches.

### Test Scenarios

| Test Case | Description |
|---|---|
| Case 1 | Verify all four input selections with enable active |
| Case 2 | Verify output remains zero when enable is inactive |
| Case 3 | Change input values while enable is inactive |
| Case 4 | Verify selection using different data patterns |
| Case 5 | Verify output response when the selected input changes |

### Testbench Features

- Directed test stimulus.
- Expected-versus-actual output comparison.
- PASS and FAIL counters.
- Timestamped simulation messages.
- Final test summary.
- VCD waveform generation using `$dumpfile` and `$dumpvars`.

## 6. Verification Logic

The testbench uses a checking task that accepts an expected output value.

```systemverilog
if (out !== expected) begin
    count_f++;
end
else begin
    count_p++;
end
```

This allows each directed test to be checked automatically rather than relying only on waveform inspection.

## 7. Key Concepts Learned

- Combinational logic design.
- Multiplexer operation and selection logic.
- Parameterized RTL coding.
- `always @(*)` and `case` statements.
- Enable-controlled combinational behavior.
- Self-checking testbench development.
- Expected-versus-actual comparisons.
- PASS/FAIL-based verification.

## 8. Project Structure

```text
Q06_MUX_4to1/
├── design.v
├── testbench.v
├── README.md
└── dump.vcd
```

## 9. Future Improvements

- Extend the design to support a generalized M-input multiplexer.
- Introduce constrained-random input stimulus.
- Add functional coverage for select combinations and enable behavior.
- Verify additional parameter configurations.

## 10. Summary

This exercise demonstrates the design and verification of an enable-controlled 4:1 multiplexer using parameterized Verilog RTL.

It builds a foundation in combinational hardware design and automated testbench-based verification, both essential skills for digital design and Design Verification engineering.
