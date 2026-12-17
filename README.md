# ⚡ VSD-RISCV

### RISC-V Architecture | VLSI Design | Processor Verification

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Architecture-RISC--V-blue?style=for-the-badge&logo=riscv](https://img.shields.io/badge/Architecture-RISC--V-blue?style=for-the-badge\&logo=riscv)" />
&#x20; \<img src="[https://img.shields.io/badge/ISA-RV64I-orange?style=for-the-badge](https://img.shields.io/badge/ISA-RV64I-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Language-C%20%7C%20Assembly-green?style=for-the-badge](https://img.shields.io/badge/Language-C%20%7C%20Assembly-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Training-In%20Progress-purple?style=for-the-badge](https://img.shields.io/badge/Training-In%20Progress-purple?style=for-the-badge)" />
\</p>

---

## 🚀 Project Overview

Welcome to **VSD-RISCV**, a technical learning repository documenting my journey through **RISC-V Architecture, Processor-Level Verification, and VLSI Design Fundamentals**.

This repository captures the theoretical concepts, command-line experiments, compilation workflows, instruction-level analysis, and simulation activities performed during the core training program on **VLSI Analog and Mixed-Signal IP Design**, conducted through **VLSI System Design (VSD)** under the **Anurag Institute Chip Design Program**.

The initial training phase explores the interaction between software and processor hardware, providing a practical foundation for understanding how high-level programs are translated into machine instructions and executed by a processor.

> 💡 **Learning Philosophy:** Understand the architecture, inspect the instructions, verify the behavior, and connect software execution to hardware implementation.

---

## 🎯 Learning Roadmap

The training progressively builds knowledge across the following domains:

| 🔹 Domain                   | 📌 Focus Area                                 |
| --------------------------- | --------------------------------------------- |
| Processor Architecture      | RISC-V ISA and RV64I                          |
| Software Compilation        | Native GCC and cross-compilation              |
| Machine-Level Programming   | Assembly and instruction encoding             |
| Processor Execution         | Spike ISA simulator                           |
| Architectural Analysis      | Registers, memory, and integer representation |
| Software-Hardware Interface | API, ABI, ISA, and RTL                        |
| Functional Verification     | Program execution and behavioral validation   |
| VLSI Fundamentals           | RTL, synthesis, and physical design concepts  |

---

## 📚 Training Modules

| 📅 Module | 🧠 Technical Focus            | 📖 Documentation                                                                      |
| --------- | ----------------------------- | ------------------------------------------------------------------------------------- |
| Day 01    | RISC-V ISA & GNU Toolchain    | [Explore Day 01 →](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-01/README.md) |
| Day 02    | ABI & Basic Verification Flow | [Explore Day 02 →](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-02/README.md) |

### 🟢 DAY 01 — RISC-V ISA & GNU Toolchain

**Objective:** Explore the RISC-V instruction set architecture and understand the transformation of C programs into executable machine instructions.

#### 🔍 Concepts Explored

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

#### ⚙️ Hands-on Experiments

- Developed and executed C programs for summation.
- Cross-compiled C applications targeting RV64I.
- Executed RISC-V binaries through Spike.
- Inspected generated assembly and machine instructions.
- Analyzed register values and instruction behavior.
- Verified signed and unsigned integer limits.

📂 **Detailed Documentation:** [Day 01 — ISA & GNU Toolchain](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-01/README.md)

---

### 🔵 DAY 02 — ABI & Basic Verification Flow

**Objective:** Understand processor register conventions, memory operations, instruction formats, and C–Assembly interoperability.

#### 🔍 Concepts Explored

- Application Programming Interface (API)
- Application Binary Interface (ABI)
- API vs ABI vs ISA vs RTL
- RV64 register architecture
- Register naming and ABI mapping
- Caller-saved and callee-saved registers
- Function arguments and return values
- Memory addressing and doubleword operations
- Load, Add, and Store instructions
- R-type, I-type, and S-type instruction formats
- C and RISC-V Assembly interoperability
- Compilation, assembly, and linking
- Basic functional verification methodology

#### ⚙️ Hands-on Experiments

- Studied architectural register conventions.
- Examined memory access and instruction encoding.
- Integrated C programs with assembly routines.
- Compiled and linked multiple source files.
- Simulated the resulting executable using Spike.
- Verified the summation of integers from 1 to 9.

**Expected Result:**

```text
Sum = 1 + 2 + 3 + ... + 9
Sum = 45
```

📂 **Detailed Documentation:** [Day 02 — ABI & Verification](https://github.com/Moursagna/VSD-RISCV/blob/main/Day-02/README.md)

---

## 🛠️ Development Environment

The following tools form the experimental and simulation environment.

| Tool / Technology    | Application                       |
| -------------------- | --------------------------------- |
| RISC-V ISA           | Architectural specification       |
| RV64I                | 64-bit base integer instructions  |
| C Programming        | Algorithm development             |
| RISC-V Assembly      | Machine-level programming         |
| GCC                  | Native compilation                |
| RISC-V GNU Toolchain | Cross-compilation and linking     |
| Objdump              | Instruction disassembly           |
| Spike                | ISA simulation and debugging      |
| Proxy Kernel         | Runtime support                   |
| Linux                | Development environment           |
| GitHub Codespaces    | Cloud-based development           |
| Git & GitHub         | Version control and documentation |

---

## 📊 Experimental Results

The following table summarizes the practical results obtained during the training.

| 🧪 Experiment                  |    ✅ Verified Output |
| ------------------------------ | -------------------: |
| Native C summation: 1 to 12    |                   78 |
| RISC-V summation: 1 to 15      |                  120 |
| Unsigned 64-bit maximum        | 18446744073709551615 |
| Signed 64-bit maximum          |  9223372036854775807 |
| Signed 64-bit minimum          | -9223372036854775808 |
| C + Assembly summation: 1 to 9 |                   45 |

### 🧮 Integer Representation

For a 64-bit integer:

**Unsigned range**

[
0 \leq x \leq 2^{64}-1
]

**Signed range (Two's Complement)**

[
-2^{63} \leq x \leq 2^{63}-1
]

These experiments demonstrate the relationship between numerical representation, register width, and processor-level execution.

---

## 🏗️ Software-to-Silicon Abstraction

The training introduces the layered execution model connecting software development to hardware implementation.

```text
        ┌───────────────────────────┐
        │     Application (C)      │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │ Compiler / Assembler      │
        │ Linker                    │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │    RISC-V Executable      │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │ Instruction Set (ISA)     │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │ Processor Microarchitecture│
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │      RTL Design           │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │      Logic Synthesis      │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │      Physical Design      │
        └─────────────┬─────────────┘
                      ▼
        ┌───────────────────────────┐
        │     Silicon Hardware      │
        └───────────────────────────┘
```

### 🔬 Architectural Perspective

- **ISA:** Defines the instructions and architectural behavior visible to software.
- **Microarchitecture:** Defines the internal processor organization used to implement the ISA.
- **RTL:** Describes hardware functionality using a register-transfer-level representation.
- **Synthesis:** Converts RTL into a gate-level implementation.
- **Physical Design:** Transforms the synthesized circuit into a physical layout suitable for fabrication.

The experiments completed so far primarily focus on software compilation, architectural behavior, machine-level analysis, and functional simulation.

---

## 📁 Repository Organization

```text
VSD-RISCV/
│
├── README.md
│
├── Day-01/
│   ├── README.md
│   └── images/
│
└── Day-02/
    ├── README.md
    └── images/
```

Each training module contains its own technical documentation, practical implementation details, simulation observations, and supporting screenshots.

---

## 🧠 Technical Skills Developed

| Category            | Learning Outcome                                 |
| ------------------- | ------------------------------------------------ |
| Architecture        | RISC-V ISA and RV64I fundamentals                |
| Programming         | C and assembly language                          |
| Toolchain           | Compilation, cross-compilation, and linking      |
| Debugging           | Instruction disassembly and register inspection  |
| Data Representation | Signed and unsigned integer limits               |
| Memory              | Addressing and load/store operations             |
| ABI                 | Register conventions and function interfaces     |
| Verification        | Execution and result validation                  |
| VLSI                | Understanding the architecture-to-RTL connection |

---

## 📈 Training Progress

\<p align="center">   \<img src="[https://img.shields.io/badge/Day%2001-Completed-success?style=flat-square](https://img.shields.io/badge/Day%2001-Completed-success?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Day%2002-Completed-success?style=flat-square](https://img.shields.io/badge/Day%2002-Completed-success?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Training-Ongoing-blue?style=flat-square](https://img.shields.io/badge/Training-Ongoing-blue?style=flat-square)" /> \</p>

**Current Status:** 🚧 In Progress

This repository will continue to evolve with upcoming training modules, new experiments, RTL development, verification activities, and further exploration of processor architecture and VLSI implementation.

---

## 🙏 Acknowledgements

Special thanks to:

- **VLSI System Design (VSD)** for the training resources and practical learning environment.
- **Anurag University** for providing the opportunity to participate in the chip design training program.
- **The RISC-V Open-Source Community** for its architecture specifications, tools, and simulation ecosystem.

The lecture illustrations referenced in the day-wise documentation belong to their respective creators.

---

\<p align="center">   \<b>⚡ Learn the Architecture | 🔧 Explore the Instructions | 🚀 Build the Hardware\</b> \</p>

\<p align="center">   \<i>Documenting the journey from software execution to silicon implementation.\</i> \</p>
