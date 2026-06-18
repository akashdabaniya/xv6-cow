# Copy-On-Write in xv6

This repository contains an optimized version of the **xv6 RISC-V** operating system, implementing advanced memory management concepts.

**Tech Stack**: C, xv6, OS Internals, Memory Management

## 🌟 Key Features

1. **Copy-on-Write (COW) Fork**
   - Radically optimized the `fork()` system call. Instead of duplicating the entire address space, parent and child processes share the same physical pages mapped as read-only.
   - Designed to dramatically reduce memory footprint and speed up process creation at scale.

2. **Demand Paging & Page Ownership**
   - Implemented an array-based reference counting mechanism (`ref_cnt`) to track page ownership across multiple processes and reduce redundant copies.
   - Defer physical memory allocation until a process attempts to write to a shared page.

3. **Race Condition Handling**
   - Managed concurrency during page faulting using dedicated spinlocks (`reflock`), ensuring correct reference counts and reliable page-fault resolution across multiple CPUs.

## 🛠️ Modified Core Subsystems

- `kernel/kalloc.c`: Extended physical memory allocator with reference counting capabilities.
- `kernel/vm.c`: Overhauled memory mapping routines (`uvmcopy` and `copyout`) to establish read-only shared mappings on fork.
- `kernel/trap.c`: Added logic to intercept hardware exceptions (`scause = 15`, Store Page Fault) and resolve them by allocating independent copies dynamically.
- `kernel/riscv.h`: Introduced new hardware PTE flags (`PTE_COW`).

## 🚀 How to Run

To compile and run this operating system in the QEMU emulator, you will need the RISC-V cross-compiler toolchain installed on your machine.

**On macOS (Homebrew):**
```bash
brew tap riscv/riscv
brew install riscv-tools
brew install qemu
```

**Running the OS:**
```bash
make qemu
```
Once inside xv6, you can run normal shell commands, or run `cowtest` (if available in user programs) to verify the Copy-on-Write efficiency!
