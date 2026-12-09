# Q03 – Random Unique Array Generator

## Objective
Develop a SystemVerilog class that generates randomized arrays containing five unique 4-bit values. Every element must satisfy a specified range constraint.

## Problem Specification

Create a class named `array_generator` with the following requirements:

- Declare a fixed-size array of five randomized 4-bit elements.
- Each element must be in the range **1 to 15**.
- All five elements must be unique.
- Generate and display **10 randomized arrays**.

## SystemVerilog Implementation

### Class: `array_generator`

The class contains:

- `rand bit [3:0] nums[5]` – A fixed-size array of five randomized 4-bit elements.
- `nums_range` – Restricts every array element to the range 1–15 using `foreach`.
- `nums_diff` – Uses the `unique` constraint to ensure that no two elements have the same value.

### Testbench: `tb`

The testbench:

1. Creates an object of `array_generator`.
2. Calls `randomize()` 10 times using a `repeat` loop.
3. Displays the generated array using `%0p`.
4. Displays an error message if randomization fails.
5. Terminates simulation using `$finish`.

## Expected Simulation Behavior

Each successful randomization should generate an array containing:

- Exactly five elements.
- Values between 1 and 15.
- No duplicate elements.

Example output (illustrative):

```text
nums = '{3, 12, 7, 1, 9}
nums = '{14, 5, 2, 11, 8}
nums = '{6, 13, 4, 10, 1}
```

The actual randomized values may differ between simulation runs.

## Concepts Learned

- SystemVerilog classes and object creation.
- Random variables using `rand`.
- Fixed-size unpacked arrays.
- Array constraints using `foreach`.
- Unique array constraints using `unique`.
- Randomization using `randomize()`.
- Array printing using `%0p`.

## Verification Notes

The testbench generates and displays randomized arrays and checks whether randomization succeeds.

The generated values should be inspected to confirm that the range and uniqueness requirements are satisfied. The current testbench does not contain automatic element-by-element checking.

## Possible Improvements

- Add automatic checks for range and duplicate values.
- Introduce array ordering constraints.
- Explore `randc` and other constrained-random techniques.

## Tools & Environment

- Language: SystemVerilog
- Simulation: EDA Playground
- Verification approach: Constrained-random stimulus generation

## Folder Structure

```text
Q03_Random_Unique_Array_Generator/
├── design.sv
└── README.md
```

---

**VLSI Daily Challenge – Day 02 | SystemVerilog Q03**
