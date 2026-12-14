# Q09 – 4-Request Round-Robin Arbiter

## Overview

Designed and verified a **4-request round-robin arbiter** using Verilog HDL.

The arbiter selects one requester at a time based on a rotating priority scheme. Unlike fixed-priority arbitration, round-robin arbitration distributes access opportunities among requesters, preventing a continuously requesting lower-priority agent from being permanently starved.

## Design Specifications

| Parameter | Description |
|---|---|
| Request inputs | 4 (`req[3:0]`) |
| Grant outputs | 4 (`grant[3:0]`) |
| Clock | Positive-edge triggered |
| Reset | Synchronous, active-high |
| Priority pointer | 2-bit register |
| Arbitration | Combinational |
| Pointer update | Sequential |
| Grant policy | Single requester at a time |

### Priority Pointer Encoding

The 2-bit priority pointer determines which requester receives the highest priority.

| Pointer | Priority order |
|---|---|
| `2'b00` | R0 → R1 → R2 → R3 |
| `2'b01` | R1 → R2 → R3 → R0 |
| `2'b10` | R2 → R3 → R0 → R1 |
| `2'b11` | R3 → R0 → R1 → R2 |

### Arbitration Behavior

1. The arbiter examines requests starting from the current priority pointer.
2. The first active requester in the priority order receives the grant.
3. Only one grant bit can be asserted at a time.
4. If no request is active, `grant = 4'b0000`.
5. After a successful grant, the priority pointer moves to the requester immediately following the actual granted requester.
6. If no requester is granted, the priority pointer remains unchanged.
7. Reset initializes the priority pointer to R0.

### Example: Continuous Requests

When all requesters continuously assert their requests (`req = 4'b1111`), the expected grant sequence is:

| Clock cycle | Grant | Next priority |
|---:|---|---|
| 1 | `0001` (R0) | R1 |
| 2 | `0010` (R1) | R2 |
| 3 | `0100` (R2) | R3 |
| 4 | `1000` (R3) | R0 |
| 5 | `0001` (R0) | R1 |

This demonstrates rotating priority and fair access under continuous contention.

## RTL Architecture

The design consists of two major logic sections:

**1. Combinational Arbitration Logic**

- Uses `always @(*)`.
- Evaluates requests according to the current priority pointer.
- Generates a one-hot grant.
- Defaults to zero grant when no request is active.
- Implements circular priority checking.

**2. Sequential Priority Management**

- Uses `always @(posedge clk)`.
- Implements synchronous active-high reset.
- Updates the priority pointer according to the actual granted requester.
- Retains the previous pointer during idle cycles.

## Verification Methodology

A self-checking SystemVerilog testbench was developed with an independent reference model.

### Reference Model

The testbench maintains its own 2-bit priority pointer and independently calculates the expected grant.

The reference model does not depend on the DUT's internal pointer, allowing independent verification of arbitration behavior.

### Directed Test Scenarios

| Test scenario | Verification objective |
|---|---|
| Reset | Verify pointer initialization |
| No requests | Verify zero grant and pointer retention |
| Individual requests | Verify all four requesters can receive grants |
| All requests active | Verify rotating priority |
| Multiple requests | Verify correct priority selection |
| Idle after successful grant | Verify pointer retention |
| Request after idle | Verify arbitration resumes correctly |
| Reset after arbitration | Verify pointer returns to R0 |

### Randomized Testing

The testbench includes randomized request generation using `$urandom_range(0,15)`.

The intended randomized verification campaign contains 100 request patterns, including idle, single-request, and multiple-request combinations, with occasional reset cycles.

### Automated Checks

The testbench checks:

- Actual grant matches expected grant.
- Grant is zero or one-hot using `$onehot0`.
- No inactive requester receives a grant.
- An active request receives a grant when reset is inactive.
- Reference pointer updates according to the actual winner.
- Reset correctly initializes the reference pointer.

## Simulation Environment

| Tool | Version / Configuration |
|---|---|
| Simulator | Synopsys VCS |
| VCS Version | X-2025.06-SP1_Full64 |
| Language | Verilog HDL / SystemVerilog testbench |
| Simulation timescale | 1 ns / 1 ns |
| Waveform viewer | EPWave |

### Simulation Status

The corrected simulation transcript shows:

- 49 displayed PASS checks.
- Zero displayed grant mismatches.
- Zero displayed one-hot violations.
- Zero displayed inactive-requester grant violations.
- Directed continuous-request rotation passed.
- Reset-related test passed.

**Verification status:** The displayed run passes all 49 reported checks. The complete 100-iteration randomized run and final test summary remain to be confirmed.

The Linux kernel compatibility warning is an environment warning from VCS; it did not prevent compilation or simulation in the displayed run.

## Concepts Practiced

- Round-robin arbitration.
- Fixed-priority versus rotating-priority arbitration.
- Combinational and sequential logic separation.
- Circular priority selection.
- One-hot grant generation.
- Priority pointer management.
- Synchronous reset behavior.
- Independent reference-model development.
- Self-checking testbench design.
- Randomized stimulus generation.
- Clock-edge synchronization and simulation scheduling.
- Fairness and starvation prevention.

## Possible Improvements

- Parameterize the number of requesters.
- Add a `ready` or `acknowledge` handshake.
- Advance the priority pointer only when a grant is accepted.
- Implement a scalable arbitration algorithm for larger requester counts.
- Add SystemVerilog Assertions (SVA).
- Add functional coverage for pointer states, request combinations, and grant transitions.
- Integrate the arbiter into a bus-interconnect verification environment.

## Key Learning

A round-robin arbiter must advance priority based on the **actual granted requester**, not merely increment its previous priority pointer.

This distinction is essential when implementing fair arbitration for shared resources in CPU and SoC interconnects.

---

**Challenge:** VLSI Daily Challenge – Day 06  
**Category:** Verilog RTL Design and Verification  
**Problem:** Q09 – 4-Request Round-Robin Arbiter  
**Status:** RTL implemented; directed simulation passed; full randomized verification pending confirmation.
