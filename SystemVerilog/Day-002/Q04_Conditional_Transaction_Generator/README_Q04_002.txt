# Q04 – Conditional Transaction Generator

## Objective

Develop a SystemVerilog transaction generator using class-based constrained randomization. The generator produces read and write transactions with valid addresses and data according to the transaction type.

## Problem Specification

Create a class named `Transaction_Generator` containing three randomized variables:

| Variable | Data type | Description |
|---|---|---|
| `write` | `bit` | Transaction type: 1 = Write, 0 = Read |
| `addr` | `bit [7:0]` | 8-bit transaction address |
| `data` | `bit [7:0]` | 8-bit transaction data |

### Constraint Requirements

1. **Address Range:** Address must be between `8'h10` and `8'hF0`, inclusive.
2. **Address Alignment:** Address must be aligned to a 4-byte boundary.
3. **Write Transaction:** When `write == 1`, data must be between 1 and 255.
4. **Read Transaction:** When `write == 0`, data must be zero.
5. Generate and display 15 randomized transactions.

## SystemVerilog Implementation

### Class: `Transaction_Generator`

The class uses three randomized variables and four constraints.

| Constraint | Purpose |
|---|---|
| `addr_range` | Restricts address to `8'h10`–`8'hF0`. |
| `align_c` | Ensures address is divisible by 4. |
| `write1_c` | Restricts write transaction data to 1–255. |
| `write0_c` | Forces read transaction data to zero. |

Conditional constraints use `if-else`-style constraint logic to make the data requirements dependent on the transaction type.

### Testbench: `tb`

The testbench:

1. Creates an object of `Transaction_Generator`.
2. Generates 15 randomized transactions using `repeat(15)`.
3. Displays the transaction type, address, and data.
4. Terminates simulation using `$finish`.

## Expected Simulation Behavior

Every generated transaction must satisfy the following conditions:

| Transaction | `write` | Address | Data |
|---|---:|---|---|
| Write | 1 | `10`–`F0`, aligned | `01`–`FF` |
| Read | 0 | `10`–`F0`, aligned | `00` |

Example output (illustrative):

```text
write = 1, addr = 0x40, data = 125
write = 0, addr = 0x84, data = 0
write = 1, addr = 0x10, data = 210
write = 0, addr = 0xF0, data = 0
```

The actual randomized values and transaction types may differ between simulation runs.

## Concepts Learned

- SystemVerilog class-based transaction generation.
- Random variables using `rand`.
- Conditional constraints.
- Multiple-variable constraint relationships.
- Address range restrictions using `inside`.
- Address alignment using modulo arithmetic.
- Transaction-dependent data generation.
- Repeated constrained randomization.

## Verification Notes

The testbench generates and displays 15 transactions.

The output should be inspected to verify:

- Every address is within the specified range.
- Every address is divisible by four.
- Write transactions contain nonzero data.
- Read transactions contain zero data.

**Current limitation:** The testbench does not yet check the return value of `randomize()` or automatically validate each generated transaction.

## Possible Improvements

- Add randomization failure handling.
- Implement automatic transaction-level checks.
- Add a distribution constraint to control the ratio of read and write transactions.
- Extend the generator with additional transaction attributes.

## Tools & Environment

- Language: SystemVerilog
- Simulation: EDA Playground
- Verification approach: Class-based constrained-random transaction generation

## Folder Structure

```text
Q04_Conditional_Transaction_Generator/
├── design.sv
└── README.md
```

---

**VLSI Daily Challenge – Day 02 | SystemVerilog Q04**
