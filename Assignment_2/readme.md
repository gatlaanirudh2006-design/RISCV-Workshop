# ⚙️ Three-Stage Pipelined Arithmetic Circuit

### Designed and Implemented Using TL-Verilog in Makerchip

## 📌 1. Project Overview

This project implements a **student-ID-based pipelined arithmetic circuit** using TL-Verilog in the Makerchip environment.

The arithmetic operation, operands, and pipeline depth are selected based on the student's ID. The computation is divided into three pipeline stages to perform arithmetic operations.

## 🎓 2. Student Information

| Particulars | Details |
|---|---|
| Student ID | **24EG104A59** |
| Five-digit ID used | **10459** |
| Programming Language | TL-Verilog |
| Simulation Platform | Makerchip |
| Pipeline Architecture | 3 Stages |

## 🔢 3. Student ID-Based Parameter Calculation

The five-digit student ID used for this design is **10459**.

**Digit extraction:**

- d₁ = 1
- d₂ = 0
- d₃ = 4
- d₄ = 5
- d₅ = 9

**Operand calculation:**

| Parameter | Calculation | Value |
|---|---|---:|
| A | First two digits | 10 |
| B | Middle digit | 4 |
| C | Last two digits | 59 |
| D | Sum of all digits | 19 |

**Design selection:**

- Last digit = 9 → Multiplication-based operation
- Second-last digit = 5 → Three pipeline stages
- First digit = 1 → Accept one input every clock cycle during normal operation

### Selected Arithmetic Operation

\[
\boxed{Y=(A+B+C)\times D}
\]

## 🧮 4. Mathematical Calculation

Substituting the calculated operands:

\[
Y=(10+4+59)\times19
\]

\[
Y=73\times19
\]

\[
\boxed{Y=1387}
\]

**Expected Final Output: 1387**

## 🔄 5. Pipeline Architecture

The arithmetic computation is divided into three sequential pipeline stages.

| Stage | Arithmetic Operation | Intermediate Result |
|---|---|---:|
| Stage 1 | A + B = 10 + 4 | 14 |
| Stage 2 | sum1 + C = 14 + 59 | 73 |
| Stage 3 | sum2 × D = 73 × 19 | **1387** |

### Pipeline Block Diagram

```text
       A = 10       B = 4
          \         /
           \       /
       +---------------+
       |    STAGE 1    |
       |     A + B     |
       +---------------+
               |
           sum1 = 14
               |
       +---------------+       C = 59
       |    STAGE 2    |          |
       |   sum1 + C    |◄─────────+
       +---------------+
               |
           sum2 = 73
               |
       +---------------+       D = 19
       |    STAGE 3    |          |
       |   sum2 × D    |◄─────────+
       +---------------+
               |
          OUTPUT Y
            1387
```

## 💻 6. TL-Verilog Implementation

The circuit is implemented using TL-Verilog in Makerchip.

The code is organized into the following stages:

| TL-Verilog Stage | Function |
|---|---|
| `@0` | Reset handling and operand assignment |
| `@1` | Addition of A and B |
| `@2` | Addition of sum1 and C |
| `@3` | Multiplication of sum2 and D |

Each arithmetic operation is assigned to a separate pipeline stage.

## 📐 7. Signal Width Specifications

| Signal | Bit Width |
|---|---:|
| A | 7 bits |
| B | 4 bits |
| C | 7 bits |
| D | 5 bits |
| sum1 | 8 bits |
| sum2 | 8 bits |
| Y | 11 bits |

The final output requires 11 bits because the expected result, 1387, fits within an 11-bit unsigned value.

## 🚦 8. Valid Signal Propagation

Valid signals indicate whether the pipeline contains valid data.

**Valid signal flow:**

```text
valid_in
    |
    v
valid_s1
    |
    v
valid_s2
    |
    v
valid_out
```

**Signal functionality:**

- `valid_in` indicates input validity when reset is inactive.
- `valid_s1` propagates the valid signal to Stage 1.
- `valid_s2` propagates the valid signal to Stage 2.
- `valid_out` indicates valid output data at the final stage.

The design accepts a new input every clock cycle during normal operation.

## 📊 9. Expected Simulation Results

The expected values at each stage are:

| Signal | Expected Decimal Value |
|---|---:|
| A | 10 |
| B | 4 |
| C | 59 |
| D | 19 |
| sum1 | 14 |
| sum2 | 73 |
| Y | **1387** |

**Final Output Representations:**

- Decimal: `1387`
- Binary: `10101101011`
- Hexadecimal: `0x56B`

## ▶️ 10. Simulation Control

The simulation completion conditions used in the code are:

```verilog
*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

- The pass condition becomes HIGH when the cycle count exceeds 40.
- The failed flag is maintained LOW in this basic simulation.

## 🏁 11. Conclusion

A student-ID-based three-stage pipelined arithmetic circuit was designed using TL-Verilog in Makerchip.

Based on student ID **10459**, the selected arithmetic operation is:

\[
Y=(A+B+C)\times D
\]

The circuit performs the computation across three pipeline stages and produces an expected final output of:

\[
\boxed{Y=1387}
\]

The implementation also includes valid signal propagation and simulation control logic. This project demonstrates the application of pipelining in digital arithmetic circuit design.
