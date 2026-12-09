# V03 – Parameterized Mod-N Counter

## 1. Problem Statement

Design a parameterized synchronous Mod-N counter using Verilog HDL.

The counter must increment its value on every active clock edge when enabled, reset synchronously to zero, and return to zero after reaching its maximum count (`N-1`).

The design should support different counter configurations using parameters rather than requiring separate RTL modules.

## 2. Design Specifications

| Parameter / Signal | Description |
|---|---|
| `N` | Counter modulus (default: 10) |
| `WIDTH` | Automatically calculated counter width |
| `clk` | Clock input |
| `rst` | Active-high synchronous reset |
| `en` | Counter enable |
| `count` | Counter output |

### Key Features

- Parameterized Mod-N counter.
- Synchronous active-high reset.
- Enable-controlled counting.
- Automatic width calculation using `$clog2()`.
- Automatic rollover after reaching `N-1`.
- Supports multiple counter configurations using one RTL module.

## 3. Working Principle

The counter operates on the positive edge of the clock.

1. When `rst = 1`, the counter synchronously resets to zero.
2. When `rst = 0` and `en = 1`, the counter increments by one.
3. When the counter reaches `N-1`, it rolls over to zero.
4. When `en = 0`, the counter retains its previous value.

### Counter Width Calculation

The required number of bits is calculated using:

`WIDTH = $clog2(N)`

For example:

| Counter | Required Width | Counting Sequence |
|---|---:|---|
| Mod-6 | 3 bits | 0 to 5 |
| Mod-10 | 4 bits | 0 to 9 |

The width parameter is defined to use at least one bit.

## 4. RTL Design Explanation

### Parameterization

The module uses two parameters:

- `N`: Defines the modulus of the counter.
- `WIDTH`: Determines the minimum number of bits needed to represent the counter states.

This allows the same design to implement different Mod-N counters.

### Synchronous Reset

The reset is checked inside the positive-edge-triggered `always` block.

Therefore, the counter resets only at an active clock edge.

### Enable Logic

The counter increments only when the enable signal is high. Otherwise, its value is retained.

### Rollover Logic

When `count == N-1`, the next counter value becomes zero. Otherwise, the counter increments normally.

## 5. Testbench Explanation

The testbench verifies two configurations using the same parameterized RTL module:

- Mod-6 counter.
- Mod-10 counter.

Both instances use a common clock, reset and enable stimulus.

The testbench includes:

- Clock generation.
- Reset activation and deactivation.
- Enable control.
- Counter progression observation.
- Rollover observation.
- Waveform generation using `$dumpfile` and `$dumpvars`.
- Simulation output monitoring using `$monitor`.

## 6. Verification Results

The simulated waveforms demonstrate the expected counting sequences:

**Mod-6:**

`0 → 1 → 2 → 3 → 4 → 5 → 0`

**Mod-10:**

`0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 0`

Both configurations demonstrate the intended rollover behavior.

The simulation also demonstrates reset and enable-controlled operation.

*Note: These results are based on simulation and waveform observation, not exhaustive automated checking.*

## 7. Concepts Learned

- Parameterized RTL design.
- Synchronous sequential logic.
- Counter implementation.
- Mod-N rollover logic.
- `$clog2()` for automatic width calculation.
- Enable-controlled registers.
- Multiple DUT configurations in a common testbench.
- Waveform-based functional verification.

## 8. Possible Improvements

1. Add automatic self-checking assertions or testbench comparisons.
2. Test boundary configurations such as Mod-2 and Mod-16.
3. Test reset assertion while the counter is running.
4. Test enable deactivation at different counter states.
5. Add parameter validation for unsupported values of `N`.
6. Improve the testbench to verify expected counter values automatically.

## 9. Tools Used

- Verilog HDL
- EDA Playground
- EPWave Simulator

## 10. Repository Structure

```text
Q03_Parameterized_Mod_N_Counter/
├── design.v
├── testbench.v
└── README.md
```

---

**Project:** VLSI Daily Challenge – Day 02  
**Question:** V03 – Parameterized Mod-N Counter  
**Focus Area:** Digital Design / Verilog RTL
