# SV Day 03 – Q05: Weighted Random Memory Transaction Generator

## 1. Project Overview

This project implements a **constrained-random memory transaction generator** using SystemVerilog classes.

The generator produces randomized read and write transactions with configurable probability weights. Each transaction contains a write control bit, an address, and data.

SystemVerilog constraints ensure that the generated transactions follow the specified address, alignment, and data rules.

The testbench generates 20 transactions, displays their details, and tracks the number of read and write operations.

## 2. Objectives

- Understand class-based constrained randomization.
- Generate weighted read and write transactions.
- Apply address range and alignment constraints.
- Implement conditional constraints based on transaction type.
- Use `randomize()` to generate legal transactions.
- Track transaction statistics in a testbench.
- Perform basic self-checking of generated addresses.

## 3. Transaction Specification

| Parameter | Specification |
|---|---|
| Transaction type | Read / Write |
| Write probability weight | 70 |
| Read probability weight | 30 |
| Address width | 8 bits |
| Data width | 8 bits |
| Address range | `0x10` to `0xF0` |
| Address alignment | 4-byte aligned |
| Write data | 1 to 255 |
| Read data | 0 |
| Number of transactions | 20 |

**Note:** The 70:30 distribution represents probability weights, not a guarantee of exactly 14 writes and 6 reads in every batch of 20 transactions.

## 4. Class Architecture

The class `Memory_Transaction_Generator` contains three randomized properties:

| Variable | Type | Description |
|---|---|---|
| `write` | `rand bit` | Selects read or write operation |
| `addr` | `rand bit [7:0]` | Memory address |
| `data` | `rand bit [7:0]` | Transaction data |

### Constraint 1: Weighted Transaction Distribution

```systemverilog
constraint weight_dis {
    write dist {1 := 70, 0 := 30};
}
```

This gives write transactions a weight of 70 and read transactions a weight of 30.

### Constraint 2: Address Range

```systemverilog
constraint addr_range {
    addr inside {[8'h10:8'hF0]};
}
```

Restricts generated addresses to the inclusive range `0x10`–`0xF0`.

### Constraint 3: Address Alignment

```systemverilog
constraint align_cons {
    addr % 4 == 0;
}
```

Ensures every generated address is divisible by four.

Examples of legal addresses:

- `0x10`
- `0x24`
- `0x80`
- `0xF0`

### Constraint 4: Conditional Data Generation

```systemverilog
constraint data_c {
    if (write)
        data inside {[1:255]};
    else
        data == 0;
}
```

The generated data depends on the transaction type.

| Write | Operation | Data condition |
|---|---|---|
| 1 | Write | 1–255 |
| 0 | Read | Exactly 0 |

This demonstrates conditional constraint implementation in SystemVerilog.

## 5. Testbench Implementation

The testbench performs the following operations:

1. Creates an object of `Memory_Transaction_Generator`.
2. Initializes write and read counters.
3. Generates 20 randomized transactions using `randomize()`.
4. Checks whether randomization succeeds.
5. Displays transaction type, address, and data.
6. Counts read and write transactions.
7. Checks address alignment.
8. Displays the final transaction counts.

### Randomization

```systemverilog
if (M.randomize()) begin
    // Process generated transaction
end
else begin
    $display("Randomization failed!!");
end
```

The return value of `randomize()` indicates whether a valid solution was found for the constraints.

### Transaction Counting

```systemverilog
if (M.write == 1)
    count_w += 1;
else
    count_r += 1;
```

The counters track the number of generated write and read transactions.

### Address Alignment Check

```systemverilog
if (M.addr % 4 == 0)
    $display("PASS: Address is aligned");
else
    $display("ERROR: Address is not aligned");
```

This check verifies the alignment property of each generated address.

## 6. Expected Output Format

The actual values and transaction distribution will vary between simulation runs.

Example output format:

```text
write = 1, address = 24, data = 125
Randomization of Memory Transaction Generator is Successful
PASS: Address is aligned

write = 0, address = 80, data = 0
Randomization of Memory Transaction Generator is Successful
PASS: Address is aligned

...

count_w = <generated write count>
count_r = <generated read count>
```

The example illustrates the output format, not a claimed simulation transcript.

## 7. Concepts Learned

- SystemVerilog classes and object creation.
- `rand` variables and constrained randomization.
- `dist` constraint for weighted distributions.
- `inside` operator for range constraints.
- Modulo operator for address alignment.
- Conditional constraints using `if-else`.
- Randomization success checking.
- Testbench counters and transaction statistics.
- Basic self-checking testbench logic.

## 8. Current Verification Scope and Limitations

The current testbench performs basic checks and transaction counting.

The address alignment check verifies one generated property. However, the testbench does not yet independently check every constraint, such as address range and conditional data validity.

The project does not currently implement:

- A memory model or memory DUT.
- A reference model or scoreboard.
- Functional coverage.
- Assertions or SystemVerilog Assertions (SVA).
- Guaranteed exact read/write counts.

These are potential future improvements, not implemented features.

## 9. Project Structure

```text
SystemVerilog/
└── Day-003/
    └── Q05_Weighted_Memory_Transaction_Generator/
        └── design.sv
```

The class and testbench are implemented together in `design.sv`.

## 10. Project Outcome

Successfully developed a class-based weighted random memory transaction generator using SystemVerilog.

The exercise demonstrates how constrained randomization can generate legal transactions while controlling operation probabilities and enforcing transaction-specific rules.

**Key takeaway:** Constrained randomization generates stimulus; verification checks whether the generated stimulus satisfies the intended specification.
