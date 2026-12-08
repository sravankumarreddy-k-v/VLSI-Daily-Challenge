# Verilog Daily Challenge – Day 001

## Overview

Day 001 focuses on fundamental Verilog design concepts, sequential logic, finite state machines (FSMs), and testbench development.

**Challenges completed:** 2

| No. | Problem | Concepts |
|---|---|---|
| 01 | Parameterized Synchronous Up/Down Counter | Sequential logic, counters, Boolean equations, parameterization |
| 02 | Overlapping Mealy Sequence Detector (1011) | FSM, Mealy machine, state transitions, overlapping detection |

---

# Q01 – Parameterized Synchronous Up/Down Counter

## Problem Statement

Design a parameterized synchronous up/down counter using Verilog.

### Requirements

- Default counter width: 8 bits.
- Support parameterized counter width.
- Synchronous active-high reset.
- Enable signal to control counting.
- Direction control:
  - `m = 1`: Up counting.
  - `m = 0`: Down counting.
- Hold the previous count when enable is low.
- Implement the counter using D flip-flops and Boolean equations.

## Design Explanation

The counter uses a D flip-flop-based sequential architecture.

Each flip-flop stores one bit of the current count.

### Counting Logic

For the least significant bit:

`D[0] = ~Q[0]`

For higher-order bits:

`D[i] = Q[i] ^ toggle_condition`

The toggle condition depends on the counting direction:

- **Up counting:** A bit toggles when all lower-order bits are 1.
- **Down counting:** A bit toggles when all lower-order bits are 0.

The general equation is:

`D[i] = Q[i] ^ (m ? (&Q[i-1:0]) : (~|Q[i-1:0]))`

The enable signal determines whether the counter updates or holds its previous value. The synchronous reset has priority over normal counting.

## Testbench Explanation

The testbench verifies:

- Synchronous reset operation.
- Up-counting sequence.
- Down-counting sequence.
- Overflow during up counting.
- Underflow during down counting.
- Hold operation when enable is low.
- Counting resumes when enable becomes high.
- Different counter widths using parameterized instances.

Waveforms are used to observe and verify the counter behavior.

## Tips and Possible Improvements

1. Add a fully self-checking testbench using expected-count comparisons.
2. Test reset assertion at different clock cycles.
3. Test multiple parameter values, including WIDTH = 1.
4. Verify overflow and underflow for different widths.
5. Explore implementation using behavioral RTL and compare it with the Boolean-equation approach.
6. Check synthesis results to understand the hardware generated.

---

# Q02 – Overlapping Mealy Sequence Detector (1011)

## Problem Statement

Design a Mealy finite state machine that detects the overlapping binary sequence `1011`.

### Requirements

- Detect the input sequence `1011`.
- Use a Mealy FSM architecture.
- Support overlapping sequence detection.
- Use synchronous state transitions based on the clock.
- Generate the detection output when the final input bit completes the sequence.

## Design Explanation

The design uses four states:

| State | Meaning |
|---|---|
| S0 | No matching bits |
| S1 | Detected `1` |
| S2 | Detected `10` |
| S3 | Detected `101` |

### State Transitions

- **S0:** Input 0 → S0; Input 1 → S1.
- **S1:** Input 0 → S2; Input 1 → S1.
- **S2:** Input 0 → S0; Input 1 → S3.
- **S3:** Input 0 → S2; Input 1 → S1, with detection.

### Output Logic

The Mealy output is:

`out = (present_state == S3) && in`

The output becomes high when the FSM is in S3 and the current input is 1, completing the sequence `1011`.

Because the FSM preserves useful partial matches, it can detect overlapping sequences.

## Testbench Explanation

The testbench provides a clock and reset, then applies a serial input stream.

The test sequence includes:

`1011011001011`

The stream contains three occurrences of `1011`, including overlapping detections.

The output is monitored using `$monitor`, and waveform dumping is used to inspect state and output behavior.

## Tips and Possible Improvements

1. Add a self-checking testbench to automatically verify detection pulses.
2. Test consecutive overlapping sequences such as `1011011`.
3. Test sequences with no valid detection.
4. Add a separate output register if a registered detection pulse is required.
5. Compare Mealy and Moore FSM implementations.
6. Explore different state encodings, such as binary and one-hot encoding.

---

## Day 001 Learning Outcomes

By completing these challenges, the following concepts were practiced:

- Parameterized RTL design.
- Sequential logic and D flip-flops.
- Boolean equations for counters.
- Synchronous reset and enable control.
- FSM design and state transitions.
- Mealy machine output logic.
- Overlapping sequence detection.
- Verilog testbench development.
- Waveform-based functional verification.

**Next Goal:** Gradually improve testbench quality, edge-case coverage, and RTL coding efficiency.

