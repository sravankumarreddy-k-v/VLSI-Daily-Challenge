# V Q08 – 8:3 Priority Encoder with Valid Output

## 1. Overview

This project implements an **8-input to 3-bit priority encoder** using Verilog HDL.

A priority encoder converts multiple request inputs into a binary output representing the highest-priority active input. When multiple inputs are asserted simultaneously, the encoder selects the input with the highest priority.

The design uses a fixed priority scheme in which `in[7]` has the highest priority and `in[0]` has the lowest priority.

A `valid` output indicates whether at least one input request is active.

## 2. Design Specifications

| Parameter | Specification |
|---|---|
| Module name | `Priority_Encoder_8to3` |
| Number of inputs | 8 |
| Encoded output width | 3 bits |
| Priority | Highest index first |
| Priority order | `in[7] > in[6] > ... > in[0]` |
| Valid output | 1 when any input is active |
| Design type | Combinational logic |
| HDL | Verilog |

### Interface

| Signal | Direction | Width | Description |
|---|---|---:|---|
| `in` | Input | 8 bits | Request inputs |
| `out` | Output | 3 bits | Binary encoded priority input |
| `valid` | Output | 1 bit | Indicates an active request |

## 3. Priority Encoding Table

The encoder always selects the highest-priority active input.

| Input condition | Encoded output | Valid |
|---|---|---|
| `in[7] = 1` | `111` | 1 |
| `in[7:6] = 01` | `110` | 1 |
| Highest active input is `in[5]` | `101` | 1 |
| Highest active input is `in[4]` | `100` | 1 |
| Highest active input is `in[3]` | `011` | 1 |
| Highest active input is `in[2]` | `010` | 1 |
| Highest active input is `in[1]` | `001` | 1 |
| Only `in[0]` is active | `000` | 1 |
| All inputs are inactive | `000` | 0 |

**Note:** The output `000` can represent either an active request at `in[0]` or no active requests. The `valid` signal distinguishes these two conditions.

## 4. Priority Logic

The design must follow this priority:

1. Check `in[7]`.
2. If inactive, check `in[6]`.
3. Continue checking inputs in descending order.
4. If all inputs are inactive, set `out = 3'b000` and `valid = 0`.

A combinational priority `if-else` structure is suitable for implementing this behavior.

All outputs must be assigned for every possible input condition to avoid unintended latch inference.

## 5. Verification Strategy

The testbench is designed to verify both normal encoding behavior and priority resolution.

### Directed Test Cases

- All inputs inactive.
- Each of the eight inputs asserted individually.
- Multiple simultaneous requests.
- All inputs asserted simultaneously.
- Priority conflicts between high- and low-order inputs.

### Randomized Testing

At least 20 randomized input combinations are applied to exercise different request patterns.

### Self-Checking Verification

The testbench independently determines the expected encoded output and valid status.

The actual DUT outputs are compared against the expected values using case inequality (`!==`).

PASS and FAIL counters are maintained, followed by a final verification summary.

## 6. Key Concepts Practiced

- Combinational logic design.
- Priority encoding.
- Binary encoding of request signals.
- Priority resolution.
- Validity indication.
- Complete assignment and latch avoidance.
- Self-checking testbench development.
- Directed and randomized verification.
- Expected-value calculation.

## 7. Project Structure

```text
Q08_Priority_Encoder/
│
├── design.v
├── testbench.v
└── README.md
```

## 8. Possible Future Improvements

- Parameterized priority encoder.
- Configurable priority direction.
- Cascaded priority encoder architecture.
- Valid-ready interface for request handling.
- SystemVerilog assertions for priority behavior.

## 9. Learning Outcome

This exercise develops an understanding of priority-based combinational logic and its verification.

Priority encoders are useful in interrupt controllers, arbitration logic, request-selection circuits and other digital systems where multiple requests may arrive simultaneously.

**Verification status:** To be updated after successful simulation and review of the actual testbench results.
