
# Day 1: Introduction to RISC-V ISA and GNU Compiler Toolchain

## Overview
Day 1 covered RISC-V basics, the path from software to hardware, the GNU toolchain, Spike simulation and 64-bit integers. I did the lab work in GitHub Codespaces.

## 1. Introduction to RISC-V

### 1.1 Instruction Set Architecture
RISC-V is an open, modular ISA based on RISC principles. An ISA defines the instructions and registers that software can use, without fixing how a processor is built. RV64I is the 64-bit base integer set, where only loads and stores access memory.

### 1.2 From ISA to layout
The ISA is implemented as a microarchitecture, described in RTL, synthesized into logic cells, then placed and routed into a layout.

![ISA, RTL and layout](images/isa-to-layout.png)

This lecture slide shows the levels of abstraction. PicoRV32 is a 32-bit core and the disassembly shown is RV64, so it does not depict that binary running on that core. I did not do RTL or layout work in this lab.

### 1.3 Software to hardware
![Software to hardware flow](images/software-flow.png)

`C source → preprocessor → compiler → assembly → assembler → object file → linker → executable`

System software handles I/O, memory allocation and other low-level services.

## 2. Lab Work

### 2.1 Native C program: sum of 1 to N
```c
#include <stdio.h>

int main() {
    int i, sum = 0, n = 100;

    for (i = 1; i <= n; ++i) {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);
    return 0;
}
```
![Source code](images/01-sum-code.png)

```bash
gcc sum1ton.c
./a.out
```
Outputs for n = 5, 20 and 100 were 15, 210 and 5050, matching n(n+1)/2.

![Native output](images/02-gcc-output.png)

### 2.2 RISC-V cross-compilation
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```
| Option | Purpose |
|---|---|
| `-Ofast` | Aggressive optimization |
| `-mabi=lp64` | 32-bit `int`, 64-bit `long` and pointers |
| `-march=rv64i` | RV64 base integer target |
| `-o sum1ton.o` | Output file |

Without `-c`, the output is a linked executable despite the `.o` name.

### 2.3 Spike simulation
Spike simulates the instruction set, and the proxy kernel `pk` provides runtime support.

```bash
spike pk sum1ton.o
```
The output is `Sum of numbers from 1 to 100 is 5050` (visible in the screenshot in 2.6).

### 2.4 Disassembly
```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```
**With `-O1`** (`main` at `0x10184`, 15 instructions):

![Start of disassembly](images/03-o1-start.png)
![Runtime routines](images/04-o1-runtime.png)
![main with -O1](images/05-o1-main.png)

A countdown loop remains, but the result 5050 is already computed by the compiler.

**With `-Ofast`** (`main` at `0x100b0`, 12 instructions):

![main with -Ofast](images/06-ofast-main.png)

The loop is removed and 5050 is loaded directly.

### 2.5 LUI encoding
`lui rd, imm` is a U-type instruction. It puts the 20-bit immediate in bits 31–12, clears bits 11–0 and sign-extends the result to 64 bits in RV64.

![LUI encoding](images/lui-encoding.png)

| Bits | Field |
|---|---|
| 31–12 | Immediate |
| 11–7 | Destination register |
| 6–0 | Opcode (`0110111`) |

In my program, `lui a0,0x21` and `addi a0,a0,384` give `0x21180`, the address of the `printf` format string. `lui a2,0x1` and `addi a2,a2,954` give 4096 + 954 = 5050.

### 2.6 Interactive debugging
```bash
spike -d pk sum1ton.o
```
```
until pc 0 100b0
reg 0 a2
reg 0 a0
reg 0 sp
```
Pressing Enter executes one instruction.

![Register a2](images/07-spike-debug-a2.png)
![Stack pointer](images/08-spike-debug-sp.png)

| Register | Before | After the instruction |
|---|---|---|
| `a2` (`lui`) | `0x0` | `0x1000` |
| `sp` (`addi`) | `0x7f7e9b50` | `0x7f7e9b40` |

`a0` reads `0x21000` after its `lui`. The stack pointer drops by 16 bytes to make a stack frame.

### 2.7 Calling assembly from C
`load(0, 10)` adds the numbers 0 to 9 in a loop. Arguments arrive in `a0` and `a1`, and the result returns in `a0`.

![C and assembly source](images/10-asm-call.png)

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
spike pk 1to9_custom.o
```
Expected output: `Sum of number from 1 to 9 is 45`

## 3. Integer Representation

### 3.1 Data sizes
| Unit | Bytes | Bits |
|---|---|---|
| Byte | 1 | 8 |
| Halfword | 2 | 16 |
| Word | 4 | 32 |
| Doubleword | 8 | 64 |

### 3.2 Unsigned 64-bit
The range is 0 to 2^64 − 1.

![Unsigned representation](images/unsigned-64bit.png)

The maximum is **18446744073709551615** (`0xFFFFFFFFFFFFFFFF`). The decimal number on the slide is not the maximum.

### 3.3 Signed 64-bit (two's complement)
| Value | Decimal | Hex |
|---|---|---|
| Maximum | 9223372036854775807 | `0x7FFFFFFFFFFFFFFF` |
| Minimum | −9223372036854775808 | `0x8000000000000000` |
| Minus one | −1 | `0xFFFFFFFFFFFFFFFF` |

### 3.4 Lab results
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```
![Integer limit outputs](images/09-integer-limits.png)

The unsigned maximum matches theory. The signed run printed 2147483647 and −2147483648, which are 32-bit limits, not 64-bit ones. The values 1023, 0 and −1024 came from other trial inputs.

## Tools Used
| Tool | Purpose |
|---|---|
| GitHub Codespaces | Linux environment |
| GCC / RISC-V GCC | Native and cross compilation |
| objdump | Disassembly |
| Spike with `pk` | Simulation and debugging |
| Vim | Editing |

## Learning Outcomes
- Understood the levels from ISA to physical layout.
- Compiled programs natively and for RISC-V.
- Compared `-O1` and `-Ofast` disassembly.
- Traced register and stack pointer changes in Spike.
- Studied signed and unsigned integer ranges.

## Conclusion
Day 1 linked C programs to machine instructions and register state, preparing for ABI and assembly work on Day 2.

## Acknowledgement
Lecture illustrations are from VLSI System Design (VSD) training material. Lab screenshots are from my Codespaces session.
