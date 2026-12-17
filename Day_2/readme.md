# 🚀 Day 02 | Application Binary Interface (ABI) and Basic Verification Flow

## 📌 Overview

Day 02 of the **VSD RISC-V Architecture and VLSI Design Training** focused on the Application Binary Interface (ABI), RISC-V register organization, memory addressing, base integer instruction formats, and integration of C programs with assembly language routines.

The practical session explored the relationship between software conventions and processor architecture using the **RISC-V GNU Toolchain and Spike ISA Simulator** in GitHub Codespaces.

🎯 The objective was to understand how software components interact at the binary level, how RISC-V instructions access memory and registers, and how a mixed C and assembly program can be compiled, linked, simulated, and functionally verified.

---

## 📚 Table of Contents

- 🔹 Application Binary Interface (ABI)
- 🔹 API, ABI, ISA, and RTL Abstraction
- 🔹 RV64I Memory and Register Organization
- 🔹 Load, Add, and Store Instructions
- 🔹 RISC-V Instruction Encoding
- 🔹 ABI Register Mapping and Calling Conventions
- 🔹 Lab Work Using ABI Function Calls
- 🔹 C and Assembly Language Integration
- 🔹 Compilation, Linking, and Spike Simulation
- 🔹 Basic Functional Verification Flow
- 🔹 Tools and Technologies
- 🔹 Learning Outcomes
- 🔹 Conclusion

---

## 🔹 1. Application Binary Interface (ABI)

### 📖 1.1 Introduction to API, ABI, ISA, and RTL

An **Application Binary Interface (ABI)** defines the conventions that allow separately compiled binary components to interoperate.

It specifies important rules such as:

- Register usage and function calling conventions
- Function argument passing
- Return value conventions
- Stack organization and alignment
- Data representation and binary compatibility

The ABI acts as a bridge between compiled software components and the processor's architectural resources.

### 🔄 Software and Hardware Abstraction

| Interface | Purpose |
|:---|:---|
| API | Source-level interface to functions and libraries |
| ABI | Binary-level conventions for interoperability |
| ISA | Programmer-visible instructions and architectural state |
| RTL | Hardware implementation of register transfers and digital logic |

💡 **Key Concept**

The ISA defines what instructions do, while the ABI defines how software uses architectural resources consistently.

An operating system may also define a system-call ABI for requesting kernel services. The system-call convention is distinct from the ordinary function calling convention.

---

### 🧠 1.2 Memory Allocation and Register Organization

The RV64I architecture provides **32 integer registers (x0–x31)**, each 64 bits wide.

- XLEN = 64 bits
- x0 always reads as zero
- Memory is byte-addressable
- Load and store instructions transfer data between memory and registers

### 📊 Data Units

| Data Unit | Bits | Bytes |
|:---|:---:|:---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

### 💻 Memory Addressing Example

```asm
ld x8, 16(x23)
```

**Instruction Breakdown**

| Component | Description |
|:---|:---|
| `ld` | Load doubleword instruction |
| `x8` | Destination register (rd) |
| `x23` | Base address register (rs1) |
| `16` | Signed immediate offset in bytes |

The effective memory address is calculated as:

\[
EA = x23 + 16
\]

If `x23 = 0`, the effective address is 16.

The instruction loads eight bytes from addresses 16 through 23 into register x8.

In a little-endian system, the lowest-addressed byte occupies the least significant eight bits of the loaded register.

📌 For an array of 64-bit elements:

\[
Address(i)=Base+8i
\]

The offset 16 therefore accesses the third element of a zero-indexed array.

---

### ⚙️ 1.3 Load, Add, and Store Instructions

RISC-V follows a **Load-Store Architecture**, where arithmetic operations are performed using registers, while explicit load and store instructions access memory.

### 💻 Assembly Instruction Sequence

```asm
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

**Execution Flow**

1. Load a 64-bit value from memory into x8.
2. Add the value stored in x24 to x8.
3. Store the resulting value at the memory address x23 + 8.

### 📊 Instruction Operations

| Instruction | Format | Operation |
|:---|:---:|:---|
| `ld` | I-type | Load a 64-bit value from memory |
| `add` | R-type | Add two register values modulo \(2^{64}\) |
| `sd` | S-type | Store a 64-bit register value to memory |

---

### 🔢 1.4 RISC-V Instruction Encoding

The base RV64I instructions are **32 bits wide**, even though the integer registers are 64 bits wide.

RISC-V uses different instruction formats depending on the operation being performed.

### 📊 Instruction Formats

| Format | Bits 31–25 | Bits 24–20 | Bits 19–15 | Bits 14–12 | Bits 11–7 | Bits 6–0 |
|:---|:---|:---|:---|:---|:---|:---|
| R-type | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I-type | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S-type | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |

### 🧩 Instruction Fields

- `opcode` – Identifies the instruction operation class.
- `rd` – Destination register.
- `rs1` – First source register.
- `rs2` – Second source register.
- `funct3` and `funct7` – Further specify the operation.
- `imm` – Immediate value used by the instruction.

For I-type loads, the immediate is a contiguous 12-bit field.

For S-type stores, the immediate is divided into two fields because the instruction requires two source registers and does not have a destination register.

### 📌 Instruction Encoding Fields

| Instruction | Opcode | funct3 | funct7 |
|:---|:---:|:---:|:---:|
| `ld` | 0000011 | 011 | — |
| `add` | 0110011 | 000 | 0000000 |
| `sd` | 0100011 | 011 | — |

These fields are decoded by the processor's instruction decoder to control register-file access, immediate generation, ALU operations, and memory access.

---

### 🗂️ 1.5 RISC-V ABI Register Mapping

The ABI assigns conventional names and responsibilities to the architectural registers.

These names are **aliases for the existing hardware registers**, not additional registers.

### 📊 Register Convention Table

| Register | ABI Name | Usage | Preserved Across Calls? |
|:---|:---|:---|:---:|
| x0 | zero | Hardwired zero | Immutable |
| x1 | ra | Return address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | Fixed |
| x4 | tp | Thread pointer | Fixed |
| x5–x7 | t0–t2 | Temporaries | No |
| x8 | s0/fp | Saved register / frame pointer | Yes |
| x9 | s1 | Saved register | Yes |
| x10–x11 | a0–a1 | Arguments and return values | No |
| x12–x17 | a2–a7 | Function arguments | No |
| x18–x27 | s2–s11 | Saved registers | Yes |
| x28–x31 | t3–t6 | Temporaries | No |

### 🔍 Caller-Saved and Callee-Saved Registers

**Caller-Saved Registers**

- Temporary registers t0–t6
- Argument and return registers a0–a7
- Return address register ra

These registers may be overwritten by a called function. The caller must preserve any values it needs afterward.

**Callee-Saved Registers**

- s0–s11

A called function must restore any callee-saved registers that it modifies.

📌 **Technical Note:** The lecture slide labels t3–t6 as callee-saved. According to the standard RISC-V ABI, they are actually caller-saved registers.

Under the standard LP64 calling convention, the stack pointer must be 16-byte aligned on procedure entry and remain aligned during execution.

---

## 🧪 2. Lab Work Using ABI Function Calls

### 🔹 2.1 Summation Algorithm Using Assembly

The lab introduced implementing the computational portion of a C program using a RISC-V assembly routine.

C handles the application-level interface, while assembly implements the arithmetic algorithm.

🎯 **Objective:** Calculate the sum of natural numbers from 1 to 9.

### 📐 Mathematical Representation

\[
S=\sum_{i=1}^{9}i
\]

Using the summation formula:

\[
S=\frac{n(n+1)}{2}
\]

For n = 9:

\[
S=\frac{9(9+1)}{2}
\]

\[
\boxed{S=45}
\]

### 🔄 Algorithm Flow

```text
       Initialize Counter
               |
               v
       Initialize Sum
               |
               v
       Add Counter to Sum
               |
               v
       Increment Counter
               |
               v
       Check Termination
          /         \
       No            Yes
       |              |
       v              v
     Repeat       Return Sum
```

A loop-based implementation initializes an accumulator to zero, adds each integer to it, increments the counter, and terminates after the final integer.

📌 The exact assembly source is not reproduced here because it is not visible in the available lab screenshot.

---

### 🔗 2.2 C and Assembly Function Integration

The standard integer calling convention passes up to eight integer arguments through registers a0–a7.

A single integer result is normally returned in a0.

The ra register holds the return address when a conventional function call is made.

### 🔄 Function Integration Flow

```text
       Main C Program
               |
               | Arguments in a0, a1, ...
               v
       Assembly Function
               |
               | Result in a0
               v
       Main C Program
```

For interoperability:

- The C function declaration must match the assembly routine's symbol name.
- Arguments must follow the ABI calling convention.
- Return values must be placed in the appropriate register.
- Callee-saved registers must be preserved.
- Any allocated stack frame must be properly restored.

### 📁 Lab Source Files

| File | Purpose |
|:---|:---|
| `1to9_custom.c` | C application source |
| `load.S` | RISC-V assembly source linked with the C application |

📌 The `.S` extension conventionally denotes assembly source that is passed through the C preprocessor before assembly.

---

### ⚙️ 2.3 Compilation, Linking, and Spike Simulation

The following command was observed in the practical session.

### 💻 Compilation Command

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

### 🔍 Command Breakdown

| Option / Command | Purpose |
|:---|:---|
| `riscv64-unknown-elf-gcc` | RISC-V GNU cross-compiler driver |
| `-Ofast` | Aggressive compiler optimization |
| `-mabi=lp64` | LP64 integer ABI |
| `-march=rv64i` | RV64I base integer ISA target |
| `-o 1to9_custom.o` | Specifies output filename |

The compiler driver compiles the C source, assembles the assembly source, and links the resulting objects with the required runtime components.

📌 Despite the `.o` suffix, the output is a linked executable because the `-c` option was not specified.

### ▶️ Spike Simulation Command

```bash
spike pk 1to9_custom.o
```

### 📟 Observed Output

```text
bbl loader
Sum of number from 1 to 9 is 45
```

### ✅ Verification Result

The observed output matches the expected mathematical result.

| Test | Expected | Observed | Status |
|:---|:---:|:---:|:---:|
| Sum from 1 to 9 | 45 | 45 | PASS |

This confirms correct functional behavior for the tested application.

---

### 🔬 2.4 Executable Disassembly

The RISC-V executable can be disassembled to inspect the machine instructions generated by the compiler and assembler.

### 💻 Command

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

### 🔍 Purpose

This command:

- Disassembles executable sections.
- Displays machine instructions in assembly form.
- Allows inspection of function calls.
- Helps analyze argument registers and arithmetic operations.
- Provides visibility into branches and return instructions.

📌 The screenshot confirms that the disassembly command was invoked, but does not show the resulting instruction listing. Therefore, no specific instruction sequence or register trace is claimed as an observed result.

---

## 🔄 3. Basic Verification Flow

### 🧪 3.1 Functional Verification at the ISA Level

The completed Spike experiment provides an initial functional check of the compiled RISC-V application.

### 🔄 Verification Flow

```text
       C and Assembly Source
                |
                v
    RISC-V Compilation and Linking
                |
                v
       RISC-V ELF Executable
                |
                v
       Spike Functional Simulation
                |
                v
    Compare Expected and Observed
                |
                v
       Functional Verification
```

### 📊 Test Result

| Test Case | Expected Output | Observed Output | Result |
|:---|:---:|:---:|:---:|
| Summation from 1 to 9 | 45 | 45 | PASS |

📌 This is a single functional test and does not constitute exhaustive verification of the summation routine or processor.

---

### 🖥️ 3.2 Relationship to RTL Verification

Spike models architectural instruction behavior.

RTL simulation evaluates the behavior of a specific hardware implementation, including clocked state transitions, datapath operations, and control logic.

A basic processor verification methodology can use an ISA simulator as a reference model, execute an equivalent program on an RTL processor, and compare architectural results such as register updates and memory writes.

The RTL test environment must support the executable's ISA, memory map, and runtime requirements.

### 📊 Verification Levels

| Verification Level | Purpose |
|:---|:---|
| ISA Simulation | Check architectural program behavior |
| RTL Simulation | Check a specific hardware implementation |
| Gate-Level Simulation | Evaluate behavior of the synthesized netlist |
| Static Timing Analysis | Check timing constraints without functional stimulus |

### 📌 Progress Status

The C and assembly compilation and Spike simulation are evidenced by the available screenshot.

A separate RTL processor verification lab is not evidenced by the supplied images and is therefore not recorded as completed.

---

## 💻 Tools and Technologies

| 🛠️ Tool | 🎯 Purpose |
|:---|:---|
| GitHub Codespaces | Linux development environment |
| RISC-V GNU GCC | Cross-compilation, assembly, and linking |
| RISC-V GNU Objdump | Executable disassembly |
| Spike | Functional ISA simulation |
| RISC-V Proxy Kernel (pk) | Application runtime support |
| GitHub | Version control and technical documentation |

---

## 🏆 Learning Outcomes

Through the Day 02 training and practical session, I developed an understanding of:

- 🔹 The distinction between API, ABI, ISA, and RTL.
- 🔹 RV64 integer register organization and memory architecture.
- 🔹 Byte-addressable memory and base-plus-offset addressing.
- 🔹 Doubleword load and store operations.
- 🔹 RISC-V I-type, R-type, and S-type instruction encoding.
- 🔹 ABI register conventions and function calling mechanisms.
- 🔹 Caller-saved and callee-saved register responsibilities.
- 🔹 C and assembly language interoperability.
- 🔹 Compilation, assembly, and linking of mixed-language programs.
- 🔹 Instruction-level simulation and functional verification using Spike.
- 🔹 The distinction between ISA-level simulation and RTL verification.

---

## 📈 Conclusion

Day 02 established the connection between software calling conventions, instruction encoding, register usage, and processor architecture.

The C and assembly integration experiment demonstrated the successful execution of a mixed-language RISC-V application and verified its expected output using Spike.

These concepts provide an important foundation for further studies in **processor architecture, functional verification, RTL implementation, and ASIC design**.

---

## 🙏 Acknowledgement

I would like to acknowledge:

- **VLSI System Design (VSD)** – For the RISC-V training content and practical learning environment.
- **Anurag University** – For providing the opportunity to participate in the chip design training program.
- **Open-Source RISC-V Community** – For its architecture specifications, development tools, and simulation ecosystem.

📌 The theoretical content is based on VLSI System Design (VSD) training material. The practical screenshot records the GitHub Codespaces lab session.

---

⭐ *Continuously learning, experimenting, and building a foundation in RISC-V architecture and VLSI design.*

