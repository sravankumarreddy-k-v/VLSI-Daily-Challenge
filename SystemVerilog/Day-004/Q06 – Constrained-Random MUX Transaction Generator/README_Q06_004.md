# SV Q06 – Constrained-Random MUX Transaction Generator

## 1. Overview

This project focuses on developing a class-based constrained-random transaction generator using SystemVerilog.

The generator produces randomized input transactions for a 4:1 multiplexer with an enable control signal.

The objective is to move beyond manually written test vectors and explore how constrained-random stimulus can generate diverse input combinations for functional verification.

The generated transactions contain four input data values, a select signal, and an enable control.

## 2. Design Under Verification

The DUT is a parameterized 4:1 multiplexer with enable functionality.

### Functional Specification

- Four 8-bit input channels.
- A 2-bit select signal.
- An active-high enable signal.
- An 8-bit output.

| Enable | Select | Expected Output |
|---|---|---|
| 0 | XX | `8'h00` |
| 1 | 00 | `in[0]` |
| 1 | 01 | `in[1]` |
| 1 | 10 | `in[2]` |
| 1 | 11 | `in[3]` |

## 3. SystemVerilog Class Architecture

A class named `MUX_Transaction` is used to represent a randomized MUX transaction.

### Class Properties

| Property | Type | Description |
|---|---|---|
| `in[4]` | `rand bit [7:0]` array | Four randomized input values |
| `sel` | `rand bit [1:0]` | Randomized selection signal |
| `en` | `rand bit` | Randomized enable signal |

### Constraint Specifications

**1. Input data constraints**

Each input is an 8-bit value, allowing the full unsigned range from 0 to 255.

**2. Enable distribution**

The enable signal uses a weighted distribution:

| Enable value | Weight |
|---|---:|
| 1 | 80 |
| 0 | 20 |

**3. Select constraints**

All four selection combinations are legal:

- `2'b00`
- `2'b01`
- `2'b10`
- `2'b11`

The input data is not restricted to predefined patterns.

## 4. Randomization Strategy

The testbench creates an object of `MUX_Transaction` and generates 50 randomized transactions.

Each randomization operation is checked for success before the generated transaction is used.

The testbench displays:

- Four randomized input values.
- Select signal.
- Enable signal.
- Expected MUX output.

The expected output is calculated independently from the DUT selection behavior.

## 5. Verification and Statistics

The testbench maintains transaction statistics.

| Metric | Purpose |
|---|---|
| Total transactions | Number of generated transactions |
| Enabled transactions | Number of transactions with `en=1` |
| Disabled transactions | Number of transactions with `en=0` |
| Select 00 count | Usage of input channel 0 |
| Select 01 count | Usage of input channel 1 |
| Select 10 count | Usage of input channel 2 |
| Select 11 count | Usage of input channel 3 |

The statistics help observe the distribution of randomized stimulus.

**Important:** Weighted randomization controls the probability of selecting values. It does not guarantee an exact 80:20 ratio in every batch of 50 transactions.

## 6. Key SystemVerilog Concepts

- Class-based programming.
- Object creation and method invocation.
- `rand` properties.
- Constraint blocks.
- Distribution constraints using `dist`.
- Randomization using `randomize()`.
- Randomization failure checking.
- Transaction generation.
- Expected-output calculation.
- Stimulus distribution analysis.

## 7. Project Structure

```text
Q06_MUX_Transaction_Generator/
├── design.sv
├── testbench.sv
└── README.md
```

## 8. Future Improvements

- Introduce additional data distribution constraints.
- Analyze randomized transaction distributions over larger sample sizes.
- Introduce functional coverage for select and enable combinations.
- Extend the generator into a reusable transaction-based verification environment.

## 9. Summary

This exercise introduces constrained-random transaction generation for combinational hardware verification.

It develops an understanding of SystemVerilog classes, randomized properties, distribution constraints, and stimulus statistics.

These concepts provide a foundation for building scalable, reusable verification environments for digital hardware.
