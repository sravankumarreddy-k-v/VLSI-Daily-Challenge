# V05 – Synchronous FIFO Design and Verification

## 1. Project Overview

This project implements and verifies a **parameterized Synchronous FIFO (First-In, First-Out) buffer** using Verilog HDL.

The FIFO stores incoming data temporarily and provides the stored data in the same order in which it was written. Both read and write operations are synchronized to a common clock.

The design uses:
- Circular read and write pointers.
- Pointer wrap bits for full and empty detection.
- Synchronous active-high reset.
- Write and read enable signals.
- Overflow and underflow protection.
- Parameterized FIFO depth and data width.

A separate Verilog testbench verifies the design through directed stimulus and self-checking comparisons.

### Project Specifications

| Parameter | Configuration |
|---|---|
| FIFO depth | 4 entries |
| Data width | 8 bits |
| Total storage | 32 bits |
| Clock | Single common clock |
| Reset | Synchronous, active-high |
| Write operation | Controlled by `wr_ena` |
| Read operation | Controlled by `rd_ena` |
| Full detection | Pointer-based |
| Empty detection | Pointer-based |
| Verification | Directed and partially self-checking |

The RTL is parameterized, although the full-detection logic assumes a power-of-two FIFO depth.

---

## 2. What Is a Synchronous FIFO?

FIFO stands for **First-In, First-Out**.

It is a storage structure in which the first data item written into the memory is also the first data item read from it.

A synchronous FIFO uses a common clock for both read and write operations. Its internal state changes on the active clock edge.

### Real-world analogy

Imagine a queue of people waiting for a ticket:

1. The first person entering the queue is served first.
2. New people join at the rear.
3. People leave from the front.
4. Once the queue is full, additional people cannot enter.
5. When nobody is waiting, the queue is empty.

A FIFO works using the same principle, except that it stores digital data instead of people.

### FIFO Operation

**Write operation:**
- When `wr_ena = 1` and `full = 0`, the input data is stored at the current write pointer location.
- The write pointer advances to the next location.
- When the FIFO is full, the write operation is rejected.

**Read operation:**
- When `rd_ena = 1` and `empty = 0`, data is read from the current read pointer location.
- The read pointer advances to the next location.
- When the FIFO is empty, the read operation is rejected.

Both operations occur at the positive edge of the clock.

---

## 3. FIFO Architecture

This project uses a memory array and two circular pointers.

### Internal Architecture

The FIFO contains:

1. **Memory array:** Stores the data.
2. **Write pointer (`wr_ptr`):** Indicates the next memory location for writing.
3. **Read pointer (`rd_ptr`):** Indicates the next memory location for reading.
4. **Full flag:** Indicates that all available FIFO locations are occupied.
5. **Empty flag:** Indicates that no valid data is available for reading.
6. **Output register (`data_out`):** Holds the most recently read data.

### Block-Level Representation

```text
                  SYNCHRONOUS FIFO
              +-----------------------+
              |                       |
 data_in ---->|      MEMORY ARRAY     |
              |      4 x 8 bits       |
              |                       |
              |   +---------------+   |
              |   |  Location 0   |   |
              |   |  Location 1   |   |
              |   |  Location 2   |   |
              |   |  Location 3   |   |
              |   +---------------+   |
              |                       |
              |  Write Pointer        |
              |  Read Pointer         |
              |                       |
              +-----------------------+
                    |           |
                 data_out     full/empty
```

### Memory Organization

For a FIFO depth of 4 and data width of 8 bits:

| Memory location | Storage |
|---|---|
| FIFO[0] | 8 bits |
| FIFO[1] | 8 bits |
| FIFO[2] | 8 bits |
| FIFO[3] | 8 bits |

Total storage capacity:

`4 × 8 = 32 bits`

---

## 4. Understanding Circular Pointers

This is one of the most important concepts in FIFO design.

For a FIFO depth of 4:

- Two bits are sufficient to address the four memory locations.
- However, two bits alone cannot distinguish a completely full FIFO from an empty FIFO when the read and write pointers have the same address.
- Therefore, an additional wrap bit is used.

### Pointer Width

```verilog
localparam FIFO_DEPTH_LOG = $clog2(FIFO_DEPTH);

reg [FIFO_DEPTH_LOG:0] wr_ptr;
reg [FIFO_DEPTH_LOG:0] rd_ptr;
```

For a depth of 4:

- Pointer width = 3 bits.
- Lower two bits represent the memory address.
- The additional most significant bit represents the wrap phase.

### Pointer Progression

| Pointer value | Memory address | Wrap bit |
|---|---|---|
| 000 | 0 | 0 |
| 001 | 1 | 0 |
| 010 | 2 | 0 |
| 011 | 3 | 0 |
| 100 | 0 | 1 |
| 101 | 1 | 1 |
| 110 | 2 | 1 |
| 111 | 3 | 1 |
| 000 | 0 | 0 |

The pointers wrap around automatically because they are fixed-width binary registers.

### Empty Condition

```verilog
assign empty = (rd_ptr == wr_ptr);
```

When the read and write pointers are equal, the FIFO is empty.

### Full Condition

```verilog
assign full = (
    rd_ptr ==
    {~wr_ptr[FIFO_DEPTH_LOG],
      wr_ptr[FIFO_DEPTH_LOG-1:0]}
);
```

The full condition is detected when:
- The lower address bits are equal.
- The wrap bits are different.

This indicates that the write pointer has completed one additional memory cycle relative to the read pointer.

**Important:** This particular full-detection equation assumes a power-of-two FIFO depth of at least 2.

---

## 5. RTL Implementation

### Module Interface

```verilog
module Syn_FIFO #(
    parameter FIFO_DEPTH = 4,
    parameter DATA_WIDTH = 8
)(
    input clk,
    input rst,
    input wr_ena,
    input rd_ena,
    input [DATA_WIDTH-1:0] data_in,
    output reg [DATA_WIDTH-1:0] data_out,
    output full,
    output empty
);
```

### Internal Memory and Pointers

```verilog
localparam FIFO_DEPTH_LOG = $clog2(FIFO_DEPTH);

reg [DATA_WIDTH-1:0] FIFO [0:FIFO_DEPTH-1];

reg [FIFO_DEPTH_LOG:0] wr_ptr;
reg [FIFO_DEPTH_LOG:0] rd_ptr;
```

The memory array stores the incoming data. The pointers track the next write and read positions.

### Full and Empty Detection

```verilog
assign empty = (rd_ptr == wr_ptr);

assign full = (
    rd_ptr ==
    {~wr_ptr[FIFO_DEPTH_LOG],
      wr_ptr[FIFO_DEPTH_LOG-1:0]}
);
```

These combinational assignments continuously determine FIFO status from the pointer values.

### Write Logic

```verilog
always @(posedge clk) begin
    if(rst)
        wr_ptr <= 0;

    else if(wr_ena && !full) begin
        FIFO[wr_ptr[FIFO_DEPTH_LOG-1:0]] <= data_in;
        wr_ptr <= wr_ptr + 1;
    end
end
```

Working:
1. Reset clears the write pointer.
2. The write operation is enabled only when `wr_ena` is high and the FIFO is not full.
3. Input data is stored at the address represented by the lower pointer bits.
4. The write pointer advances.

### Read Logic

```verilog
always @(posedge clk) begin
    if(rst) begin
        rd_ptr <= 0;
        data_out <= 0;
    end

    else if(rd_ena && !empty) begin
        data_out <= FIFO[rd_ptr[FIFO_DEPTH_LOG-1:0]];
        rd_ptr <= rd_ptr + 1;
    end
end
```

Working:
1. Reset clears the read pointer and output register.
2. Reading is enabled only when `rd_ena` is high and the FIFO is not empty.
3. The memory location selected by the read pointer is transferred to `data_out`.
4. The read pointer advances.

### Important Design Decisions

- The design uses non-blocking assignments (`<=`) for sequential logic.
- Both read and write operations are triggered by the positive clock edge.
- Reset is synchronous and active-high.
- The FIFO memory itself is not cleared during reset. This is acceptable because the reset pointers make its old contents invalid until overwritten.
- The read and write pointers use an additional wrap bit.
- Memory indexing uses only the lower pointer bits.

---

## 6. Handling Simultaneous Read and Write

The FIFO supports simultaneous read and write operations.

When both enables are asserted and the FIFO is neither full nor empty:

- The current read location is read.
- New input data is written at the current write location.
- Both pointers advance on the same clock edge.

For this implementation, full and empty are evaluated using their values before the active clock edge.

Consequently:
- At full, a write is rejected even if a read is requested simultaneously.
- At empty, a read is rejected even if a write is requested simultaneously.

This is the behavior of the implemented design and should be considered when extending the FIFO architecture.

---

## 7. Testbench Architecture

The testbench is written separately from the FIFO RTL.

It generates clock and reset signals, applies input stimulus, and compares the actual FIFO output against expected values.

### Testbench Components

| Component | Purpose |
|---|---|
| Clock generation | Generates a periodic clock |
| Reset initialization | Initializes FIFO control state |
| `wr_data()` | Applies write stimulus |
| `rd_data()` | Performs a read and compares expected data |
| `empty_read_check()` | Checks that an empty read does not change output |
| `simultaneous_wr_rd()` | Checks simultaneous read/write behavior |
| Main stimulus | Executes the directed test scenarios |
| Waveform dump | Generates a VCD waveform for inspection |

### Clock Generation

```verilog
initial begin
    clk = 1'b0;
    forever #5 clk = ~clk;
end
```

This generates a clock with a 10-time-unit period.

### Write Task

The write task drives `wr_ena` and `data_in` on the negative edge of the clock.

This avoids race conditions with the DUT, which samples signals on the positive edge.

### Read Task

The read task asserts `rd_ena`, waits for the read operation, and compares the resulting `data_out` with the expected value.

```verilog
if(data_out !== expected_data)
    $display("FAIL");
else
    $display("PASS");
```

The case inequality operator (`!==`) also detects unknown (`X`) and high-impedance (`Z`) mismatches.

### Empty Read Check

The empty-read task:
1. Stores the previous output value.
2. Attempts a read while the FIFO is empty.
3. Checks that the empty flag remains asserted.
4. Checks that `data_out` remains unchanged.

This verifies that an invalid read does not modify the output register.

### Simultaneous Read/Write Check

The simultaneous operation task accepts:
- New input data.
- Expected output data.

It then checks whether the FIFO returns the correct previously stored value while accepting the new input.

---

## 8. Verification Scenarios

The testbench contains eight major test cases.

| Test case | Description | Expected behavior |
|---|---|---|
| Case 1 | Basic write and read | Data is retrieved in FIFO order |
| Case 2 | Alternating write/read | Each written value is retrieved correctly |
| Case 3 | Fill and drain FIFO | All four entries are stored and retrieved |
| Case 4 | Full flag and overflow | Fifth write is rejected; existing data remains intact |
| Case 5 | Empty flag and underflow | Read from empty FIFO is rejected; output remains unchanged |
| Case 6 | Single push/pop transactions | Individual writes and reads work correctly |
| Case 7 | Simultaneous read/write | Old data is read while new data is written |
| Case 8 | Final FIFO integrity | FIFO is empty after all transactions |

### Case 1 – Basic FIFO Operation

Writes:

`20 → 50 → 100`

Reads:

`20 → 50 → 100`

Verifies the First-In, First-Out property.

### Case 2 – Alternating Write and Read

Writes and reads:

`1, 2, 4, 8`

Each item is read before the next item is written.

This checks repeated pointer advancement.

### Case 3 – Fill and Drain

Four values are written into the FIFO:

`1, 2, 4, 8`

The FIFO is then completely drained in the same order.

### Case 4 – Full Flag and Overflow

Four entries are written into the FIFO.

The testbench checks:

- `full = 1`.
- An additional write is attempted.
- The full flag remains asserted after the rejected write.
- The original four entries can still be read correctly.
- The FIFO becomes empty after draining.

This verifies overflow protection and data integrity.

### Case 5 – Empty Flag and Underflow

The testbench verifies:

- `empty = 1`.
- A read is attempted while the FIFO is empty.
- The empty flag remains asserted.
- The previous output value remains unchanged.

This verifies underflow protection.

### Case 6 – Single Push/Pop

Individual write and read transactions are performed using:

`10, 50, 100`

This checks basic operation repeatedly.

### Case 7 – Simultaneous Read and Write

The FIFO initially contains the value `5`.

| Transaction | New write data | Expected read data |
|---|---:|---:|
| 1 | 10 | 5 |
| 2 | 30 | 10 |
| 3 | 100 | 30 |
| 4 | 15 | 100 |

The final value `15` is then read separately to verify the last write.

### Case 8 – Final FIFO Integrity

The testbench checks that the FIFO is empty after all operations.

This confirms that the complete test sequence has drained the FIFO.

---

## 9. How to Run the Project

The design and testbench can be simulated using an HDL simulator such as:

- EDA Playground
- ModelSim
- QuestaSim
- Icarus Verilog

### Required Files

```text
Q05_Synchronous_FIFO/
│
├── design.v
├── testbench.v
└── README.md
```

### Simulation

Compile the design and testbench together, run the simulation, and inspect the PASS/FAIL messages.

The testbench also generates a VCD waveform file:

```verilog
$dumpfile("dump.vcd");
$dumpvars(0,tb);
```

The waveform can be opened using GTKWave or another compatible waveform viewer.

---

## 10. Concepts Learned

### Verilog and RTL Design
- Parameterized module design.
- Memory array declaration and indexing.
- Sequential logic using positive-edge-triggered blocks.
- Non-blocking assignments.
- Circular pointer implementation.
- `$clog2` and pointer-width calculation.
- Full and empty flag generation.
- Synchronous reset.
- Enable-controlled operations.

### Verification
- Clock and reset generation.
- Task-based stimulus generation.
- Negative-edge stimulus application.
- Expected-value comparisons.
- Four-state checking using `!==`.
- Overflow and underflow testing.
- Data-integrity verification.
- Simultaneous operation verification.
- Waveform analysis and debugging.

---

## 11. Current Limitations and Future Improvements

This project focuses on a small synchronous FIFO and directed verification.

Possible improvements include:

1. Add automatic PASS/FAIL counters and a final simulation summary.
2. Develop a reference FIFO model and scoreboard.
3. Add constrained-random read/write stimulus.
4. Add functional coverage for FIFO occupancy states.
5. Add assertions for FIFO protocol properties.
6. Validate parameter values and support non-power-of-two depths with a suitable alternative full-detection implementation.
7. Explore simultaneous read/write behavior at full and empty boundaries.
8. Consider memory inference and synthesis implications for larger FIFO configurations.

The current testbench is directed and partially self-checking. It does not yet implement a complete scoreboard, constrained-random verification environment, or functional coverage model.

---

## 12. Project Outcome

Successfully designed and verified a parameterized, 4-entry, 8-bit synchronous FIFO using Verilog HDL.

The project demonstrates the use of circular pointers, wrap-bit-based status detection, enable-controlled memory operations, and directed self-checking verification.

**The main learning outcome was moving beyond waveform-only observation toward checking expected behavior, invalid operations, and data integrity through a structured testbench.**

---

**Project:** VLSI Daily Challenge – Day 03  
**Challenge:** V05 – Synchronous FIFO  
**Language:** Verilog HDL  
**Focus:** RTL Design and Functional Verification
