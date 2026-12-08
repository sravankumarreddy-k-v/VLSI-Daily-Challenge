## SystemVerilog Daily Challenge – Day 001

## Overview

Day 001 focuses on object-oriented programming concepts and constrained-random stimulus generation using SystemVerilog classes.

**Challenges completed:** 2

| No. | Problem | Concepts |
|---|---|---|
| 01 | Random Even Number Generator | Classes, objects, rand variables, constraints, randomization |
| 02 | Two Variable Constraint Generator | Multiple random variables, range constraints, relational constraints, arithmetic constraints |

---

# Q01 – Random Even Number Generator

## Problem Statement

Create a SystemVerilog class named `even_number_generator` that generates random even numbers.

### Requirements

- Declare a 4-bit random variable named `num`.
- Generate even numbers only.
- Restrict the generated values between 2 and 14.
- Generate 10 random values.
- Display every generated value.

## Code Explanation

### 1. Class Declaration

The class `even_number_generator` defines the structure of the random number generator.

### 2. Random Variable

`rand bit [3:0] num;`

The `rand` keyword allows the variable to receive randomized values whenever `randomize()` is called.

### 3. Constraints

The range constraint:

`num inside {[4'b0010:4'b1110]};`

Restricts the generated value between decimal 2 and 14.

The even-number constraint:

`num % 2 == 1'b0;`

Ensures that the generated number is divisible by 2.

### 4. Randomization

The testbench creates an object and calls:

`pkt1.randomize()`

The randomization method generates values that satisfy the class constraints.

A `repeat(10)` loop is used to generate 10 values.

## Tips and Possible Improvements

1. Check the return value of `randomize()` to identify randomization failures.
2. Experiment with different ranges.
3. Use `randc` to explore cyclic randomization and understand how it differs from `rand`.
4. Add constraints to generate only odd numbers.
5. Explore distribution constraints using `dist`.
6. Experiment with signed and unsigned random variables.

---

# Q02 – Two Variable Constraint Generator

## Problem Statement

Create a SystemVerilog class named `number_generator` that generates two random numbers satisfying multiple constraints.

### Requirements

- Declare two 8-bit random variables: `a` and `b`.
- Both values must be between 10 and 100.
- `a` must always be smaller than `b`.
- The sum of both values must be greater than 100.
- Generate 15 random combinations.
- Display `a`, `b`, and their sum.

## Code Explanation

### 1. Random Variable Declaration

`rand bit [7:0] a,b;`

Both variables are 8-bit unsigned random variables.

### 2. Range Constraints

`a inside {[7'd10:7'd100]};`

`b inside {[7'd10:7'd100]};`

These constraints restrict both variables to the range 10–100.

### 3. Relational Constraint

`a < b;`

Ensures that the value of `a` is always smaller than `b`.

### 4. Arithmetic Constraint

`a+b > 7'd100;`

Ensures that the sum of both generated values is greater than 100.

### 5. Randomization Loop

The testbench uses:

`repeat(15)`

Inside the loop, `pkt.randomize()` generates a new combination of values satisfying all the constraints.

The `$display` statement prints both random values and their sum.

## Tips and Possible Improvements

1. Check the return value of `randomize()` for every iteration.
2. Introduce additional constraints such as `a+b < 150`.
3. Experiment with multiplication and division constraints.
4. Explore conditional constraints using `if-else`.
5. Explore iterative constraints using `foreach`.
6. Experiment with `randc` and compare its behavior with `rand`.
7. Investigate how SystemVerilog handles conflicting or unsatisfiable constraints.

---

## Day 001 Learning Outcomes

By completing these challenges, the following SystemVerilog concepts were practiced:

- Class and object creation.
- Random variables using `rand`.
- Basic constraint blocks.
- Range constraints using `inside`.
- Even-number generation using modulo.
- Relational constraints.
- Arithmetic constraints.
- Randomization using `randomize()`.
- Repeated random stimulus generation.

**Next Goal:** Progress toward advanced constraints, arrays, inheritance, polymorphism, and eventually functional verification concepts.

