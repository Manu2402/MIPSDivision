# MIPSDivision

*Signed integer division in MIPS32 Assembly, written without the built-in `div` instruction and backed by a hardware exception handler.*

![MIPS32](https://img.shields.io/badge/ISA-MIPS32-blue) ![Assembly](https://img.shields.io/badge/Language-Assembly-lightgrey) ![License](https://img.shields.io/badge/License-MIT-green)

## 🔎 overview/

MIPSDivision is a MIPS32 assembly program that computes the quotient and remainder of two signed integers entered by the user. It doesn't use the CPU's built-in division pseudo-instruction: division is implemented through repeated subtraction, and the divide-by-zero case goes through a real exception handler wired into the `.ktext` exception vector.

- **Why:** It started as an academic assignment, but I set myself a further goal: to understand how a CPU reacts to an illegal operation at the hardware level, without trusting a pseudo-instruction to fail gracefully.
- **What I learned:**
  - How to program close to the hardware on an architecture that is *older and stricter* than anything I use day to day, where every register follows a manual contract (ABI) that no compiler enforces.
  - How MIPS exception handling works: trapping into `.ktext`, inspecting the Cause and EPC registers, and rewriting the return address to redirect execution.
  - How to think in instruction-level control flow (delay slots, branch-and-fallthrough) that higher-level languages normally hide.
- **My role:** Solo project, built in two days.
- **Status:** Complete, as a self-contained, single-file program.

## 🕹️ functional/

### Quick start

**Requirements**

- A MIPS simulator that supports syscalls and exception handlers, such as [MARS](https://dpetersanderson.github.io/) or QtSpim

**Setup**

1. Download and open MARS (or QtSpim).
2. Load `MIPSDivision.asm`.
3. Assemble and run.

There is no prebuilt binary: the program runs directly from source in the simulator.

### Usage

The program is entirely console-driven:

1. On launch, it prints a welcome message.
2. It asks for the **first number**.
3. It asks for the **second number**.
4. If the second number is `0`, an exception is thrown, an error message is printed and the program asks for the second number again. It doesn't crash and doesn't need a restart.
5. Otherwise, it prints the **quotient** and the **remainder**, then exits cleanly (`exit code 0`).

### Configuration

There is no runtime configuration. The two integers, entered interactively, are the only input.

### Tech stack

- **Language:** MIPS32 Assembly
- **Runtime/target:** MIPS32 simulator (no physical hardware needed)

## ⚙️ technical/

### Architecture

A single `.text` program with three logical blocks:

- **`main`**: the entry point. It handles I/O (prompts, reads, printing results) and orchestrates the calls to `division` and `evaluate`.
- **`division`**: normalizes both operands to positive, then computes the unsigned magnitude of quotient and remainder via repeated subtraction.
- **`evaluate`**: re-applies the correct sign to quotient and remainder from the original signs of the two operands, following standard signed-division rules.

A dedicated **exception handler** lives in `.ktext` at `0x80000180`, the standard MIPS32 exception vector address.

**ABI (register contract)**

| Register | Role |
|---|---|
| `$a0` | First number |
| `$a1` | Second number |
| `$s0` | Quotient |
| `$s1` | Remainder |

### Key algorithms & data structures

Division follows the naive, manual approach that a hardware `div` circuit would normally abstract away:

1. Both operands are sign-checked with `slti`. Negative operands are flipped to positive (`mul ×-1`), so the core loop only deals with magnitudes.
2. The divisor is repeatedly subtracted from the dividend until the remainder becomes negative, accumulating the quotient along the way. A branch-delay-slot trick increments and decrements the quotient counter (`$s0`) correctly around the loop-exit branch.
3. Once the loop exits, `evaluate` restores the signs from the original operands, matching signed integer division semantics. For example, two negative operands negate the remainder, while a negative dividend alone negates both quotient and remainder.

The algorithm is **O(n)**, where n is the number of subtractions. I accepted that trade-off on purpose.

### Design decisions

**A real hardware exception for divide-by-zero**

- **Options:** The "safe" approach would have been to check for zero with a branch and print an error.
- **Choice:** I routed the case through a **real hardware exception**. When the second operand is `0`, the program triggers a `syscall` on purpose and traps into the exception vector at `0x80000180`. The handler reads the faulting address from `$14` (EPC), overwrites it with the address of the `retry` label and returns with `eret`. Execution resumes as if the user had simply been asked for input again.
- **Cost:** I had to reason about coprocessor 0 registers and the exact mechanics of exception return, where ordinary control flow would have avoided the crash.

### Testing

I tested it manually in the simulator across the sign combinations that `evaluate` branches on: positive/positive, negative/positive, positive/negative and negative/negative. I also tested the divide-by-zero path, to confirm that the exception handler loops back to `retry` and the program doesn't terminate.

## License & credits

Released under the [MIT License](LICENSE).
