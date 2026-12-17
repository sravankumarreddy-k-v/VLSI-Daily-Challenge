# Campus Vending Machine – Verilog RTL Design & Functional Verification

## 1. Project Overview

Designed and verified a **Campus Vending Machine** using Verilog HDL. The vending machine supports multiple product selections, coin-based payments, automatic change calculation, and transaction cancellation with refunds.

The design uses a **Finite State Machine (FSM)** to control the complete vending transaction, from product selection to payment processing, dispensing, or refund.

The primary objective is to develop a practical RTL design that demonstrates sequential logic, combinational logic, FSM-based control, arithmetic operations, and testbench-driven functional verification.

## 2. Design Specifications

| Parameter | Specification |
|---|---|
| Design Name | Campus Vending Machine |
| HDL | Verilog HDL |
| Clock | Positive-edge triggered |
| Reset | Synchronous, active-high |
| FSM Type | 4-state FSM |
| Product Selection | 2-bit input |
| Coin Selection | 2-bit input |
| Credit Width | 8 bits |
| Change Width | 8 bits |
| Refund Width | 8 bits |
| Verification | Self-checking Verilog Testbench |

## 3. Product Configuration

The vending machine supports four products.

| Product ID | Product | Price |
|---|---|---:|
| 2'b00 | Pen | Rs. 10 |
| 2'b01 | Notebook | Rs. 25 |
| 2'b10 | Textbook | Rs. 40 |
| 2'b11 | Stationery Kit | Rs. 30 |

## 4. Coin Configuration

Coins are represented using a 2-bit encoded input.

| Coin Value | Coin Amount |
|---|---:|
| 2'b00 | Invalid |
| 2'b01 | Rs. 5 |
| 2'b10 | Rs. 10 |
| 2'b11 | Rs. 20 |

The design converts the encoded coin input into its corresponding monetary value before updating the accumulated credit.

## 5. FSM Architecture

The vending machine consists of four states.

| State | Encoding | Function |
|---|---|---|
| IDLE | 2'b00 | Waits for product selection |
| WAIT_MONEY | 2'b01 | Accepts coins and checks available credit |
| DISPENSE | 2'b10 | Generates the vending indication |
| REFUND | 2'b11 | Generates the refund indication |

### State Transitions

**1. IDLE**
- Waits for a valid product selection.
- Stores the selected product ID.
- Determines and stores the corresponding product price.
- Clears previous transaction values.

**2. WAIT_MONEY**
- Accepts valid coin inputs.
- Accumulates the inserted amount.
- Compares the accumulated credit against the selected product price.
- If sufficient credit is available, calculates the change and transitions to DISPENSE.
- If cancellation is requested, stores the accumulated credit as the refund amount and transitions to REFUND.

**3. DISPENSE**
- Activates the `vend` output.
- Retains the selected product ID.
- Returns to IDLE in the next clock cycle.

**4. REFUND**
- Activates the `refund_valid` output.
- Provides the refund amount.
- Returns to IDLE in the next clock cycle.

## 6. RTL Design Concepts Implemented

The project demonstrates the following digital design concepts:

- Finite State Machine implementation using sequential logic.
- Combinational logic using `always @(*)`.
- Sequential logic using `always @(posedge clk)`.
- Blocking and non-blocking assignments.
- Case-based product and coin decoding.
- Conditional state transitions.
- Arithmetic operations for credit accumulation.
- Change calculation using subtraction.
- Synchronous reset implementation.
- Separation of combinational calculations and sequential state updates.

### Important Internal Signals

| Signal | Description |
|---|---|
| `state` | Stores the current FSM state |
| `coin_amount` | Decoded monetary value of the inserted coin |
| `total_credit` | Calculates the credit including the current coin |
| `credit` | Stores the accumulated transaction credit |
| `selected_price` | Stores the selected product price |

## 7. Input and Output Interface

### Inputs

| Signal | Width | Description |
|---|---:|---|
| `clk` | 1 bit | System clock |
| `reset` | 1 bit | Synchronous active-high reset |
| `select_valid` | 1 bit | Indicates a valid product selection |
| `product_id` | 2 bits | Identifies the selected product |
| `coin_valid` | 1 bit | Indicates a valid coin insertion |
| `coin_value` | 2 bits | Encoded coin denomination |
| `cancel` | 1 bit | Requests transaction cancellation |

### Outputs

| Signal | Width | Description |
|---|---:|---|
| `vend` | 1 bit | Indicates product dispensing |
| `refund_valid` | 1 bit | Indicates refund processing |
| `vend_product` | 2 bits | Identifies the dispensed product |
| `change_amount` | 8 bits | Amount returned as change |
| `refund_amount` | 8 bits | Amount returned after cancellation |
| `credit` | 8 bits | Current accumulated credit |
| `selected_price` | 8 bits | Price of the selected product |

## 8. Verification Strategy

A Verilog testbench was developed to verify the functionality of the vending machine.

The testbench includes:

- Clock generation with a 10 ns period.
- Synchronous reset initialization.
- Product selection tasks.
- Coin insertion tasks.
- Result-checking task.
- PASS/FAIL reporting.
- Simulation waveform generation using `$dumpfile` and `$dumpvars`.
- Signal monitoring using `$monitor`.

### Test Scenarios

| Test Case | Scenario | Expected Result |
|---|---|---|
| TC01 | Pen – Exact Payment | Vend Pen, Change = Rs. 0 |
| TC02 | Notebook – Overpayment | Vend Notebook, Change = Rs. 5 |
| TC03 | Textbook – Exact Payment | Vend Textbook, Change = Rs. 0 |
| TC04 | Stationery Kit – Cancellation | Refund Rs. 15 |

### Verification Details

**TC01 – Exact Payment**

- Select Pen (Rs. 10).
- Insert one Rs. 10 coin.
- Verify vending indication and product ID.
- Expected change: Rs. 0.

**TC02 – Overpayment**

- Select Notebook (Rs. 25).
- Insert one Rs. 20 coin and one Rs. 10 coin.
- Verify vending indication and product ID.
- Expected change: Rs. 5.

**TC03 – Exact Payment**

- Select Textbook (Rs. 40).
- Insert two Rs. 20 coins.
- Verify vending indication and product ID.
- Expected change: Rs. 0.

**TC04 – Transaction Cancellation**

- Select Stationery Kit (Rs. 30).
- Insert one Rs. 5 coin and one Rs. 10 coin.
- Activate cancellation.
- Verify refund indication and refund amount.
- Expected refund: Rs. 15.

## 9. Simulation and Expected Results

The testbench displays PASS/FAIL messages for the four implemented test scenarios.

Expected functional results:

| Test Case | Expected Vend | Expected Product | Expected Change / Refund |
|---|---|---|---:|
| TC01 | 1 | Pen (00) | Rs. 0 change |
| TC02 | 1 | Notebook (01) | Rs. 5 change |
| TC03 | 1 | Textbook (10) | Rs. 0 change |
| TC04 | 0 | N/A | Rs. 15 refund |

The simulation also generates a VCD waveform file for signal-level inspection.

## 10. Project Structure

```text
Campus_Vending_Machine/
│
├── design.v
├── testbench.v
├── README.md
└── vending_machine.vcd
```

## 11. Future Improvements

The current implementation can be extended with more advanced RTL and verification features:

- Add functional coverage for product selections, coin combinations, and FSM transitions.
- Implement randomized transaction generation.
- Add boundary-condition testing for exact payment, underpayment, and overpayment.
- Verify simultaneous control inputs such as cancellation and coin insertion.
- Add protection against invalid product selections.
- Implement a more comprehensive self-checking scoreboard.
- Extend the design to support additional products and denominations.
- Develop a SystemVerilog-based verification environment.

## 12. Learning Outcomes

Through this project, the following concepts were practically explored:

1. Designing a multi-state FSM for a real-world application.
2. Translating functional requirements into synthesizable RTL.
3. Implementing combinational and sequential logic.
4. Handling arithmetic operations in hardware.
5. Developing reusable Verilog testbench tasks.
6. Verifying transaction-based digital systems.
7. Debugging RTL behavior through simulation waveforms.

## 13. Conclusion

The Campus Vending Machine project demonstrates the implementation of an FSM-based transaction processing system using Verilog HDL.

It combines product selection, coin decoding, credit accumulation, payment validation, automatic change calculation, and transaction cancellation within a single RTL design.

The project provides practical experience in RTL development and functional verification, establishing a foundation for more advanced digital systems and SystemVerilog-based verification projects.

---

**Project Domain:** Digital Design and Functional Verification  
**Language:** Verilog HDL  
**Design Approach:** FSM-Based RTL Design  
**Verification Approach:** Directed Testbench-Based Verification
