# SV Q07 – Constrained-Random PIPO Transaction Generator

## 1. Overview

This project focuses on developing a class-based constrained-random stimulus generator for a Parallel-In Parallel-Out (PIPO) register using SystemVerilog.

Unlike combinational logic, a PIPO register is a sequential circuit whose output depends on its previous stored state, clock edge, reset, and load control.

The objective is to generate randomized sequential input transactions and verify the register behavior using an expected-value model.

This exercise introduces an important Design Verification concept: **reference-based checking of sequential hardware behavior.**

## 2. Design Under Verification

The DUT is a parameterized PIPO register with:

- Positive-edge-triggered clock.
- Synchronous active-high reset.
- Load enable.
- 8-bit parallel input.
- 8-bit registered output.

### Functional Specification

At every positive clock edge:

1. If `rst=1`, clear the register output.
2. Else if `load=1`, capture the input data.
3. Otherwise, retain the previous output.

### Control Priority

`Reset > Load > Hold`

| Reset | Load | Expected Register Behavior |
|---|---|---|
| 1 | X | Clear output to zero |
| 0 | 1 | Capture `data_in` |
| 0 | 0 | Retain previous value |

## 3. SystemVerilog Class Architecture

A class named `PIPO_Transaction` represents a randomized input transaction.

### Class Properties

| Property | Type | Description |
|---|---|---|
| `rst` | `rand bit` | Reset control |
| `load` | `rand bit` | Load enable |
| `data_in` | `rand bit [7:0]` | Parallel input data |

### Constraint Specifications

**1. Reset distribution**

| Reset value | Weight |
|---|---:|
| 0 | 95 |
| 1 | 5 |

**2. Load distribution**

| Load value | Weight |
|---|---:|
| 1 | 70 |
| 0 | 30 |

**3. Input data**

The input data can take any 8-bit unsigned value from 0 to 255.

## 4. Randomized Stimulus Generation

The testbench creates an object of `PIPO_Transaction` and generates 50 randomized transactions.

Each generated transaction is checked for successful randomization before being applied to the DUT.

The randomized values are applied at the falling edge of the clock to avoid race conditions with the positive-edge-triggered DUT.

The register output is checked after the next rising edge, allowing sequential updates to complete.

## 5. Reference-Based Verification

A major part of this exercise is maintaining an independent expected-value variable in the testbench.

The expected register state follows the same functional specification:

| Condition | Expected State Update |
|---|---|
| Reset asserted | Expected value becomes zero |
| Reset inactive and load asserted | Expected value becomes `data_in` |
| Reset inactive and load inactive | Expected value remains unchanged |

The expected value is compared with the actual DUT output using case inequality (`!==`).

This allows the testbench to detect mismatches, including unknown (`X`) and high-impedance (`Z`) values.

**Why this matters:** A sequential DUT cannot be verified correctly by examining only the current input values. The testbench must maintain and track the expected stored state across clock cycles.

## 6. Verification Scenarios

The verification environment includes:

1. Randomized reset, load, and input-data transactions.
2. Register reset behavior.
3. Parallel data capture.
4. Hold behavior when loading is disabled.
5. Reset priority when reset and load are asserted together.
6. Correct register operation after reset release.

Directed tests are included for important corner cases because constrained-random generation does not guarantee that every possible scenario occurs within 50 transactions.

## 7. Verification Statistics

The testbench maintains:

| Metric | Purpose |
|---|---|
| Total transactions | Number of generated transactions |
| Reset transactions | Number of reset assertions |
| Load transactions | Number of active load operations without reset |
| Hold transactions | Number of cycles with reset and load inactive |
| PASS count | Successful output comparisons |
| FAIL count | Failed output comparisons |

The final simulation summary reports the verification results.

## 8. Clocking Strategy

The testbench follows a deliberate timing strategy:

- **Negative clock edge:** Apply randomized input stimulus.
- **Positive clock edge:** DUT samples reset, load, and data.
- **After the positive edge:** Compare actual and expected register outputs.

This prevents testbench stimulus from racing with the DUT's sequential logic.

## 9. Key SystemVerilog Concepts

- Class-based stimulus generation.
- Randomized class properties.
- Distribution constraints using `dist`.
- Randomization failure checking.
- Sequential hardware verification.
- Reference-value tracking.
- Expected-versus-actual comparisons.
- Clock synchronization.
- Directed and constrained-random stimulus.
- Reset priority and hold behavior.

## 10. Project Structure

```text
Q07_PIPO_Transaction_Generator/
├── design.sv
├── testbench.sv
└── README.md
```

## 11. Future Improvements

- Extend the verification environment to 16-bit and 32-bit configurations.
- Introduce functional coverage for reset, load, and hold conditions.
- Add assertions to check sequential behavior.
- Develop reusable transaction generation and checking components.
- Progress toward a structured SystemVerilog verification environment.

## 12. Summary

This exercise introduces constrained-random verification of sequential hardware using SystemVerilog classes and an independent expected-value model.

It strengthens understanding of randomized stimulus generation, sequential state tracking, clock synchronization, and self-checking testbenches.

These concepts are fundamental to professional Design Verification workflows and provide a stepping stone toward more advanced verification methodologies.
