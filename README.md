# ⚡ VSD-RISCV
### RISC-V Architecture | VLSI Design | Processor Verification

<p align="center">
  <b>From Software Execution to Processor Architecture and Silicon Design</b>
</p>

---

## 🚀 Project Overview

Welcome to **VSD-RISCV**, a technical learning repository documenting my journey through **RISC-V Architecture, Processor-Level Verification, and VLSI Design Fundamentals**.

This repository captures the theoretical concepts, command-line experiments, compilation workflows, instruction-level analysis, and simulation activities performed during the core training program on **VLSI Analog and Mixed-Signal IP Design**, conducted through **VLSI System Design (VSD)** under the **Anurag Institute Chip Design Program**.

The initial phase of training explores the interaction between software and processor hardware, providing a practical foundation for understanding how high-level programs are translated into machine instructions and executed by a processor.

> 💡 **Learning Philosophy:** Understand the architecture, inspect the instructions, verify the behavior, and connect software execution to hardware implementation.

---

## 🎯 Training Objectives

The primary objectives of this training are:

- Understand RISC-V architecture and its Instruction Set Architecture (ISA).
- Explore the relationship between application software, system software, and hardware.
- Compile C programs using native and RISC-V cross-compilers.
- Analyze RISC-V machine instructions through disassembly.
- Perform instruction-level simulation and debugging using Spike.
- Understand signed and unsigned integer representation.
- Study RISC-V register organization and ABI calling conventions.
- Integrate C programs with assembly language routines.
- Understand the fundamentals of processor functional verification.
- Establish a foundation for hardware implementation and VLSI design.

---

## 📚 Training Modules

| Module | Technical Focus | Documentation |
|:---|:---|:---|
| 📘 Day 01 | RISC-V ISA & GNU Toolchain | [Explore Day 01 →](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-01/README.md) |
| 📗 Day 02 | ABI & Basic Verification Flow | [Explore Day 02 →](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-02/README.md) |

---

## 🟢 DAY 01 — RISC-V ISA & GNU Toolchain

### 🎯 Objective

Explore the RISC-V instruction set architecture and understand the transformation of C programs into executable machine instructions.

### 🔍 Concepts Explored

- RISC-V Instruction Set Architecture (ISA)
- ISA, RTL, and physical implementation
- Software-to-hardware execution hierarchy
- Native C compilation using GCC
- RISC-V GCC cross-compilation
- RV64I base integer instruction set
- Spike instruction set simulation
- Proxy Kernel (PK) execution environment
- ELF executable disassembly using `objdump`
- LUI instruction and immediate encoding
- Register-level execution analysis
- Signed and unsigned 64-bit integer representation
- Integer boundary verification

### ⚙️ Hands-on Experiments

- Developed and executed C programs for summation.
- Cross-compiled C applications targeting RV64I.
- Executed RISC-V binaries through Spike.
- Inspected generated assembly and machine instructions.
- Analyzed register values and instruction behavior.
- Verified signed and unsigned integer limits.

### 🏆 Practical Outcomes

- Successfully executed a C program to calculate the sum of natural numbers.
- Cross-compiled a C program targeting the RV64I architecture.
- Executed a RISC-V binary using Spike and the Proxy Kernel.
- Analyzed generated machine instructions and register contents.
- Verified signed and unsigned 64-bit integer limits.

📂 **Detailed Documentation:** [Day 01 — ISA & GNU Toolchain](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-01/README.md)

---

## 🔵 DAY 02 — ABI & Basic Verification Flow

### 🎯 Objective

Understand processor register conventions, memory operations, instruction formats, and interoperability between C and RISC-V assembly language.

### 🔍 Concepts Explored

- Application Programming Interface (API)
- Application Binary Interface (ABI)
- Relationship between API, ABI, ISA, and RTL
- RV64 register organization
- Memory addressing and doubleword operations
- Load, Add, and Store instructions
- R-type, I-type, and S-type instruction formats
- RISC-V ABI register mapping
- Caller-saved and callee-saved registers
- Function argument passing and return values
- Integration of C and assembly language
- Compilation and linking of C and assembly source files
- Introduction to basic functional verification flow

### ⚙️ Hands-on Experiments

- Studied RISC-V register usage and calling conventions.
- Analyzed memory addressing and instruction encoding.
- Compiled and linked C and RISC-V assembly source files.
- Integrated assembly routines with C programs.
- Simulated the integrated executable using Spike.
- Verified the summation of natural numbers from 1 to 9.

### 🏆 Practical Outcomes

Successfully integrated C and RISC-V assembly language and simulated the resulting program.

**Verified Result:**

```text
Sum = 1 + 2 + 3 + ... + 9
Sum = 45
```

📂 **Detailed Documentation:** [Day 02 — ABI & Basic Verification Flow](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-02/README.md)

---

## 🛠️ Tools and Technologies

The following tools and technologies were used throughout the training.

| Tool / Technology | Purpose |
|:---|:---|
| RISC-V ISA | Open-standard instruction set architecture |
| RV64I | 64-bit base integer instruction set |
| C Programming | High-level programming and algorithm implementation |
| RISC-V Assembly | Low-level instruction programming |
| GCC | Native C compilation |
| RISC-V GNU Toolchain | Cross-compilation and linking |
| RISC-V Objdump | Executable disassembly and instruction analysis |
| Spike | RISC-V instruction set simulation and debugging |
| Proxy Kernel (PK) | Runtime support for RISC-V application execution |
| Linux | Command-line development environment |
| GitHub Codespaces | Cloud-based development environment |
| Git & GitHub | Version control and technical documentation |

---

## 📊 Practical Results

The following table summarizes the experimental results obtained during the training.

| Experiment | Observed Result |
|:---|---:|
| Native C summation from 1 to 12 | 78 |
| RISC-V summation from 1 to 15 | 120 |
| Maximum unsigned 64-bit integer | 18446744073709551615 |
| Maximum signed 64-bit integer | 9223372036854775807 |
| Minimum signed 64-bit integer | -9223372036854775808 |
| Integrated C and Assembly summation from 1 to 9 | 45 |

### 🧮 Integer Representation

For a 64-bit integer:

**Unsigned Integer Range**

\[
0 \leq x \leq 2^{64}-1
\]

**Signed Integer Range (Two's Complement)**

\[
-2^{63} \leq x \leq 2^{63}-1
\]

These experiments demonstrate the relationship between numerical representation, register width, and processor-level execution.

---

## 🏗️ Software-to-Silicon Abstraction

The training explores the relationship between software execution and hardware implementation through different abstraction levels.

```text
       ┌────────────────────────────┐
       │     Application (C)       │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │ Compiler / Assembler       │
       │ Linker                     │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │     RISC-V Executable      │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │ Instruction Set (ISA)      │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │ Processor Microarchitecture│
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │       RTL Design           │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │       Logic Synthesis      │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │       Physical Design      │
       └─────────────┬──────────────┘
                     ▼
       ┌────────────────────────────┐
       │      Silicon Hardware      │
       └────────────────────────────┘
```

### 🔬 Architectural Perspective

- **ISA:** Defines the instructions and architectural behavior visible to software.
- **Microarchitecture:** Defines the internal processor organization used to implement the ISA.
- **RTL:** Describes hardware functionality using a register-transfer-level representation.
- **Logic Synthesis:** Converts RTL into a gate-level implementation.
- **Physical Design:** Transforms the synthesized circuit into a physical layout suitable for fabrication.

The practical experiments documented so far focus primarily on software compilation, instruction execution, architectural behavior, and functional simulation.

The subsequent hardware implementation stages represent the broader VLSI design context.

---

## 📁 Repository Structure

```text
VSD-RISCV/
│
├── README.md
│
├── Day-01/
│   ├── README.md
│   └── images/
│
├── Day-02/
│   ├── README.md
│   └── images/
│
└── Future Modules/
    ├── README.md
    └── experiments/
```

Each training module contains detailed technical documentation, theoretical explanations, practical experiments, simulation results, and supporting screenshots.

---

## 🧠 Key Learning Outcomes

Through the training completed so far, I have developed an understanding of:

- The relationship between high-level programming and processor instructions.
- RISC-V instruction encoding and architectural register organization.
- Compilation, cross-compilation, assembly, and linking.
- Instruction-level execution and register debugging.
- Integer representation and architectural data widths.
- Memory addressing and load/store architecture.
- ABI conventions and interoperability between C and assembly.
- The relationship between processor architecture, RTL, and physical implementation.

---

## 📈 Training Progress

| Training Module | Status |
|:---|:---|
| 📘 Day 01 – RISC-V ISA & GNU Toolchain | ✅ Completed |
| 📗 Day 02 – ABI & Basic Verification Flow | ✅ Completed |
| 🚀 Upcoming Modules | 🔄 In Progress |

### 🎯 Current Focus

Building a strong foundation in RISC-V architecture, instruction-level simulation, processor verification, and VLSI design.

**Training Status:** `IN PROGRESS`

This repository will be continuously updated with additional concepts, practical experiments, source files, simulation results, and technical documentation as the training progresses.

---

## 🙏 Acknowledgements

Special thanks to:

- **VLSI System Design (VSD)** for the training content and practical learning environment.
- **Anurag University** for providing the opportunity to participate in the chip design training program.
- **The Open-Source RISC-V Community** for its architecture specifications, development tools, and simulation ecosystem.

The lecture illustrations referenced in the day-wise documentation belong to their respective creators.

---

## ⚡ Engineering Journey

> Learn the Architecture.  
> Explore the Instructions.  
> Verify the Execution.  
> Understand the Hardware.  
> Build the Foundation for Silicon Design.

**📌 Repository Status:** Training in Progress

*Documenting the journey from software execution to processor architecture and silicon implementation.*
