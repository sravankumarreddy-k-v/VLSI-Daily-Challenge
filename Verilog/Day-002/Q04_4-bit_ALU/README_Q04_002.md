# V04 – 4-bit Arithmetic Logic Unit (ALU)

## 1. Problem Statement

Design a 4-bit Arithmetic Logic Unit (ALU) using Verilog HDL.

The ALU must perform eight different arithmetic and logical operations based on a 3-bit selection input.

The design must also generate:

- A carry-out flag for addition.
- A zero flag indicating whether the 4-bit result is zero.

The ALU is implemented using combinational logic and a `case` statement.

## 2. Design Specifications

### Input Signals

| Signal | Width | Description |
|---|---:|---|
| `A` | 4 bits | First operand |
| `B` | 4 bits | Second operand |
| `sel` | 3 bits | Operation selector |

### Output Signals

| Signal | Width | Description |
|---|---:|---|
| `out` | 4 bits | ALU result |
| `Cout` | 1 bit | Carry-out flag |
| `zeroflag` | 1 bit | Indicates a zero result |

## 3. ALU Operation Table

The ALU supports eight operations.

| `sel` | Operation | Description |
|---|---|---|
| `000` | Addition | `A + B` |
| `001` | Subtraction | `A - B` |
| `010` | AND | `A & B` |
| `011` | OR | `A \| B` |
| `100` | XOR | `A ^ B` |
| `101` | NOT | `~A` |
| `110` | Left Shift | `A << 1` |
| `111` | Right Shift | `A >> 1` |

## 4. Working Principle

The ALU is a combinational circuit.

Whenever an input or the operation selector changes, the output is recalculated.

### Addition

A 5-bit temporary register is used to preserve the carry generated during 4-bit addition.

The operands are zero-extended before addition:

`temp = {1'b0,A} + {1'b0,B}`

- `out = temp[3:0]`
- `Cout = temp[4]`

### Subtraction

The ALU performs 4-bit subtraction:

`out = A - B`

The result is represented using 4 bits, so negative results wrap around modulo 16.

### Logical Operations

The ALU performs bitwise AND, OR, XOR and NOT operations.

### Shift Operations

- Left shift moves all bits of A one position to the left.
- Right shift moves all bits of A one position to the right.

Both operations produce a 4-bit result.

## 5. Flag Generation

### Carry-out Flag

The carry-out flag is extracted from the fifth bit of the temporary addition result.

It is zero for all operations other than addition.

### Zero Flag

The zero flag is set whenever the final 4-bit ALU output equals zero.

`zeroflag = (out == 4'b0000)`

The flag is evaluated after the selected operation, so it applies to all eight operations.

## 6. RTL Design Explanation

The ALU uses:

- An `always @(*)` block for combinational logic.
- A `case(sel)` statement to select the operation.
- A 5-bit temporary register for addition.
- Default assignments for all outputs and the temporary register.
- Common zero-flag calculation after the case statement.

Default assignments ensure that all signals receive values during every execution of the combinational block, preventing unintended latch inference.

## 7. Testbench Explanation

The testbench instantiates the ALU and applies input combinations to verify its functionality.

### Directed Testing

The testbench applies eight sequential operation selectors, covering all ALU operations.

### Random Testing

After directed stimulus, random values are generated for:

- Operand A: 0–15.
- Operand B: 0–15.
- Selector: 0–7.

This provides additional input combinations for simulation.

### Monitoring and Waveform Generation

The testbench uses:

- `$monitor` to observe input and output changes.
- `$dumpfile` to create a VCD waveform file.
- `$dumpvars` to record simulation signals.

## 8. Verification Results

Simulation demonstrates that all eight operation selectors are exercised and the ALU output responds to changing inputs.

The carry-out and zero flags are also observed in the waveform.

The following are useful reference cases for additional directed verification:

| Operation | A | B | Expected Result | Carry | Zero |
|---|---:|---:|---:|---:|---:|
| ADD | 15 | 1 | 0 | 1 | 1 |
| SUB | 5 | 5 | 0 | 0 | 1 |
| AND | 12 | 10 | 8 | 0 | 0 |
| OR | 8 | 4 | 12 | 0 | 0 |
| XOR | 12 | 10 | 6 | 0 | 0 |
| NOT A | 5 | X | 10 | 0 | 0 |
| Left Shift | 9 | X | 2 | 0 | 0 |
| Right Shift | 8 | X | 4 | 0 | 0 |

`X` indicates that operand B is irrelevant for that operation.

*Note: The reference cases are recommended directed tests. Waveform observation alone does not establish that every reference case has been automatically checked.*

## 9. Concepts Learned

- Combinational RTL design.
- Arithmetic and logical operations.
- `case` statement implementation.
- Bitwise operators.
- Shift operators.
- Carry extraction using an extended-width result.
- Zero-flag generation.
- Default assignments and latch prevention.
- Directed and random stimulus generation.
- Waveform-based verification.

## 10. Possible Improvements

1. Develop a self-checking testbench with automatic expected-output comparisons.
2. Test arithmetic boundary cases and all zero-flag conditions.
3. Add more randomized input combinations.
4. Track operation coverage to confirm every selector has been exercised.
5. Add separate borrow or overflow flags if required by an extended ALU specification.
6. Add signed arithmetic support as an advanced extension.
7. Develop a reusable reference model for more systematic verification.

## 11. Tools Used

- Verilog HDL
- EDA Playground
- EPWave Simulator

## 12. Repository Structure

```text
Q04_4bit_ALU/
├── design.v
├── testbench.v
└── README.md
```

---

**Project:** VLSI Daily Challenge – Day 02  
**Question:** V04 – 4-bit Arithmetic Logic Unit  
**Focus Area:** Digital Design / Combinational Logic / Verilog RTL
