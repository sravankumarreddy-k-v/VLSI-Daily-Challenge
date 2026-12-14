# Q08 – Constrained-Random Packet Generator with Checksum

## Overview

Develop a constrained-random packet generator using SystemVerilog classes.

The generator creates packets with randomized payload data and variable packet lengths. It calculates an 8-bit checksum automatically using the `post_randomize()` callback.

This challenge focuses on transaction modeling, constrained randomization, array constraints, derived fields, and independent verification.

## Design Specifications

### Transaction Class

Class name: `Packet_Transaction`

| Member | Type | Description |
|---|---|---|
| `length` | `rand bit [3:0]` | Number of valid payload bytes |
| `payload` | `rand bit [7:0] payload[8]` | Eight-byte payload array |
| `checksum` | `bit [7:0]` | Calculated checksum |

### Randomization Constraints

**1. Packet Length**

- Valid packet length: 1 to 8 bytes.
- Length must never be zero or exceed the payload capacity.

**2. Payload Generation**

- Randomize all eight payload array elements.
- Only the first `length` elements represent valid packet data.
- All unused payload positions must contain zero.

**3. Checksum Calculation**

The checksum is calculated using the sum of all valid payload bytes, truncated to 8 bits.

\[
Checksum = \left(\sum_{i=0}^{length-1} payload[i]\right)\bmod 256
\]

The checksum is a non-random variable because its value must be derived from the randomized packet contents.

## post_randomize() Method

The `post_randomize()` callback automatically executes after a successful `randomize()` operation.

Its responsibility is to:

1. Read the randomized packet length.
2. Sum only the valid payload bytes.
3. Calculate the checksum.
4. Store the result in the checksum variable.

This avoids manually calculating the checksum after every randomization call.

## Testbench Requirements

Generate at least 20 randomized packets.

For every packet:

1. Call `randomize()` and check its return status.
2. Display the packet length.
3. Display all eight payload positions.
4. Display the generated checksum.
5. Independently calculate the expected checksum in the testbench.
6. Compare the generated and expected checksums.
7. Verify that all unused payload positions are zero.
8. Print PASS or FAIL for each packet.

### Expected Verification Checks

| Verification | Expected behavior |
|---|---|
| Packet length | Between 1 and 8 |
| Valid payload bytes | Randomized |
| Unused payload bytes | Zero |
| Checksum | Matches independent calculation |
| Randomization | Successful |
| Number of packets | At least 20 |

## Verification Methodology

The testbench should independently calculate the checksum rather than relying on the class's `post_randomize()` implementation.

This is important because using the same calculation in both the generator and checker could reproduce the same bug and incorrectly report a passing result.

The testbench should maintain separate counters for:
- Total packets generated.
- Successfully verified packets.
- Failed packets.
- Randomization failures.

## Concepts Practiced

- SystemVerilog classes.
- Random variables using `rand`.
- Packed and unpacked data types.
- Fixed-size unpacked arrays.
- Array constraints using `foreach`.
- Conditional and range constraints.
- Derived transaction fields.
- `post_randomize()` callback.
- Checksum calculation.
- Independent reference-model verification.
- Self-checking testbench development.

## Interview Questions

1. What is the purpose of `post_randomize()`?
2. When is `post_randomize()` automatically called?
3. What is the difference between `pre_randomize()` and `post_randomize()`?
4. Why is checksum declared as a non-random variable?
5. Why should unused payload positions be constrained to zero?
6. How can a checksum be independently verified in a testbench?
7. What happens if `randomize()` fails?
8. What is the difference between a packed array and an unpacked array?
9. Why is checksum truncation performed modulo 256?
10. What are the advantages of transaction-level randomization in protocol verification?

## Possible Improvements

- Add packet types and packet identifiers.
- Introduce header fields and payload metadata.
- Add different checksum algorithms.
- Add weighted distributions for packet lengths.
- Introduce controlled corruption to test checksum error detection.
- Add functional coverage for packet lengths and payload patterns.
- Integrate the packet generator into a protocol verification environment.
- Extend the generator into a reusable UVM sequence item.

## Key Learning

A verification transaction should distinguish between randomized input fields and derived fields.

The packet length and payload are randomized, while the checksum is calculated from those randomized values using `post_randomize()`.

Independent checking ensures that the generated checksum is actually correct.

---

**Challenge:** VLSI Daily Challenge – Day 06  
**Category:** SystemVerilog Constrained-Random Verification  
**Problem:** Q08 – Packet Generator with Checksum  
**Status:** Challenge specification documented; implementation and simulation results pending.

