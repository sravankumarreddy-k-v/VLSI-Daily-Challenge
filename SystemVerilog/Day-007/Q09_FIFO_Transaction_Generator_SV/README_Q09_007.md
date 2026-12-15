# Q09 – FIFO Transaction Generator

**Day 07 | SystemVerilog | Constrained-Random Verification**

## Overview

Designed and implemented a class-based FIFO transaction generator using SystemVerilog constrained-randomization features.

The generator creates transactions containing an operation type, transaction data, burst length, and a dynamically sized burst-data array.

The objective is to practice transaction-level modeling, conditional constraints, dynamic array randomization, and independent testbench checking — concepts commonly used in semiconductor Design Verification (DV) environments.

> **Scope:** This exercise focuses on transaction generation and constraint verification. It does not implement or verify a FIFO RTL design.

---

## 1. Transaction Class

The `FIFO_Transaction` class contains the following properties:

| Property | Declaration | Description |
|---|---|---|
| `operation` | `rand bit` | 0 = READ, 1 = WRITE |
| `data` | `rand bit [7:0]` | Transaction data |
| `burst_len` | `rand bit [3:0]` | Number of burst elements |
| `burst_data` | `rand bit [7:0] burst_data[]` | Dynamic array containing burst data |
| `transaction_count` | `int` | Tracks successful transactions |

## 2. Constraint Implementation

### Burst Length Constraint

Restricts the burst length to the range 1–8.

```systemverilog
constraint b_len_range {
    burst_len inside {[1:8]};
}
```

### Dynamic Array Size Constraint

Ensures that the number of burst-data elements matches the randomized burst length.

```systemverilog
constraint const1 {
    burst_data.size() == burst_len;
}
```

### Conditional READ Constraint

READ transactions must contain zero transaction data.

```systemverilog
constraint read_const {
    if(operation == 0)
        data == '0;
}
```

### Conditional WRITE Constraint

WRITE transactions must contain non-zero transaction data.

```systemverilog
constraint write_const {
    if(operation == 1)
        data != '0;
}
```

The burst-data elements are randomized automatically because `burst_data` is declared as a random dynamic array.

---

## 3. Testbench Architecture

The testbench performs the following operations:

1. Constructs a `FIFO_Transaction` object using `new()`.
2. Generates 30 randomized transactions.
3. Checks the success of every `randomize()` call.
4. Displays transaction information and individual burst-data elements.
5. Counts READ and WRITE transactions separately.
6. Independently verifies the generated transaction properties.
7. Maintains transaction-level PASS and FAIL counters.
8. Prints the final simulation summary.

### Independent Verification Checks

| Verification condition | Expected behavior |
|---|---|
| Burst length | 1–8 |
| Dynamic array size | Equal to `burst_len` |
| READ transaction | `data == 0` |
| WRITE transaction | `data != 0` |
| Randomization | Must succeed |

A temporary failure flag is used to ensure that each transaction contributes exactly one PASS or FAIL result, regardless of the number of individual checks performed.

---

## 4. Simulation Environment

| Attribute | Details |
|---|---|
| Language | SystemVerilog |
| Simulator | Synopsys VCS |
| VCS Version | X-2025.06-SP1_Full64 |
| Randomized transactions | 30 |
| Dynamic array | Supported |
| Verification approach | Constraint-based generation + independent checking |

### Simulation Command

```bash
vcs -full64 -licqueue -timescale=1ns/1ns \
    +vcs+flush+all +warn=all -sverilog \
    design.sv testbench.sv

./simv +vcs+lic+wait
```

---

## 5. Simulation Results

**Observed VCS simulation results:**

| Metric | Result |
|---|---:|
| Total transactions generated | 30 |
| Successful randomizations | 30 |
| Randomization failures | 0 |
| Transactions passed | 30 |
| Transactions failed | 0 |
| WRITE transactions | 30 |
| READ transactions | 0 |

### Result

**30/30 transactions passed all implemented independent checks.**

All generated burst lengths were within the specified range, and the dynamic array sizes matched their corresponding burst lengths.

All observed WRITE transactions contained non-zero transaction data.

**Verification limitation:** The observed random sequence generated only WRITE transactions. Therefore, the READ conditional constraint was not exercised during this simulation. A future improvement is to add weighted operation randomization to encourage both READ and WRITE scenarios.

The Linux kernel compatibility warning reported by VCS did not prevent compilation or simulation.

---

## 6. SystemVerilog Concepts Practiced

- Class-based transaction modeling
- Object construction using `new()`
- Random variables using `rand`
- Constraint blocks
- Conditional constraints (`if`)
- Range constraints using `inside`
- Dynamic arrays
- Dynamic array sizing using `size()`
- Constrained-random array generation
- Class methods and `foreach`
- Independent testbench checking
- Transaction-level PASS/FAIL accounting
- VCS compilation and simulation

---

## 7. Interview Discussion Points

1. What is the difference between fixed-size and dynamic arrays?
2. How does `size()` work for a dynamic array?
3. How can a dynamic array's size be constrained during randomization?
4. What happens when a randomization constraint cannot be satisfied?
5. What is the difference between `rand` and `randc`?
6. How do conditional constraints work?
7. Why should a testbench independently verify randomized transactions?
8. Does a `dist` constraint guarantee an exact distribution?
9. Why is transaction-level modeling useful in Design Verification?

---

## 8. Possible Improvements

- Add weighted READ/WRITE operation distribution.
- Exercise both conditional transaction paths.
- Introduce burst-data pattern constraints.
- Add transaction IDs for tracking.
- Integrate the generator with a FIFO driver and monitor in a future verification environment.
- Extend the environment with a scoreboard when the required concepts are learned.

---

## 9. Key Takeaway

This exercise demonstrates how SystemVerilog classes and constraints can be used to generate structured, randomized transactions with dynamically sized data.

It establishes a foundation for more advanced Design Verification topics such as generator-driver communication, scoreboards, functional coverage, and reusable verification environments.

**Status:** RTL-independent transaction generator implemented, compiled, simulated, and passed all 30 observed transaction checks.
