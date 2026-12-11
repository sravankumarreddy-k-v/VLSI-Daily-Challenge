# V07 – Parameterized PIPO Register with Synchronous Reset and Load Enable

## 1. Overview

This project implements a **Parallel-In Parallel-Out (PIPO) Register** using Verilog HDL.

A PIPO register is a sequential digital circuit that stores a multi-bit data word and makes the stored data available at its output.

Unlike a combinational circuit, a register updates its stored value only at a specified clock edge.

The design incorporates:
- Synchronous active-high reset.
- Load enable control.
- Parameterized data width.
- Positive-edge-triggered operation.

## 2. Design Specifications

| Parameter / Signal | Description |
|---|---|
| `WIDTH` | Register width (default: 8 bits) |
| `clk` | Positive-edge-triggered clock |
| `rst` | Synchronous active-high reset |
| `load` | Register load enable |
| `data_in` | Parallel input data |
| `data_out` | Parallel registered output |

### Functional Behavior

At every positive edge of the clock:

1. If `rst = 1`, clear the register output to zero.
2. If `rst = 0` and `load = 1`, capture `data_in`.
3. If `rst = 0` and `load = 0`, retain the previous output.

**Control priority:**

`Reset > Load > Hold`

## 3. Functional Truth Table

| `rst` | `load` | Next State of `data_out` |
|---|---|---|
| 1 | X | All zeros |
| 0 | 1 | `data_in` |
| 0 | 0 | Previous value |

Here, X represents a don't-care condition.

## 4. RTL Architecture

The design uses an edge-triggered sequential block:

```verilog
always @(posedge clk)
```

### Important RTL Concepts

- **Positive-edge triggering:** The register samples its input at the rising edge of the clock.
- **Synchronous reset:** Reset takes effect only at the active clock edge.
- **Load enable:** Data is captured only when the load signal is asserted.
- **Hold operation:** The stored value remains unchanged when loading is disabled.
- **Non-blocking assignments (`<=`):** Used for sequential state updates.

The design uses a parameterized width, allowing the register size to be configured without changing its fundamental RTL logic.

## 5. Verification Strategy

A self-checking testbench was developed to verify the sequential behavior of the PIPO register.

The testbench separates stimulus generation and output checking to avoid race conditions.

### Clocking Strategy

- Clock period: 10 simulation time units.
- Input stimulus is applied at the falling edge.
- Output is checked 1 time unit after the rising edge.

This ensures that the DUT's non-blocking assignments have completed before the output is sampled.

### Test Scenarios

| Test Case | Description |
|---|---|
| Case 1 | Verify synchronous reset operation |
| Case 2 | Load different parallel data patterns (`AA`, `55`, `FF`, `00`) |
| Case 3 | Verify output retention when load is disabled |
| Case 4 | Change input data while load is disabled and verify output stability |
| Case 5 | Assert reset and load simultaneously to verify reset priority |
| Case 6 | Verify normal data loading after reset is released |

## 6. Self-Checking Testbench

The testbench uses a checking task to compare the expected register value with the actual DUT output.

```systemverilog
if (data_out !== expected) begin
    count_f++;
end
else begin
    count_p++;
end
```

The testbench also includes:

- PASS and FAIL counters.
- Timestamped verification messages.
- Final simulation status.
- VCD waveform generation.

## 7. Key Concepts Learned

- Sequential logic design.
- Parallel-In Parallel-Out registers.
- Clock-edge-triggered storage.
- Synchronous reset implementation.
- Load enable and hold behavior.
- Reset priority.
- Non-blocking assignments.
- Testbench race-condition avoidance.
- Self-checking verification methodology.

## 8. Project Structure

```text
Q07_PIPO_Register/
├── design.v
├── testbench.v
├── README.md
└── dump.vcd
```

## 9. Future Improvements

- Verify additional data widths, such as 16-bit and 32-bit configurations.
- Introduce constrained-random stimulus.
- Add functional coverage for reset, load, and hold conditions.
- Explore SVA-based temporal assertions after learning SystemVerilog Assertions.

## 10. Summary

This exercise demonstrates the design and verification of a parameterized PIPO register with synchronous reset and load enable.

It strengthens understanding of sequential hardware behavior, clocking discipline, reset priority, and self-checking verification.

These concepts form the foundation for more complex sequential components used in digital datapaths, processors, and SoC designs.
