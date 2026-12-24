# x86-64 Architecture & Linux Systems Programming Reference

<details>
<summary><strong>Table of Contents (14 Sections)</strong></summary>

- [1. CPU Architecture, Execution Model & Registers](#1-cpu-architecture-execution-model-registers)
- [2. Virtual Memory, ELF, Linking & Shared Libraries](#2-virtual-memory-elf-linking-shared-libraries)
- [3. The Hardware Stack](#3-the-hardware-stack)
- [4. Data Representation, Number Bases & Arithmetic](#4-data-representation-number-bases-arithmetic)
- [5. Binary Inspection & Runtime Introspection](#5-binary-inspection-runtime-introspection)
- [6. Linux System Calls, File I/O & Memory Mapping](#6-linux-system-calls-file-io-memory-mapping)
- [7. Control Flow, Jump Tables & CPU Flags (`rflags`)](#7-control-flow-jump-tables-cpu-flags-rflags)
- [8. Byte Ordering (Endianness) & Struct Memory Layout](#8-byte-ordering-endianness-struct-memory-layout)
- [9. Extended Data Movement & String Primitives](#9-extended-data-movement-string-primitives)
- [10. Subroutines & System V AMD64 Calling Convention](#10-subroutines-system-v-amd64-calling-convention)
- [11. Text Encoding, `atoi`/`itoa`, Calculators & `printf`](#11-text-encoding-atoiitoa-calculators-printf)
- [12. Building, Signals, Process Lifecycle & GDB Debugging](#12-building-signals-process-lifecycle-gdb-debugging)
- [13. POSIX Sockets & Multi-Process HTTP Server](#13-posix-sockets-multi-process-http-server)
- [14. Cryptic Acronyms, Mnemonics & Etymology Glossary](#14-cryptic-acronyms-mnemonics-etymology-glossary)

</details>

---

## 1. CPU Architecture, Execution Model & Registers

A modern CPU executes machine code using the **Fetch–Decode–Execute cycle**:
1. **Fetch:** Read the next machine instruction from memory at the address in `rip` (Instruction Pointer), then advance `rip` past that instruction.
2. **Decode:** Translate the raw opcode bytes into control signals identifying the operation and its operands.
3. **Execute:** Perform the arithmetic/logic in the **ALU** (Arithmetic Logic Unit), read/write memory via the Load/Store unit, or update `rip` on a branch.

A **CPU register** is a tiny, ultra-fast storage location built directly inside the processor core. Accessing registers takes ~1 clock cycle (sub-nanosecond), whereas L1/L2/L3 caches take ~4–40 cycles and main RAM takes ~100–300 cycles. Virtually all arithmetic, logic, and address calculations happen inside registers.

x86-64 provides **16 general-purpose 64-bit integer registers**, **16 SIMD/floating-point vector registers** (`xmm0`–`xmm15`, 128-bit e**X**tended **MM**X; extended to `ymm`/`zmm` with **AVX** — Advanced Vector Extensions; **SIMD** = Single Instruction, Multiple Data), the instruction pointer (`rip`), and the status flags register (`rflags`).

### Register Names & Roles

| Register | Stands&nbsp;For | General Role | Syscall Role |
| :--- | :--- | :--- | :--- |
| **`rax`** | **R**egister&nbsp;**A**ccumulator | Primary workspace for math and logic; holds a function's **return value** and acts as the lower 64 bits (and quotient) in `mul`/`div` (**caller-saved**). | Tells the kernel **which syscall to run** (`0`=`read`, `1`=`write`, `60`=`exit`), then holds the **result** (bytes transferred, new `fd`, or negative `-errno`). |
| **`rdi`** | **R**egister&nbsp;**D**estination&nbsp;**I**ndex | Passes the **1st argument** to a function; in hardware string/memory instructions (`rep movsb`/`stosb`), points to the **destination buffer** being written to (**caller-saved**). | **1st arg:** identifies **what to act on**—the file/socket descriptor (`fd`) for `read`/`write`/`close`, the file path string for `open`, or the exit code for `exit`. |
| **`rsi`** | **R**egister&nbsp;**S**ource&nbsp;**I**ndex | Passes the **2nd argument** to a function; in hardware string/memory instructions (`rep movsb`), points to the **source buffer** being copied from (**caller-saved**). | **2nd arg:** provides the **data or options**—the memory buffer (`buf`) to read into or write from, access `flags` for `open`, or address struct (`sockaddr`) for `bind`. |
| **`rdx`** | **R**egister&nbsp;**D**ata | Passes the **3rd argument** to a function; holds the **upper 64 bits** (and remainder) in 128-bit `mul`/`div`, and serves as a 2nd return register for large structs (**caller-saved**). | **3rd arg:** sets the **size or permissions**—how many bytes to `read`/`write`, file permission bits (`mode`) when creating a file with `open`, or struct size (`addrlen`) for `bind`. |
| **`rcx`** | **R**egister&nbsp;**C**ounter | Passes the **4th argument** to a function; tracks **iteration/byte counts** for `loop` and `rep` instructions, and holds variable bit-shift amounts (`cl`) (**caller-saved**). | **Overwritten by the CPU**—hardware automatically saves the return address (`rip`) here when `syscall` runs, so it cannot pass syscall arguments. |
| **`rbx`** | **R**egister&nbsp;**B**ase | General-purpose **callee-saved** register—functions must preserve it, making it ideal for long-lived values (like loop totals or a base divisor) across `call`s. | **Preserved by the kernel**—safe for holding values you need after the syscall finishes (such as total bytes read). |
| **`rsp`** | **R**egister&nbsp;**S**tack&nbsp;**P**ointer | Always points to the **current top of the stack**; automatically adjusted by `push`, `pop`, `call`, and `ret`, and subtracted to allocate local stack buffers (**callee-saved**). | **Preserved by the kernel**—commonly used to allocate temporary buffers or strings on the stack and pass their address in `rdi`/`rsi`. |
| **`rbp`** | **R**egister&nbsp;**B**ase&nbsp;**P**ointer | Stays fixed at the start of the current function's stack space so local variables keep the same offset (like `[rbp - 8]`) even while `rsp` moves up and down (**callee-saved**). | **Preserved by the kernel**—keeps your local stack frame intact across syscalls. |
| **`r8`&nbsp;–&nbsp;`r9`** | **R**egisters&nbsp;**8**&nbsp;–&nbsp;**9** | Pass the **5th & 6th arguments** to a function; otherwise used as temporary **caller-saved** scratch registers for intermediate calculations or pointers. | **5th & 6th args** for syscalls that need extra parameters (e.g., passing the backing `fd` and byte `offset` to `mmap`). |
| **`r10`** | **R**egister&nbsp;**10** | Temporary **caller-saved** scratch register for intermediate values, pointers, or counters that don't need to survive a function call. | **4th arg** (used instead of `rcx` because `syscall` clobbers `rcx`)—passes extra options like mapping `flags` in `mmap` or `rusage` in `wait4`. |
| **`r11`** | **R**egister&nbsp;**11** | Temporary **caller-saved** scratch register for short-lived math or pointer work between calls. | **Overwritten by the CPU**—hardware automatically saves `rflags` here when `syscall` runs. |
| **`r12`&nbsp;–&nbsp;`r15`** | **R**egisters&nbsp;**12**&nbsp;–&nbsp;**15** | General-purpose **callee-saved** registers—guaranteed to survive function calls, making them the go-to storage for persistent pointers, handles, or state. | **Preserved by the kernel**—ideal for keeping long-lived handles like `server_fd`, `client_fd`, and buffer pointers safe across multiple syscalls. |
| **`xmm0`&nbsp;–&nbsp;`xmm15`** | **XMM**&nbsp;SIMD&nbsp;Registers | 128-bit floating-point & vectorized SIMD registers (**caller-saved**). `xmm0`–`xmm7` pass floating-point arguments; `xmm0` holds float/double return values. | Unused for Linux syscall arguments (syscalls only use integer registers). |
| **`rip`** | **R**egister&nbsp;**I**nstruction&nbsp;**P**ointer | Points to the **next machine instruction** to execute; also used as a base for `rip`-relative addressing so PIE binaries can find globals under ASLR. | **Saved into `rcx`** when entering kernel mode, then restored by `sysret` so execution resumes right after `syscall`. |
| **`rflags`** | **R**egister&nbsp;**Flags** | Stores individual **status bits** (`ZF`, `SF`, `CF`, `OF`) updated by `cmp`, `test`, and arithmetic so conditional jumps (`je`, `jg`, `jb`) know whether to branch. | **Saved into `r11`** when entering kernel mode, then restored by `sysret` on return. |

**Caller-saved vs. Callee-saved:**
- **Caller-saved (`rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`–`r11`, `xmm0`–`xmm15`):** A called function can freely overwrite these. If you need a value after `call`, `push` it before and `pop` it after.
- **Callee-saved (`rbx`, `rbp`, `rsp`, `r12`–`r15`):** A called function must restore these before `ret`—safe for values you want to keep across calls. *(See Section 10 for full ABI rules.)*

**Sub-register suffix letters:** `d` = Doubleword (32-bit), `w` = Word (16-bit), `b` = Byte (8-bit), `h` = High byte (bits 8–15), `l` = Low byte (bits 0–7).

**Why the `x` in `rax`/`rbx`/`rcx`/`rdx`?** Legacy 16-bit suffix (*eXtended*) from the 8086, meaning the combined **H**igh + **L**ow 8-bit pair. The leading letter stays the same (**A**ccumulator, **B**ase, **C**ounter, **D**ata): `ah`/`al` = `ax`, `bh`/`bl` = `bx`, `ch`/`cl` = `cx`, `dh`/`dl` = `dx`.

### Sub-Register Bit Slicing

For backward compatibility with 32-bit, 16-bit, and 8-bit code, you can read or write smaller portions ("slices") of any 64-bit register directly:

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph RAX ["rax — 64-bit QWORD (bits 63..0) · Example: 0x1122334455667788"]
        direction LR
        U32("<b>Upper 32 bits (63..32)</b><br/>0x11223344<br/>Auto-zeroed on 32-bit write<br/>e.g. xor eax, eax → rax = 0")
        subgraph EAX ["eax — 32-bit DWORD (bits 31..0) · 0x55667788"]
            direction LR
            U16("<b>Bits 31..16</b><br/>0x5566<br/>Untouched by ax / al<br/>Use movzx to zero-extend")
            subgraph AX ["ax — 16-bit WORD (bits 15..0) · 0x7788"]
                direction LR
                AH("<b>ah (High Byte)</b><br/>bits 15..8 · 0x77<br/>Legacy 8086 only")
                AL("<b>al (Low Byte)</b><br/>bits 7..0 · 0x88<br/>Byte ops & setcc")
            end
        end
    end

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class U32 neutral
    class U16 code
    class AH trans
    class AL focal
    style RAX fill:#ffffff,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    style EAX fill:#f8fafc,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    style AX fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78350f
```

| 64-bit (`QWORD`) | Lower 32-bit (`DWORD`) | Lower 16-bit (`WORD`) | Lower 8-bit (`BYTE`) |
| :--- | :--- | :--- | :--- |
| `rax` | `eax` | `ax` | `al` |
| `rdi` | `edi` | `di` | `dil` |
| `rsi` | `esi` | `si` | `sil` |
| `rdx` | `edx` | `dx` | `dl` |
| `rcx` | `ecx` | `cx` | `cl` |
| `r10` | `r10d` | `r10w` | `r10b` |
| `r8` | `r8d` | `r8w` | `r8b` |
| `r9` | `r9d` | `r9w` | `r9b` |
| `rsp` | `esp` | `sp` | `spl` |
| `rbp` | `ebp` | `bp` | `bpl` |
| `rbx` | `ebx` | `bx` | `bl` |
| `r12`–`r15` | `r12d`–`r15d` | `r12w`–`r15w` | `r12b`–`r15b` |

### The 32-Bit Zero-Extension Rule

- **Writing to a 32-bit register** (e.g., `mov eax, 1` or `xor eax, eax`) **automatically clears the upper 32 bits** of the 64-bit register to `0`. This is why `xor eax, eax` is the idiomatic, shortest way to zero out all 64 bits of `rax`.
- **Writing to a 16-bit or 8-bit register** (e.g., `mov ax, 1` or `mov al, 1`) **leaves the upper 48 or 56 bits untouched**. When using `al` as an index or 64-bit value, zero the register first (`xor eax, eax`) or use `movzx`.

### Intel vs. AT&T Assembly Syntax

This reference uses **Intel syntax** (`.intel_syntax noprefix`), which matches Intel's manuals and NASM. Because GNU tools (`gcc`, `as`, `objdump`, `gdb`) default to **AT&T syntax** unless told otherwise, knowing both prevents reading operands backward:

| Feature | Intel Syntax (`-M intel`) | AT&T Syntax (GNU default) |
| :--- | :--- | :--- |
| **Operand Order** | `dst, src` (`mov rax, 42`) | `src, dst` (`movq $42, %rax`) |
| **Registers / Immediates** | Plain (`rax`, `42`) | `%` for regs, `$` for immediates (`%rax`, `$42`) |
| **Operand Size** | Prefix qualifier (`DWORD PTR [...]`) | Opcode suffix: `b` (8), `w` (16), `l` (32), `q` (64) (`movl`) |
| **Memory Addressing** | `[base + idx*scale + disp]` | `disp(base, idx, scale)` (e.g., `16(%rbx, %rcx, 8)`) |

---

## 2. Virtual Memory, ELF, Linking & Shared Libraries

Linux programs never access physical RAM directly. The kernel and the CPU's **Memory Management Unit (MMU)** give every process its own isolated **virtual address space**, where each address refers to **1 byte**.

### How Virtual Memory Works

- **Address Range & NULL Guard:** On x86-64 Linux, user space spans `0x0000000000000000` through `0x00007fffffffffff` (~127 TiB). Addresses below `0x10000` stay unmapped so `NULL` pointer dereferences crash immediately.
- **Pages & Page Tables:** Virtual memory is divided into fixed **4 KiB (4,096-byte) pages**. Multi-level **page tables** map each virtual page to a physical RAM frame (or mark it unmapped); the CPU's **TLB** (Translation Lookaside Buffer) caches recent translations.
- **Hardware Permissions:** Every page enforces **Read (`R`)**, **Write (`W`)**, and **Execute (`X`)** permissions. Violating them (or touching an unmapped address) triggers a hardware page fault and terminates the process with `SIGSEGV`.
- **Dynamic Regions:** Beyond the initial ELF segments, `mmap` and `malloc` map additional regions (including shared libraries) at runtime.

### Process Memory Segments & ELF Sections

When the kernel loads an **ELF (Executable and Linkable Format)** binary, it maps distinct sections with specific permissions:

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 6, 'rankSpacing': 10, 'padding': 5}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#94a3b8', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#cbd5e1'}}}%%
flowchart LR
    subgraph VMEM ["Virtual Address Space (High → Low) · Example 64-bit Process"]
        direction TB
        M1["<b>0x7fffffffffff</b> │ Top of User Space (~127 TiB)"]
        M2["<b>0x7fffffffde00</b> │ <b>Stack (RW-)</b> — rsp, locals, ret addrs ↓"]
        M3["<b>0x7ffff7d80000</b> │ <b>mmap / .so (R-X / RW-)</b> — libc.so.6, ld-linux"]
        M4["<b>0x555555559000</b> │ <b>Heap (RW-)</b> — malloc(64), brk ↑"]
        M5["<b>0x555555558040</b> │ <b>.bss (RW-)</b> — static int buf[256] = 0"]
        M6["<b>0x555555558000</b> │ <b>.data (RW-)</b> — int count = 42"]
        M7["<b>0x555555556000</b> │ <b>.rodata (R--)</b> — 'Hello, world\0'"]
        M8["<b>0x555555555000</b> │ <b>.text (R-X)</b> — _start, main (0f 05 = syscall)"]
        M9["<b>0x000000000000</b> │ <b>NULL Guard (---)</b> — &lt; 0x10000 unmapped"]
        M1 ~~~ M2 ~~~ M3 ~~~ M4 ~~~ M5 ~~~ M6 ~~~ M7 ~~~ M8 ~~~ M9
    end

    subgraph MMU ["MMU & Hardware Protection"]
        direction TB
        R1["<b>4 KiB Pages</b> · 4,096 B fixed units"]
        R2["<b>TLB Cache</b> · Fast virt → phys lookup"]
        R3["<b>W^X / NX</b> · Never Writable + Executable"]
        R4["<b>ASLR</b> · Randomizes PIE, Stack, Heap, .so"]
        R5["<b>Page Fault</b> · Bad addr / perm → SIGSEGV (11)"]
        R1 ~~~ R2 ~~~ R3 ~~~ R4 ~~~ R5
    end

    VMEM --> MMU

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class M1,M9 neutral
    class M2,M4,M5,M6 data
    class M3,M7 shared
    class M8 focal
    class R1,R2 code
    class R3,R4 trans
    class R5 danger
    style VMEM fill:#ffffff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    style MMU fill:#f8fafc,stroke:#f43f5e,stroke-width:1.5px,stroke-dasharray: 5 5,color:#881337
```

| Segment / Section | Permissions | Contents & Purpose |
| :--- | :--- | :--- |
| **`.text`** | `R-X` | Compiled machine instructions. Read-only and executable so code cannot overwrite itself. |
| **`.rodata`** | `R--` | Read-only data such as string literals (`"Hello, world\0"`) and constant lookup tables. |
| **`.data`** | `RW-` | Initialized global and static variables known at compile time. |
| **`.bss`** (*Block Started by Symbol*) | `RW-` | Uninitialized global and static variables (zero bytes on disk; zero-filled by the kernel at startup). |
| **Heap** | `RW-` | Dynamic runtime memory (`malloc`, `brk`, `mmap`), growing upward toward higher addresses. |
| **Shared Libs / `mmap`** | Varies | Dynamically loaded `.so` libraries (e.g., `libc.so.6`) and anonymous/file-backed `mmap` regions. |
| **Stack** | `RW-` | Per-thread call frames, return addresses, and local variables, growing downward toward lower addresses. |

### Linking, Shared Libraries (`.so`), PIC/PIE & PLT/GOT

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph BUILD ["Build Time (Compile → Assemble → Link)"]
        direction LR
        SRC("<b>.c / .s</b><br/>Source code<br/>.intel_syntax noprefix")
        ASM("<b>as (Assembler)</b><br/>Machine code +<br/>relocation entries")
        OBJ("<b>.o (Object)</b><br/>ELF relocatable<br/>Unresolved symbols")
        LD("<b>ld (Linker)</b><br/>Resolves symbols &<br/>assigns sections")
        SRC --> ASM --> OBJ --> LD
    end

    subgraph OUTPUT ["Runtime Artifacts (Kernel + ld-linux-x86-64.so.2)"]
        direction LR
        EXEC("<b>ELF Executable (PIE)</b><br/>Entry: _start<br/>call puts@plt → GOT")
        SO("<b>.so (PIC Shared Lib)</b><br/>ld -shared (e.g. libc.so.6)<br/>Shared .text pages in RAM")
        EXEC -. "PLT → GOT (Full RELRO = RO)<br/>or dlopen() / dlsym()" .-> SO
    end

    LD --> EXEC
    LD --> SO

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class SRC neutral
    class ASM code
    class OBJ,SO shared
    class LD trans
    class EXEC focal
    style BUILD fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
    style OUTPUT fill:#f8fafc,stroke:#8b5cf6,stroke-width:1.5px,stroke-dasharray: 5 5,color:#4c1d95
```

- **Static vs. Dynamic Linking:**
  - **Static linking (`-static`):** Copies library code (e.g., `libc.a`) directly into your executable. Self-contained and slightly faster startup, but produces larger binaries and misses shared-library security patches.
  - **Dynamic linking (default on Linux):** Executable stores references to shared objects (`.so`, like `libc.so.6`). At launch, the kernel invokes the dynamic linker (`ld-linux-x86-64.so.2`), which maps each `.so` into memory and resolves external symbols. Multiple processes share a single physical RAM copy of each `.so`'s read-only `.text` pages.
- **PIC / PIE & ASLR:**
  - **PIC (Position-Independent Code):** Code compiled with `rip`-relative addressing so it executes correctly no matter where in virtual memory it is loaded (mandatory for `.so` libraries).
  - **PIE (Position-Independent Executable):** Applies PIC to the main executable so the kernel can randomize code, stack, heap, and library base addresses on every run (**ASLR** — Address Space Layout Randomization).
- **PLT & GOT (How Dynamic Calls Work):** Because a shared library's address changes every run under ASLR, calling an external function like `puts` goes through two tables:
  - **PLT (Procedure Linkage Table, in `.text`):** Tiny executable stub (`call puts@plt`) that jumps indirectly through the function's GOT entry (`jmp QWORD PTR [rip + puts@got]`).
  - **GOT (Global Offset Table, in `.data`/`.got.plt`):** Writable pointer table holding the resolved runtime addresses of imported functions. Under **lazy binding**, the first call jumps to `ld-linux` to resolve `puts` and patch the GOT entry; subsequent calls jump straight to `puts`. *(Full **RELRO** — **Rel**ocation **R**ead-**O**nly — resolves all GOT entries at startup and marks the GOT read-only.)*
- **Runtime Plugin Loading (`dlopen` — **D**ynamic **L**ink **Open** / `dlsym` — **D**ynamic **L**ink **Sym**bol):** Programs can also load a `.so` on demand at runtime using `dlopen("./libplugin.so", RTLD_LAZY)` (*Run-Time Link Dynamic: Lazy*) and look up exported `.global` function pointers with `dlsym(handle, "my_func")`.
- **Controlling Library Resolution:** Inspect dependencies with `ldd ./app`; override search paths with `LD_LIBRARY_PATH=./dir ./app`; inject/hook symbols before `libc` with `LD_PRELOAD=./hook.so ./app` (ignored by **SUID** (**S**et **U**ser **ID** upon execution) binaries for security).

### Pointers, Dereferencing & Indirection Chains

In Intel syntax, square brackets `[...]` **dereference** a memory address (like `*ptr` in C). Without brackets, the operand is the register value or constant itself.

- **Direct load:** `mov rdi, [0x404000]` loads the 8-byte value stored at address `0x404000`.
- **Pointer dereference & self-dereference:** `mov rdi, [rax]` reads the value at the address in `rax`. A register can also dereference itself to replace its own address with the loaded value (`mov rdi, [rdi]`).
- **Pointer offsets:** `[rax + 8]` reads 8 bytes past `rax`; `[rax + 1]` reads the next byte (used for walking strings and struct fields).
- **Stored addresses & double dereference:** Memory addresses are 64-bit integers and can be stored in memory (pointers to pointers, like `argv[1]` at `[rsp + 16]`). Chasing a stored pointer takes **two** dereferences:
  ```asm
  mov rdi, [rax]             # 1st deref: load the stored address
  mov rdi, [rdi]             # 2nd deref: follow that address to load the actual value
  ```

### Addressing Modes, Address Calculation & `lea`

- **Scaled-Index Addressing:** Hardware computes array or struct offsets in one instruction using `[base + index * scale + displacement]`, where `scale` must be `1`, `2`, `4`, or `8`:
  ```asm
  mov rax, 0
  mov rbx, [rsp + rax*8]     # qword at rsp
  inc rax
  mov rcx, [rsp + rax*8]     # next qword (rsp + 8)
  ```
- **`mov` vs. `lea` (Load Effective Address):**
  - `mov rax, [rbx + rcx*8 + 16]` computes the address and **loads 8 bytes from memory** into `rax`.
  - `lea rax, [rbx + rcx*8 + 16]` computes the exact same address and stores the **address itself** in `rax` without touching memory (like `&arr[i]` in C). Compilers also use `lea` as a fast three-operand arithmetic instruction that **does not alter `rflags`**.
- **`rip`-Relative Addressing & Embedded Data (`.asciz` — **ASCII** + **Z**ero terminator):**
  - `rip` always points to the **next** instruction. Under PIE/ASLR, hardcoding a label's absolute address (`mov rdi, path`) fails.
  - Store null-terminated strings in `.rodata` (or after `exit`) using `.asciz`, then load their runtime address with **`lea`** (not `mov`, which reads the string's bytes instead of its address):
    ```asm
    .section .rodata
    path:
        .asciz "/etc/hostname" # Emits ASCII bytes + trailing '\0'

    .section .text
    _start:
        xor rsi, rsi           # O_RDONLY = 0
        lea rdi, [rip + path]  # Assembler encodes delta from next rip to `path`
        mov rax, 2             # SYS_open
        syscall
    ```

### Transfer Sizes (Partials, `movabs` & Pointer Qualifiers)

- **Partial Registers:** The register's width sets the transfer size. An 8-byte write at `0x404000` writes bytes `0x404000`..`0x404007`:
  ```asm
  mov rax, 0x404000
  mov rbx, [rax]             # load 8 bytes
  mov [rax], ebx             # store lower 4 bytes (leaves rbx untouched)
  mov bh, [rax]              # load 1 byte into bh
  ```
- **64-Bit Immediates (`movabs` — **Mov**e **Abs**olute):** Normal `mov` immediates max out at 32 bits (sign-extended to 64). Loading a full 64-bit constant uses `movabs` (e.g., `movabs rbx, 0x4847464544434241`). Read it just like `mov`.
- **Immediate Writes to Memory:** Writing a constant directly to memory requires an explicit size qualifier (zero-padded to fit), otherwise the assembler rejects the instruction:
  - `BYTE PTR [addr]` (1 byte / 8 bits)
  - `WORD PTR [addr]` (2 bytes / 16 bits)
  - `DWORD PTR [addr]` (4 bytes / 32 bits) — e.g., `mov DWORD PTR [rax], 0x1337`
  - `QWORD PTR [addr]` (8 bytes / 64 bits)
  - *NASM note:* Omit `PTR` (e.g., `mov DWORD [rax], 0x1337`).

---

## 3. The Hardware Stack

The stack is a **LIFO** (**L**ast-**I**n, **F**irst-**O**ut) region tracked by `rsp`. It holds program launch data, temporary values, local variables, and function return addresses.

### Downward Growth

On x86-64, the stack grows toward **lower** addresses (`push` decrements `rsp`; `pop` increments it):

- **`push reg`:** `sub rsp, 8` then `mov [rsp], reg`. Leaves `reg` unchanged.
- **`pop reg`:** `mov reg, [rsp]` then `add rsp, 8`. The popped bytes remain in memory; `rsp` simply moves past them.
- **32-bit immediate limit:** `push imm` only accepts up to a 32-bit immediate (sign-extended to 64 bits). For a 64-bit constant, load it into a register first (`movabs rax, 0x...; push rax`).
- **Bulk allocation:** Subtract from `rsp` to reserve space (`sub rsp, 256`), and add it back before returning (`add rsp, 256`).

### Stack Addresses as a Number Line & Frame Directions

Treat stack addresses as a horizontal number line—left is **smaller** addresses (negative offsets from `rsp`), right is **larger** addresses (positive offsets from `rsp`):

```text
smaller addresses                                      larger addresses
...  rsp-0x40      rsp-0x08      rsp      rsp+0x08      rsp+0x40  ...
     <-- push / sub rsp (left)            pop / add rsp (right) -->
     [ Stale callee frame ]     [ret]     [ Caller's local frame ]
```

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph NUMLINE ["Stack Memory Number Line:  push / sub rsp (Left ◄── Lower Addrs)   |   (Higher Addrs ──► Right) pop / add rsp"]
        direction LR
        STALE("<b>[rsp - 0x40] .. [rsp - 0x08]</b><br/>Negative offsets<br/>Stale callee frame / 128B Red Zone<br/>Use lea rsi, [rsp-0x40] before push/call")
        RET("<b>[rsp + 0x00]</b><br/>Current stack top (rsp)<br/>8-byte Return Address<br/>Pushed by call · Popped by ret")
        CALLER("<b>[rsp + 0x08] .. [rsp + 0x40]+</b><br/>Positive offsets<br/>Caller's local variables & outer frames<br/>mov rax, [rsp+0x40] reads caller data")
        STALE --- RET --- CALLER
    end

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class STALE danger
    class RET focal
    class CALLER data
    style NUMLINE fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
```

### Reaching Into the Caller's Frame (Positive Offsets)

Memory protection operates per page, not per function—nothing stops code inside a process from reading beyond its own frame. When a caller runs `call callee`:
1. `call` pushes the 8-byte return address at `[rsp + 0x00]`.
2. The caller's local variables sit at **positive offsets** (`[rsp + 0x08]`, `[rsp + 0x40]`, etc., to the right on the number line).
3. Use `lea rsi, [rsp + 0x40]` to get the address of a buffer in the caller's frame, or `mov rax, [rsp + 0x40]` to load an 8-byte value from it.

### Stale Stack Data (Old Callee Frames — Negative Offsets)

When a callee returns, `ret` only pops the return address and increments `rsp`—**it does not erase the memory** that the callee used for its local variables. That old stack frame stays at **negative offsets** from your current `rsp` until another `call`, `push`, or stack write overwrites it (a classic real-world cause of uninitialized-variable bugs and sensitive-data leaks).

- **Loading a stale value (`mov`):** Reads the 8-byte value at that negative offset into a register:
  ```asm
  call helper                      # Callee writes data into its frame and returns
  mov rax, QWORD PTR [rsp - 0x40]  # Load 8 stale bytes from the old frame as a value
  ```
- **Passing a stale buffer address (`lea`):** Syscalls like `write` need the **memory address** of the first byte in `rsi`, not the bytes themselves—use `lea` instead of `mov`:
  ```asm
  call helper                      # Callee writes a buffer into its frame and returns
  mov rdx, 64                      # byte length
  lea rsi, [rsp - 0x40]            # Compute address of the stale buffer (no memory read)
  mov rdi, 1                       # stdout
  mov rax, 1                       # SYS_write
  syscall
  ```
- **Don't clobber it first:** Any `push` or `call` executed *before* reading the stale data moves `rsp` left and overwrites the old frame.

### Reserving Frames, Initialization & The Red Zone

- **Reserving & Initializing Your Own Frame:** Moving `rsp` left (`sub rsp, 256`) **does not give you zeroed memory**—those bytes still hold stale garbage from earlier code. Always initialize scratch buffers/tables (e.g., zeroing `[rsp]`..`[rsp + 255]`) before reading from them, and restore `rsp` (`add rsp, 256`) before `ret` so `ret` pops the real return address.
- **The Red Zone (System V AMD64 ABI):** On x86-64 Linux, the 128 bytes immediately below `rsp` (`[rsp - 128]`..`[rsp - 1]`) are reserved as a **Red Zone** that signal handlers will not overwrite. **Leaf functions** (functions that make no `call`s) can store locals in `[rsp - 8]`, `[rsp - 16]`, etc., without adjusting `rsp` at all. *(Kernel code disables the Red Zone via `-mno-red-zone`, and any `call` immediately clobbers it.)*
- **Stack Safety (Overflows, Canaries & NX):** Writing past the end of a local stack buffer overwrites **higher addresses**—first saved `rbp`, then the **saved return address** at `[rbp + 8]`, allowing control-flow hijacking on `ret`. Modern compilers and Linux defend against this with **Stack Canaries** (a random secret value checked before `ret`), **NX** (**N**o-e**X**ecute) / **`W^X`** (**W**rite **XOR** e**X**ecute — stack pages are `RW-`, never executable), and **ASLR**.

### Initial Process Stack Layout (`execve`), `argv` (**Arg**ument **V**ector), `envp` (**Env**ironment **P**ointer) & `auxv` (**Aux**iliary **V**ector)

Before jumping to `_start`, the kernel lays out launch metadata at the initial `rsp` and higher addresses. Both `argv[]` and `envp[]` are **NULL-pointer-terminated** arrays of 8-byte string pointers:

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 6, 'rankSpacing': 10, 'padding': 5}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#94a3b8', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#cbd5e1'}}}%%
flowchart LR
    subgraph ISTACK ["Initial Stack at _start (High → Low) · Example: ./app Hi"]
        direction TB
        S1["<b>0x7fffffffeff0</b> │ <b>Env strings</b> — 'HOME=/root\0', 'PATH=/usr/bin\0'"]
        S2["<b>0x7fffffffef80</b> │ <b>Arg strings</b> — './app\0', 'Hi\0'"]
        S3["<b>0x7fffffffee90</b> │ <b>auxv[]</b> — AT_PAGESZ=4096, AT_RANDOM, AT_ENTRY, 0"]
        S4["<b>0x7fffffffee88</b> │ <b>0x0000000000000000</b> — NULL (end of envp[])"]
        S5["<b>0x7fffffffee78</b> │ <b>envp[0..]</b> — 0x7fffffffeff0 → 'HOME=/root'"]
        S6["<b>0x7fffffffee70</b> │ <b>0x0000000000000000</b> — NULL (end of argv[])"]
        S7["<b>[rsp + 16]</b> │ <b>argv[1]</b> — 0x7fffffffef86 → 'Hi'"]
        S8["<b>[rsp + 8]</b> │ <b>argv[0]</b> — 0x7fffffffef80 → './app'"]
        S9["<b>[rsp + 0] ← rsp</b> │ <b>argc</b> — 0x0000000000000002 (2 args)"]
        S1 ~~~ S2 ~~~ S3 ~~~ S4 ~~~ S5 ~~~ S6 ~~~ S7 ~~~ S8 ~~~ S9
    end

    subgraph ACCESS ["Assembly Access Patterns"]
        direction TB
        A1["<b>argc</b> · mov rax, [rsp] → 2"]
        A2["<b>argv[1] ptr</b> · mov rdi, [rsp + 16]"]
        A3["<b>argv[1][0]</b> · mov al, BYTE PTR [rdi] → 'H'"]
        A4["<b>envp[0]</b> · Walk +8B past argv's NULL"]
        A5["<b>GDB Shift</b> · Run env -i ./app for fixed addrs"]
        A1 ~~~ A2 ~~~ A3 ~~~ A4 ~~~ A5
    end

    ISTACK --> ACCESS

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class S1,S2 data
    class S3 shared
    class S4,S6 neutral
    class S5,S7,S8 trans
    class S9 focal
    class A1,A2,A3 code
    class A4 trans
    class A5 danger
    style ISTACK fill:#ffffff,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    style ACCESS fill:#f8fafc,stroke:#10b981,stroke-width:1.5px,stroke-dasharray: 5 5,color:#065f46
```

- **Reading `argv[1]`:** `mov rdi, [rsp + 16]` gets the pointer; `mov al, BYTE PTR [rdi]` gets its first character.
- **Reading `envp[0]`:** When `argc == 1` (no extra args), `argv[0]` is at `[rsp + 8]`, `argv`'s `NULL` is at `[rsp + 16]`, and `envp[0]` sits at `[rsp + 24]`. In general, walk pointers (+8 bytes each) past `argv`'s `NULL` to reach `envp[]`, and past `envp`'s `NULL` to reach `auxv[]`.

### Environment-Driven Stack Alignment & GDB Stack Shift

When launching a program, the kernel **fills the stack backwards** from a high address: env strings first, then arg strings, then metadata, then `auxv[]`/`envp[]`/`argv[]`, and finally `argc` at `rsp`.

- **The Shift Effect:** Every extra byte in environment variables (including `NAME=`, the value, and the trailing `\0`) or arguments pushes `rsp` and `argv[0]` **further left (to smaller addresses)**.
- **The GDB Stack Shift:** By default, GDB inherits your shell's environment *and* injects a few variables of its own (`LINES`, `COLUMNS`, `_`), shifting stack addresses compared to running the binary directly from the shell.
- **Synchronizing Environments (`env -i`):** Run with an empty environment (`env -i`) and explicit `NAME=VALUE` entries so stack addresses stay deterministic and reproducible:
  ```bash
  env -i ./app                        # Clean 0-variable baseline
  env -i PAD=xxxxxxxx ./app           # Exact 1-variable stack shift (counts "PAD=" + value + '\0')
  ```

---

## 4. Data Representation, Number Bases & Arithmetic

At the hardware level, all integers, characters, floats, addresses, and flags are binary bit patterns.

### Number Bases: Binary, Hexadecimal & Decimal

- **Binary (Base 2, `0b`):** Digits `0`–`1`; place values are powers of 2 (`1, 2, 4, 8, 16, 32, 64, 128...`).
- **Hexadecimal (Base 16, `0x`):** Digits `0`–`9` and `A`–`F` (`10`–`15`); place values are powers of 16 (`1, 16, 256, 4096...`).
- **Why Hex?** Decimal lacks clean bit boundaries ($\log_2(10) \approx 3.32$ bits per digit), making decimal-to-binary mental math messy. One hex digit represents **exact 4 bits (1 nibble)**, and two hex digits represent **1 byte (8 bits)**—so you only ever memorize 16 patterns.

| Hex | Dec | Binary | Hex | Dec | Binary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | 0 | `0000` | `8` | 8 | `1000` |
| `1` | 1 | `0001` | `9` | 9 | `1001` |
| `2` | 2 | `0010` | `A` | 10 | `1010` |
| `3` | 3 | `0011` | `B` | 11 | `1011` |
| `4` | 4 | `0100` | `C` | 12 | `1100` |
| `5` | 5 | `0101` | `D` | 13 | `1101` |
| `6` | 6 | `0110` | `E` | 14 | `1110` |
| `7` | 7 | `0111` | `F` | 15 | `1111` |

**Converting Between Bases by Hand:**
- **Binary ↔ Hex:** Group binary into 4-bit chunks from the right and swap each chunk with its hex digit (e.g., `1110 0011` → `0xe3`). Going hex → binary expands each hex digit to all 4 bits including leading zeros (`0x0a` → `0000 1010`).
- **Binary or Hex → Decimal:** Multiply each digit by its place value and sum:
  - `0b10110` = $16 + 0 + 4 + 2 + 0 = 22$
  - `0x2F` = $(2 \times 16) + 15 = 47$
- **Decimal → Binary or Hex (Repeated Division):** Divide repeatedly by the target base (`2` or `16`), record the **remainders**, and read them **bottom-to-top**:
  ```text
  Decimal 214 -> Hex:
    214 / 16 = 13 remainder 6
     13 / 16 =  0 remainder 13 (D)
  Read bottom-to-top -> 0xD6
  ```

### Binary & Hex Arithmetic by Hand

Addition and subtraction work identically to base-10, except you **carry/borrow the base** (`2` in binary, `16` in hex):

- **Binary Addition:** `0+0=0`, `0+1=1`, `1+1=10` (write `0`, carry `1`), `1+1+1=11` (write `1`, carry `1`).
- **Hex Addition:** Add digits in decimal; if the sum $\ge 16$, subtract `16` and carry `1` to the next column:
  ```text
      1  (carry)
    0x2B     (B = 11)
  + 0x18     (11 + 8 = 19 -> 19 - 16 = 3, carry 1)
  ------
    0x43     (2 + 1 + 1 = 4)
  ```
- **Hex Subtraction:** If the top digit is smaller, borrow `1` from the left column—which adds **`16`** to the current column:
  ```text
    0x43     (borrow 1 from 4 -> 3; 3 + 16 = 19)
  - 0x18     (19 - 8 = 11 = B; 3 - 1 = 2)
  ------
    0x2B
  ```

### Signed vs. Unsigned, Two's Complement & Overflow

Hardware doesn't tag a register as "signed" or "unsigned"—the **exact same bit pattern** is interpreted differently depending on the instruction (`jb` vs. `jl`, `div` vs. `idiv`, `shr` vs. `sar`).

- **Why Two's Complement?** A naive sign-magnitude bit creates **two zeros** (`0x00` = `+0`, `0x80` = `-0`) and requires separate signed/unsigned ALU circuits. Two's complement gives a single zero (`0x00`), keeps the MSB as the sign bit (`0` = non-negative, `1` = negative, weight $-2^{N-1}$), and makes normal binary addition/subtraction identical for signed and unsigned values (`0x01 - 0x02` borrows and wraps to `0xFF = -1`; `0xFF + 0x01` wraps to `0x00`).

| Bit Width | Unsigned Range (`0` to $2^N - 1$) | Signed Range ($-2^{N-1}$ to $2^{N-1} - 1$) | `-1` in Hex |
| :--- | :--- | :--- | :--- |
| **8-bit (`BYTE`)** | `0` to `255` | `-128` to `+127` | `0xFF` |
| **16-bit (`WORD`)** | `0` to `65,535` | `-32,768` to `+32,767` | `0xFFFF` |
| **32-bit (`DWORD`)** | `0` to `4,294,967,295` | `-2,147,483,648` to `+2,147,483,647` | `0xFFFFFFFF` |
| **64-bit (`QWORD`)** | `0` to $2^{64}-1$ | $-2^{63}$ to $2^{63}-1$ | `0xFFFFFFFFFFFFFFFF` |

- **Negate a number (Positive ↔ Negative) by hand — "Flip & Add 1":**
  1. Write the positive number in binary padded to width $N$.
  2. **Invert all bits** (`0` ↔ `1`, one's complement — `not`).
  3. **Add `1`** (which is why `~x == -x - 1`, so `~5 == -6`).
  ```text
  Find -5 in 8-bit two's complement:
    +5        = 0000 0101  (0x05)
    Flip bits = 1111 1010  (0xFA)
    Add 1     = 1111 1011  (0xFB = -5 signed, or 251 unsigned)
  ```
- **Fast Signed ↔ Unsigned Conversion ($N$-bit):**
  - If MSB is `0`, signed and unsigned are **identical**.
  - If MSB is `1`: $\text{signed} = \text{unsigned} - 2^N$ and $\text{unsigned} = \text{signed} + 2^N$.
- **Integer Overflow & Wraparound:** Fixed-width integers wrap modulo $2^N$:
  - **Unsigned overflow/underflow** sets **`CF = 1`** (e.g., 8-bit `0xFF + 1 = 0x00`; `0x00 - 1 = 0xFF`).
  - **Signed overflow** sets **`OF = 1`** when adding two same-sign numbers produces the opposite sign (e.g., 8-bit `0x7F (+127) + 1 = 0x80 (-128)`).

### Floating-Point Representation (IEEE 754 Overview)

Floating-point numbers are stored in `xmm` registers using **IEEE 754** scientific binary notation $(-1)^S \times 1.\text{mantissa} \times 2^{\text{exponent} - \text{bias}}$:

| Type | Total Bits | Sign (`S`) | Exponent (Biased) | Fraction / Mantissa |
| :--- | :--- | :--- | :--- | :--- |
| **`float`** (single) | 32 | 1 bit (bit 31) | 8 bits (bias `127`) | 23 bits (~7 decimal digits) |
| **`double`** (double) | 64 | 1 bit (bit 63) | 11 bits (bias `1023`) | 52 bits (~15–17 decimal digits) |

- **Special values:** All-1s exponent with zero mantissa = $\pm\infty$; all-1s exponent with nonzero mantissa = `NaN`; all-0s exponent = `±0.0` (or subnormal numbers).
- **Key instructions:** `movss`/`addss`/`mulss` (32-bit scalar float), `movsd`/`addsd`/`mulsd` (64-bit scalar double), `ucomisd` (compare doubles and set `ZF`/`CF`), `cvtsi2sd` / `cvttsd2si` (convert int ↔ double).

### Bit Shifting, Rotation & Common Bit Tricks

- **Shifts:** `shl` shifts left (drops high bits, fills `0` on right); `shr` shifts right logically (drops low bits, fills `0` on left); `sar` shifts right arithmetically (copies sign bit into top bits).
- **Rotations:** `rol` / `ror` wrap shifted-out bits back into the opposite end instead of discarding them (common in cryptography and hashing).

| Goal | Instruction(s) | How It Works |
| :--- | :--- | :--- |
| **Zero a register** | `xor eax, eax` | Anything XORed with itself is `0` (and 32-bit write clears upper 32 bits). |
| **Even or odd** | `and rax, 1` or `test al, 1` | Checks bit 0 (LSB): `0` = even (`jz`), `1` = odd (`jnz`). Add `xor rax, 1` to return `1` for even, `0` for odd. |
| **Mask bits (`LOBYTE` — **Lo**w **Byte**)** | `and rax, 0xff` | Keeps bits where the mask has `1`s (lowest 8 bits `0x00`–`0xff`) and clears the rest to `0`. |
| **Extract 2nd byte (bits 8..15)** | `shr rax, 8; and rax, 0xff` | Shifts byte 1 down to bits `0..7`, then masks off everything above it. |
| **Fast modulo by $2^n$** | `and rax, (2^n - 1)` or `al`/`ax` | `x % 256` is just `al` (or `and rax, 0xff`); `x % 65536` is `ax`—much faster than `div`. |
| **Set specific bits** | `or al, 0x20` | Forces bit 5 to `1` while leaving all other bits unchanged. |
| **Clear specific bits** | `and al, 0xdf` | `0xdf` = `11011111`; clears bit 5 to `0` while keeping all other bits intact. |
| **Lowercase ASCII letter** | `or al, 0x20` | Sets bit 5 (`'A'` `0x41` → `'a'` `0x61`). Safe on `'A'`–`'Z'`. |
| **Uppercase ASCII letter** | `and al, 0xdf` | Clears bit 5 (`'a'` `0x61` → `'A'` `0x41`). Safe on `'a'`–`'z'`. |
| **Swap ASCII case** | `xor al, 0x20` | Flips bit 5 (`'A'` ↔ `'a'`). Only safe on letters (`'A'`–`'Z'` / `'a'`–`'z'`); corrupts digits/spaces. |
| **Double / Multiply by $2^n$** | `shl rax, 1` / `shl rax, n` | Shifts bits left by `n` (fast multiply by $2^n$ while no `1` bits shift off the top). |
| **Halve / Divide by $2^n$** | `shr rax, n` / `sar rax, n` | `shr` = unsigned floor division by $2^n$; `sar` = signed division by $2^n$. |
| **Negate / Bitwise NOT** | `neg rax` / `not rax` | `neg` computes `-x` (two's complement); `not` flips all bits (`~x == -x - 1`). |

### Reversing Calculations

When reverse-engineering a binary that transforms input before a `cmp`, **work backward from the final target value** and apply the inverse of each instruction in reverse order:

- **`add` ↔ `sub`:** `add BYTE PTR [rax], 0x2a` followed by `cmp BYTE PTR [rax], 0x96` → `0x96 - 0x2a = 0x6c` (`'l'`).
- **`xor` is its own inverse:** `(x ^ key) ^ key == x`. If `xor BYTE PTR [rax], 0x2a; cmp BYTE PTR [rax], 0x4b`, reverse it with `0x4b ^ 0x2a = 0x61` (`'a'`).
- **`shl` ↔ `shr`:** Undo left shift by `n` with right shift by `n` (assuming no high bits were lost).
- **Order matters:** Undo the *last* transformation first (for `(x + 5) ^ 0x2a == target`, undo `^ 0x2a` first, then `- 5`).

### Integer Multiplication & Division (`mul`, `imul`, `div`, `idiv`)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph PREP ["1. Prepare 128-Bit Dividend (rdx:rax)"]
        direction LR
        RAX_IN("<b>rax (Low 64b)</b><br/>Load 64-bit dividend")
        RDX_IN("<b>rdx (High 64b)</b><br/>Unsigned: xor rdx, rdx<br/>Signed: cqo (sign-extend)")
        RAX_IN --- RDX_IN
    end

    OP("<b>2. div rbx / idiv rbx</b><br/>Divisor in reg/mem<br/>(NO immediates!)")

    subgraph OUT ["3. Hardware Outputs"]
        direction LR
        QUOT("<b>rax = Quotient</b><br/>rdx:rax / rbx")
        REM("<b>rdx = Remainder</b><br/>rdx:rax % rbx<br/>(used by itoa mod 10)")
        QUOT --- REM
    end

    TRAP("<b>SIGFPE (Signal 8)!</b><br/>If rbx == 0, quotient > 64b,<br/>or garbage left in rdx")

    PREP --> OP --> OUT
    OP -. "Overflow / Div 0" .-> TRAP

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class RAX_IN,QUOT data
    class RDX_IN,OP trans
    class REM focal
    class TRAP danger
    style PREP fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
    style OUT fill:#f8fafc,stroke:#10b981,stroke-width:1.5px,stroke-dasharray: 5 5,color:#065f46
```

- **Two/three-operand `imul` (Signed Multiply):** Works on any general-purpose register without touching `rdx` (`imul rax, 10`, `imul rax, rbx`, `imul rax, rdi, 10`).
- **Single-operand `mul rbx` (Unsigned 128-bit Multiply):** Multiplies `rax * rbx` and stores the full 128-bit product across `rdx:rax` (upper 64 bits in `rdx`, lower 64 bits in `rax`).
- **`div` / `idiv` (Unsigned / Signed Divide):** Expects a **128-bit dividend** in `rdx:rax`:
  1. Load the 64-bit dividend into `rax`.
  2. Clear `rdx` (`xor rdx, rdx`) for unsigned `div`, or sign-extend `rax` into `rdx` (`cqo`) for signed `idiv`. **Forgetting this leaves garbage in `rdx`, causing wrong results or `SIGFPE` (**Sig**nal: **F**loating-**P**oint **E**xception — historical name also used for integer divide-by-zero/overflow).**
  3. Load the divisor into a register (no immediates!) and execute `div rbx` (or `idiv rbx`): **quotient** → `rax`, **remainder** → `rdx`.

---

## 5. Binary Inspection & Runtime Introspection

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    BIN("<b>ELF Binary</b><br/>on disk<br/>(check SUID bit)")

    subgraph STATIC ["Static Analysis (Safe — Never Executes Binary)"]
        direction LR
        META("<b>file · readelf -lS · ldd</b><br/>64-bit, PIE, NX, .so libs")
        CODE("<b>objdump -d -M intel</b><br/>Disassemble .text opcodes<br/>(0f 05 = syscall)")
        STRS("<b>strings · nm -D · xxd</b><br/>.rodata literals, symbols,<br/>raw hex/ASCII dump")
        META --- CODE --- STRS
    end

    subgraph DYNAMIC ["Dynamic Analysis (Runs Binary — Drops SUID!)"]
        direction LR
        TRACE("<b>strace / ltrace</b><br/>Log raw Linux syscalls<br/>or libc calls (printf)")
        GDB("<b>gdb (starti / si / x / b)</b><br/>Live regs, stack & memory<br/>Patches 0xCC (int3)")
        TRACE --- GDB
    end

    BIN --> STATIC
    BIN --> DYNAMIC

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class BIN focal
    class META,CODE code
    class STRS shared
    class TRACE trans
    class GDB danger
    style STATIC fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,stroke-dasharray: 5 5,color:#1e3a8a
    style DYNAMIC fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,stroke-dasharray: 5 5,color:#881337
```

Before running or debugging a compiled binary, inspect its static layout on disk and its dynamic behavior at runtime:

| Tool | Inspection Type | What It Reveals |
| :--- | :--- | :--- |
| **`file binary`** | Static | File format (ELF 64-bit), target CPU (x86-64), linking mode (static vs. dynamic), PIE status, and whether symbols are stripped. |
| **`ldd binary`** (*List Dynamic Dependencies*) | Static | Lists shared libraries (`.so`) required by a dynamically linked executable and their resolved paths. |
| **`nm binary`** (*Name List*) | Static | Lists defined and undefined symbols (functions, globals) in unstripped binaries or `.o`/`.so` files (`nm -D` for dynamic symbols). |
| **`strings binary`** | Static | Printable ASCII/UTF-8 character sequences embedded in `.rodata` or `.data`. |
| **`readelf -a binary`** | Static | ELF headers, program segments (`-l` shows `R`/`W`/`X` permissions and `GNU_STACK` NX), sections (`-S`), and dynamic relocations. |
| **`objdump -d -M intel binary`** | Static | Disassembles `.text` into address, raw hex machine bytes (e.g., `0f 05` = `syscall`), and Intel-syntax assembly. *(Always pass `-M intel`!)* |
| **`objdump -s -j .rodata binary`** | Static | Dumps the raw hex and ASCII contents of the `.rodata` section. |
| **`xxd binary`** (*Hex Dump*) / **`hexdump -C`** | Static | Side-by-side raw hexadecimal and ASCII dump of any file or data buffer. |
| **`strace ./binary`** (*System-call Trace*) | Dynamic | Traces every **Linux system call** in C-like `syscall(args) = ret` format (the initial `execve` is an artifact of `strace` launching the target). |
| **`ltrace ./binary`** (*Library-call Trace*) | Dynamic | Traces calls to shared **C library functions** (`printf`, `malloc`, `strcmp`) in dynamically linked binaries. |

### Finding Hardcoded Strings & Data in `.rodata`

Values checked by a program aren't always immediate operands inside instructions—hardcoded strings usually live in **`.rodata`**. Three ways to inspect them:
1. **GDB (`si` + `x`):** Step to the comparison instruction and examine the register holding the pointer (e.g., `x/s $rsi` or `x/s $rdi`).
2. **`strings ./binary`:** Lists all printable strings in the binary (pipe to `grep` to filter noise).
3. **`objdump -s -j .rodata ./binary`:** Dumps `.rodata` raw hex + ASCII directly without running the binary.

> [!WARNING]
> **SUID Privilege-Drop Gotcha:** A **SUID** binary runs with its owner's elevated privileges, but **attaching `gdb`, `strace`, or `ltrace` drops SUID privileges**—so privileged operations inside the binary will fail when run under a debugger. Use `objdump`/`gdb` to analyze the binary, then run it directly from the shell when elevated privileges are required.

---

## 6. Linux System Calls, File I/O & Memory Mapping

### What Is a System Call?

The CPU enforces two hardware privilege levels:
- **User Mode (Ring 3):** Where normal applications run—cannot directly touch disk, network, physical RAM, or other processes.
- **Kernel Mode (Ring 0):** Where the Linux kernel runs with full hardware access.

A **system call (syscall)** is the controlled interface allowing Ring 3 code to ask the Ring 0 kernel to perform a privileged operation (opening files, mapping memory, reading sockets, spawning processes, exiting).

### How `syscall` Works at the Hardware Level

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph RING3 ["User Mode — Ring 3 (Unprivileged)"]
        direction LR
        PREP("<b>1. Load Registers</b><br/>rax = syscall # (0=read, 1=write, 60=exit)<br/>Args: rdi, rsi, rdx, r10, r8, r9<br/>(r10 replaces rcx!)")
    end

    subgraph KERNEL ["CPU Hardware Trap & Kernel Mode — Ring 0 (Privileged)"]
        direction LR
        TRAP("<b>2. syscall (0f 05)</b><br/>CPU saves: rcx ← rip, r11 ← rflags<br/>Switches Ring 3 → Ring 0")
        KERN("<b>3. Linux Kernel</b><br/>Validates pointers & perms<br/>Runs op · sysret → Ring 3")
        TRAP --> KERN
    end

    subgraph RETURN ["Back in User Mode — Ring 3"]
        direction LR
        RET("<b>4. Resume User Code</b><br/>rax = result or -errno (-1..-4095)<br/>rbx, rsp, rbp, r12–r15 preserved")
    end

    PREP --> TRAP
    KERN --> RET

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class PREP code
    class TRAP trans
    class KERN danger
    class RET focal
    style RING3 fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    style KERNEL fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,stroke-dasharray: 5 5,color:#881337
    style RETURN fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
```

*(Because `syscall` overwrites `rcx` and `r11` in hardware, Linux syscalls use `r10` instead of `rcx` for the 4th argument.)*

- **Raw Syscall Errors (`-errno`):** Unlike C library wrappers (which return `-1` and set thread-local `errno`), raw Linux syscalls return values between **`-1` and `-4095`** (`-errno`) directly in `rax` on failure—for example, `-2` (`-ENOENT` — **E**rror: **No** such **Ent**ry), `-9` (`-EBADF` — **E**rror: **Bad** **F**ile descriptor), `-13` (`-EACCES` — **E**rror: **Acces**s denied), `-14` (`-EFAULT` — **E**rror: Bad address **Fault**).

### File Descriptors, Pipes & Chaining Syscalls

Opening a file, pipe, or socket returns the lowest unused non-negative integer **file descriptor (`fd`)**, starting at `3`. Every process inherits three open descriptors:
- **`0` (`stdin`):** Standard input
- **`1` (`stdout`):** Standard output
- **`2` (`stderr`):** Standard error

**Core I/O Patterns:**
- **`open` → `read`:** Move the returned `fd` from `rax` into `rdi` (`mov rdi, rax`) *before* setting `rax = 0` for `SYS_read`.
- **`read` → `write` ("Read Exact"):** `read` returns the **actual bytes read** in `rax`. Move `rax` into `rdx` (`mov rdx, rax`) *before* setting `rax = 1` for `SYS_write` so you write back the exact count.
- **Shell Redirection & Pipes (`pipe` + `dup2`):** `pipe(int fds[2])` creates a unidirectional kernel buffer (`fds[0]` = read end, `fds[1]` = write end). `dup2(oldfd, newfd)` makes `newfd` (e.g., `0` or `1`) alias `oldfd`—this is how shells wire `cmd1 | cmd2` and `cmd > out.txt` between `fork()` and `execve()`.
- **Exit Codes:** Linux reports only the **low 8 bits** (`0`–`255`) of `rdi` from `SYS_exit`, readable in the shell via `echo $?`. Always invoke `SYS_exit` (`rax = 60`) at the end of a standalone program so execution doesn't fall off into garbage memory (`SIGSEGV`).

### Hardcoding Strings for Syscalls (3 Ways)

Syscalls like `open` expect a **pointer** to a NUL-terminated string (`0x00` marks the end):
1. **Byte-by-byte on the stack:** `mov BYTE PTR [rsp+0], '/'; ...; mov BYTE PTR [rsp+5], 0; mov rdi, rsp`.
2. **Reversed little-endian `push`:** `movabs rax, ...; push rax; mov rdi, rsp` (see Section 8).
3. **`.asciz` + `rip`-relative `lea`:** Place `path: .asciz "/etc/hostname"` in `.rodata` (or after `exit`) and load its address with `lea rdi, [rip + path]` (cleanest and PIE-safe).

### Essential x86-64 Linux Syscalls

| Syscall | `rax` | `rdi` | `rsi` | `rdx` | Extra (`r10`, `r8`, `r9`) / Return (`rax`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`read`** | `0` | `int fd` | `char *buf` | `size_t count` | Returns bytes read (`0` on EOF, `< 0` on error) |
| **`write`** | `1` | `int fd` | `const char *buf` | `size_t count` | Returns bytes written (`< 0` on error) |
| **`open`** | `2` | `const char *path` | `int flags` (`0`=`O_RDONLY`, `0x41`=`O_WRONLY\|O_CREAT`) | `umode_t mode` (`0777`=`0x1ff`) | Returns new `fd` (`< 0` on error) |
| **`close`** | `3` | `int fd` | — | — | Returns `0` on success |
| **`lseek`** (*Long Seek*) | `8` | `int fd` | `off_t offset` | `int whence` (`0`=SET, `1`=CUR, `2`=END) | Repositions file offset (named for 32-bit `long` replacing 16-bit `seek`); returns new offset |
| **`mmap`** | `9` | `void *addr` (`0`=auto) | `size_t len` | `int prot` (`1`=R, `2`=W, `4`=X) | `r10`=`flags` (`0x22`=PRIV\|ANON), `r8`=`fd` (`-1`), `r9`=`off` → returns mapped address |
| **`mprotect`** | `10` | `void *addr` (page-aligned) | `size_t len` | `int prot` (`R\|W\|X`) | Changes page permissions; returns `0` |
| **`munmap`** | `11` | `void *addr` | `size_t len` | — | Unmaps memory region; returns `0` |
| **`brk`** (*Program Break*) | `12` | `void *addr` (`0`=query) | — | — | Moves heap program break; returns current break |
| **`pipe`** | `22` | `int pipefd[2]` | — | — | Creates read/write pipe pair; returns `0` |
| **`dup2`** | `33` | `int oldfd` | `int newfd` | — | Duplicates `oldfd` onto `newfd`; returns `newfd` |
| **`alarm`** | `37` | `unsigned int secs` | — | — | Sends `SIGALRM` after `secs` seconds |
| **`getpid`** | `39` | — | — | — | Returns current process ID (PID) |
| **`socket`** | `41` | `int domain` (`2`=`AF_INET`) | `int type` (`1`=`SOCK_STREAM`) | `int protocol` (`0`=`IP`) | Returns socket `sockfd` |
| **`accept`** | `43` | `int sockfd` | `struct sockaddr *addr` | `socklen_t *addrlen` | Returns connected `client_fd` |
| **`bind`** | `49` | `int sockfd` | `const struct sockaddr *addr` | `socklen_t addrlen` (`16`) | Returns `0` on success |
| **`listen`** | `50` | `int sockfd` | `int backlog` | — | Returns `0` on success |
| **`fork`** | `57` | — | — | — | Returns `0` in child; child PID in parent |
| **`execve`** (*Exec + Vector + Env*) | `59` | `const char *path` | `char *const argv[]` | `char *const envp[]` | Replaces process image (`v`=`argv[]`, `e`=`envp[]`); does not return on success |
| **`exit`** | `60` | `int status` | — | — | Terminates process immediately |
| **`wait4`** | `61` | `pid_t pid` (`-1`=any) | `int *wstatus` | `int options` (`0`) | `r10`=`rusage` (`0`) → returns reaped child PID |
| **`kill`** | `62` | `pid_t pid` | `int sig` (`9`=KILL, `15`=TERM) | — | Sends signal to process; returns `0` |

---

## 7. Control Flow, Jump Tables & CPU Flags (`rflags`)

By default, the CPU executes instructions sequentially. **Control flow** instructions alter `rip` to implement branches, switches, loops, and function calls.

### How Instructions Update Flags (`rflags`)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    CMP("<b>cmp a, b / test a, b</b><br/>Computes a-b or a&amp;b<br/>Discards result · Updates rflags<br/>(mov/lea/jmp preserve flags)")

    subgraph FLAGS ["rflags Status Bits"]
        direction LR
        ZF("<b>ZF (Zero)</b><br/>Result == 0")
        CF("<b>CF (Carry)</b><br/>Unsigned borrow")
        SFOF("<b>SF / OF</b><br/>Signed sign &amp; overflow")
        ZF --- CF --- SFOF
    end

    subgraph BRANCH ["Branching & Branchless Capture"]
        direction LR
        EQ("<b>je / jne · setz</b><br/>Checks ZF<br/>(Equal / Zero)")
        UNS("<b>ja / jb / jae / jbe</b><br/>Unsigned (CF, ZF)")
        SGN("<b>jg / jl / jge / jle</b><br/>Signed (SF, OF, ZF)")
        EQ --- UNS --- SGN
    end

    CMP --> FLAGS --> BRANCH

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class CMP code
    class ZF,CF,SFOF trans
    class EQ focal
    class UNS data
    class SGN shared
    style FLAGS fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78350f
    style BRANCH fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
```

- **Zero Flag (`ZF`):** `1` if the result was zero.
- **Sign Flag (`SF`):** `1` if the result was negative (MSB is `1`).
- **Carry Flag (`CF`):** `1` if an **unsigned** operation overflowed or borrowed.
- **Overflow Flag (`OF`):** `1` if a **signed** two's-complement operation overflowed.

**Flag-Modifying vs. Flag-Preserving Rules:**
- **`cmp a, b`:** Computes `a - b`, updates `ZF`, `SF`, `CF`, `OF`, and discards the result. **Memory rule:** at most *one* operand may be a memory dereference (`cmp [rax], [rbx]` is illegal—load one into a register first).
- **`test a, b`:** Computes `a & b`, updates `ZF` and `SF` (clears `CF`/`OF`), and discards the result (`test rax, rax` checks `rax == 0`).
- **Preserves ALL flags:** `mov`, `lea`, `push`, `pop`, `jmp`, `loop`, `nop` (`0x90`, 1-byte no-op used for alignment/padding).
- **Partial update gotcha:** `inc` and `dec` update `ZF`, `SF`, and `OF`, but **do NOT modify `CF`** (useful in multi-word addition loops).

### Branchless Result Capture (`setcc`)

You can't `mov` directly from `rflags`, so **`setcc`** writes `1` (true) or `0` (false) into an **8-bit register** based on the current flags without jumping:
- **`setz dil`** ("Set if Zero"): sets `dil = 1` if `ZF == 1`, else `0`.
- **`setnz dil`** ("Set if Not Zero"): opposite of `setz`.
- Because `setcc` only writes 1 byte, upper bytes stay unchanged (fine for `exit`, since Linux only uses the low 8 bits of `rdi`; otherwise `xor eax, eax` beforehand).

### Conditional & Unconditional Jumps

- **Labels (`fail:`, `loop:`):** Mark addresses in code without emitting machine bytes.
- **Taking the branch vs. Falling through:** If the jump condition holds, execution jumps to the label ("takes the branch"); otherwise it continues to the next instruction ("falls through").
- **Jump Types:** **Relative** (signed offset from `rip`—short 8-bit or near 32-bit), **Absolute** (fixed address via register), and **Indirect** (`jmp rax` / `jmp [addr]`).
- **Loops:** Repeat a block by updating state (`inc rdi`, `inc rcx`), testing an exit condition (e.g., NUL byte `0x00` or counter), and jumping backward with `jmp loop` (or `loop label`, which decrements `rcx` and jumps while `rcx != 0` without touching `rflags`).

| Instruction | Condition Tested | Signed vs. Unsigned | Flags Checked |
| :--- | :--- | :--- | :--- |
| `jmp label` | Unconditional jump | Both | None |
| `je` / `jz` | Equal / Zero (`a == b`) | Both | `ZF == 1` |
| `jne` / `jnz` | Not Equal / Not Zero (`a != b`) | Both | `ZF == 0` |
| `ja` / `jnbe` | Above (`a > b`) | **Unsigned** | `CF == 0` and `ZF == 0` |
| `jae` / `jnb` | Above or Equal (`a >= b`) | **Unsigned** | `CF == 0` |
| `jb` / `jnae` | Below (`a < b`) | **Unsigned** | `CF == 1` |
| `jbe` / `jna` | Below or Equal (`a <= b`) | **Unsigned** | `CF == 1` or `ZF == 1` |
| `jg` / `jnle` | Greater (`a > b`) | **Signed** | `ZF == 0` and `SF == OF` |
| `jge` / `jnl` | Greater or Equal (`a >= b`) | **Signed** | `SF == OF` |
| `jl` / `jnge` | Less (`a < b`) | **Signed** | `SF != OF` |
| `jle` / `jng` | Less or Equal (`a <= b`) | **Signed** | `ZF == 1` or `SF != OF` |

### Jump Tables (`switch` — Conditionals Without Conditionals)

Instead of chaining dozens of `cmp`/`jne` pairs, compilers implement dense `switch` statements with an array of 8-byte code pointers in memory indexed directly by the input value:

```asm
xor eax, eax                     # Clear upper bytes so rax holds only the byte value (0..255)
mov al, BYTE PTR [rcx]           # Load input byte as table index
mov rax, [rax*8 + 0x402000]      # Fetch 8-byte handler address from jump table
jmp rax                          # Indirect jump to that case
```

- **Inspecting a Jump Table in GDB:** `objdump` tries to disassemble jump table data as garbage instructions. Instead, dump the table in GDB with `x/256a 0x402000` (256 8-byte addresses). Recover the input index of any slot from its **slot address** (left column of `x/a` output):

$$
\text{index} = \frac{\text{slot address} - \text{table base}}{8}
$$

---

## 8. Byte Ordering (Endianness) & Struct Memory Layout

**Endianness** defines the order in which multi-byte integers are laid out across sequential 1-byte memory addresses:

- **Little-Endian (x86-64 Host Byte Order):** **Least significant byte (LSB)** at the lowest address (`0x12345678` → `78 56 34 12`).
- **Big-Endian (Network Byte Order):** **Most significant byte (MSB)** at the lowest address (`0x12345678` → `12 34 56 78`). Required by TCP/IP headers (IPv4 addresses, TCP ports).
- **Byte-Swapping:** In C, convert between host and network byte order with `htons`/`ntohs` (**H**ost-**to**-**N**etwork **S**hort, 16-bit) and `htonl`/`ntohl` (**L**ong, 32-bit). In x86-64 assembly, **`bswap eax`** (**B**yte **Swap**) / **`bswap rax`** reverses all 4 or 8 bytes in a single instruction (use `rol ax, 8` or `xchg ah, al` for 16-bit).

### Why Little-Endian?

- **ALU Arithmetic:** Multi-byte addition and carries naturally start at the lowest byte and propagate upward.
- **Pointer Casting:** Reading a 4-byte `int` as a 1-byte `char` or 2-byte `short` uses the **exact same memory address**—just fewer bytes.

### Multi-Byte Size Examples & The Read-Width Reversal Rule

Single bytes have no byte order. Zero-padding a value to a wider size places `00` bytes at the **higher addresses** in little-endian:

| Size | Hex Value | Big-Endian Bytes | Little-Endian Bytes (x86) |
| :--- | :--- | :--- | :--- |
| **8-bit (1 byte)** | `0x41` | `41` | `41` |
| **16-bit (2 bytes)** | `0x1234` | `12 34` | `34 12` |
| **32-bit (4 bytes)** | `0x44434241` | `44 43 42 41` | `41 42 43 44` |
| **64-bit (8 bytes)** | `0x0000000044434241` | `00 00 00 00 44 43 42 41` | `41 42 43 44 00 00 00 00` |

- **Reversal Unit = Read Size:** Only the bytes inside *each individual load* reverse—multi-chunk reads keep the chunks themselves in address order! Given memory `11 22 33 44 55 66 77 88` at `[rdi]`:
  - 64-bit read `mov rsi, [rdi]` → `0x8877665544332211` (all 8 bytes reversed).
  - Two 32-bit reads `mov esi, [rdi]` → `0x44332211` and `mov edx, [rdi+4]` → `0x88776655` (each 4-byte dword reversed independently; dwords stay in address order).
  - 1-byte reads (`mov al, [rdi+k]`) reverse nothing at all.

### Memory Order vs. Register Values

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph MEM ["RAM Bytes: Low Addr [rdi+0] ──► High Addr [rdi+3]"]
        direction LR
        B0("<b>[rdi+0]</b><br/>0x41 ('A')<br/>LSB (lowest addr)")
        B1("<b>[rdi+1]</b><br/>0x42 ('B')")
        B2("<b>[rdi+2]</b><br/>0x43 ('C')")
        B3("<b>[rdi+3]</b><br/>0x44 ('D')<br/>MSB (highest addr)")
        B0 --- B1 --- B2 --- B3
    end

    LOAD("<b>mov eax, [rdi]</b><br/>4-byte little-endian load<br/>(bswap eax for Big-Endian)")

    REG("<b>eax Register</b><br/>0x44434241<br/>MSB on left · LSB on right<br/>(Reversal unit = load size)")

    MEM --> LOAD --> REG

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class B0 focal
    class B1,B2 data
    class B3 shared
    class LOAD trans
    class REG code
    style MEM fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,stroke-dasharray: 5 5,color:#065f46
```

Endianness only exists **in memory** (hex dumps, debuggers, raw buffers). Pushing and popping a register preserves its value automatically. The main trap is translating between raw memory order and hex register printouts:

```text
Memory ([rdi+0] .. [rdi+7]):  41 42 43 44 45 46 47 48
After `mov rax, [rdi]`:       rax = 0x4847464544434241
```

The bytes never moved—the CPU simply treats `[rdi+0]` (`0x41`) as the least significant byte of `rax`, which prints on the far right in hex.

> [!NOTE]
> **The "Word" Collision:** In x86 assembly, a `WORD` is **always 16 bits** (legacy 8086; also called a `short`). In general computer architecture, a **machine word** means the CPU's native register width (64 bits on x86-64).

### Struct Alignment, Padding & Reconstructing Structs

- **Natural Alignment & Padding:** Compilers align fields to multiples of their size (2-byte `short` on even addresses, 4-byte `int` on multiples of 4, 8-byte `long`/pointers on multiples of 8) and pad the end of the struct to a multiple of its largest field's alignment:
  ```c
  struct S { char a; int b; char c; };
  // Offset 0: a (1B) | Offset 1..3: padding (3B) | Offset 4..7: b (4B) | Offset 8: c (1B) | Offset 9..11: padding (3B)
  // sizeof(struct S) == 12 bytes (not 6!) — reorder fields largest-to-smallest to minimize padding.
  ```
- **Constructing Null-Terminated Strings on the Stack:** Reverse ASCII bytes in an immediate literal before pushing:
  ```asm
  movabs rax, 0x0000007478742e61  # Reversed: '\0','\0','\0','t','x','t','.','a'
  push rax                        # Memory at [rsp]: 61 2e 74 78 74 00 00 00 ("a.txt\0")
  mov rdi, rsp                    # rdi points to a valid C-style NUL-terminated string
  ```
- **Reconstructing Structs from Disassembly:** Compiled code may check struct fields in *any* order (e.g., `[rdi+12]` before `[rdi+0]`). Always record each field's **width** (`rax`/`eax`/`ax`/`al`), **offset** (`[rdi+X]`), and **immediate value**, endian-reverse each value according to its own width, and place it at `[rdi+X]`.

---

## 9. Extended Data Movement & String Primitives

- **Zero Extension (`movzx`):** Copies a smaller unsigned integer into a wider register and fills upper bits with `0` (e.g., `movzx eax, BYTE PTR [rdi]` turns `0x7f` into `0x000000000000007f`).
- **Sign Extension (`movsx` / `movsxd`):** Copies a smaller signed two's-complement integer into a wider register and replicates its sign bit across upper bits so negative values stay negative (`movsx rax, BYTE PTR [rdi]` turns `-1` (`0xff`) into `0xffffffffffffffff`; `movsxd rax, eax` sign-extends 32-bit to 64-bit).
- **Accumulator Sign Extension (`cdq` — **C**onvert **D**word to **Q**word / `cqo` — **C**onvert **Q**word to **O**ctword):** `cdq` sign-extends `eax` into `edx:eax`; `cqo` sign-extends `rax` into `rdx:rax` (required right before signed `idiv`).
- **Conditional Move (`cmovcc`):** Copies a register only if a flag condition holds (e.g., `cmovg rax, rbx`), avoiding branch-misprediction stalls.
- **Atomic Swap (`xchg`):** Swaps two registers (`xchg rax, rbx`) or a register and memory (`xchg [rdi], rax`, implicitly atomic with a hardware bus `LOCK`).
- **Hardware String Primitives (`rep` — **Rep**eat family):** Clear the Direction Flag with `cld` (**Cl**ear **D**irection Flag) beforehand so pointers increment upward:
  - `rep movsb`: copies `rcx` bytes from `[rsi]` to `[rdi]` (hardware `memcpy`).
  - `rep stosb`: fills `rcx` bytes at `[rdi]` with `al` (hardware `memset`).
  - `repz cmpsb`: compares up to `rcx` bytes at `[rsi]` and `[rdi]` while equal (hardware `memcmp`).
  - `repnz scasb`: scans up to `rcx` bytes at `[rdi]` until matching `al` (e.g., `al = 0` for hardware `strlen`).

---

## 10. Subroutines & System V AMD64 Calling Convention

Linux on x86-64 enforces the **System V AMD64 ABI** (**A**pplication **B**inary **I**nterface) so C code, shared libraries, and assembly interoperate cleanly:

### How `call`, `ret` & `leave` Work

- **`call target`:** Pushes the next instruction's address (`rip`) onto the stack (`sub rsp, 8; mov [rsp], next_rip`) and jumps to `target`.
- **`ret`:** Pops the saved return address from `[rsp]` back into `rip` (`mov rip, [rsp]; add rsp, 8`).
- **`leave`:** Shorthand epilogue instruction equivalent to `mov rsp, rbp; pop rbp`.

### Register Ownership, Floating-Point, Variadics & Stack Alignment

- **Integer/Pointer Arguments:** First six in **`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`**; extras pushed onto the stack right-to-left.
- **Floating-Point Arguments:** First eight in **`xmm0`–`xmm7`**; return value in **`xmm0`**.
- **Variadic Functions (`printf`, `scanf`):** Before calling a variadic function, set **`al`** to the number of vector (`xmm`) arguments passed (`xor eax, eax` when passing zero floats).
- **Integer Return Value:** **`rax`** (plus `rdx` for 128-bit values).
- **Caller-Saved (Volatile):** `rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`–`r11`, `xmm0`–`xmm15`. Callee may overwrite freely; caller must `push`/`pop` around `call` if needed.
- **Callee-Saved (Non-Volatile):** `rbx`, `rbp`, `rsp`, `r12`–`r15`. Callee must save in its prologue and restore before `ret`.
- **Why 16-Byte Stack Alignment Matters:** Immediately before `call`, `rsp` must be 16-byte aligned (`rsp % 16 == 0`). Because `call` pushes an 8-byte return address, `rsp % 16 == 8` on entry; `push rbp` restores 16-byte alignment. Violating this causes `SIGSEGV` inside `libc` functions (like `printf`) that execute aligned 16-byte SSE instructions (`movaps` — **Mov**e **A**ligned **P**acked **S**ingle-precision).
- **Frame Pointer Omission (`-fomit-frame-pointer`):** Optimized C code often skips `push rbp; mov rbp, rsp` (especially in leaf functions), addressing locals directly off `rsp` and freeing `rbp` as an extra callee-saved register.

### Callbacks (Function Pointers) & Register Contention

A function pointer is just a 64-bit code address—call it indirectly via a register (`call rdi`). When two roles compete for the same register, move or save one first:
- **Callback + argument both need `rdi`:**
  ```asm
  mov rax, rdi          # Move callback pointer out of rdi first
  mov rdi, 1337         # Now place argument in rdi without clobbering the pointer
  call rax
  ```
- **Reordering function args (`rdi=buf, rsi=len`) into syscall args (`SYS_write(1, buf, len)`):**
  ```asm
  mov rdx, rsi          # 3rd arg: len (copy rsi before overwriting it!)
  mov rsi, rdi          # 2nd arg: buf
  mov rdi, 1            # 1st arg: stdout
  mov rax, 1            # SYS_write
  syscall
  ```

### Standard Stack Frame Layout & Prologue/Epilogue

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 6, 'rankSpacing': 10, 'padding': 5}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#94a3b8', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#cbd5e1'}}}%%
flowchart LR
    subgraph SFRAME ["Function Stack Frame (High → Low) · Example: rbp = 0x7fffffffde20"]
        direction TB
        F1["<b>[rbp + 16+]</b> │ <b>Caller's Frame</b> — Outer locals & 7th+ stack args"]
        F2["<b>[rbp + 8]</b> │ <b>Return Address (8B)</b> — 0x4011a4 (pushed by call)"]
        F3["<b>[rbp + 0] ← rbp</b> │ <b>Saved rbp (8B)</b> — 0x7fffffffde60 (restores 16B align)"]
        F4["<b>[rbp - 8]</b> │ <b>Callee-Saved Reg</b> — push rbx (0x000000000000000a)"]
        F5["<b>[rbp - 16]</b> │ <b>Local Var 1 (8B)</b> — int64_t total = 1337"]
        F6["<b>[rbp - 24] ← rsp</b> │ <b>Local Buffer (16B)</b> — char buf[16] (sub rsp, 24)"]
        F7["<b>[rsp - 128]</b> │ <b>Red Zone (128B)</b> — Leaf functions only (no call)"]
        F1 ~~~ F2 ~~~ F3 ~~~ F4 ~~~ F5 ~~~ F6 ~~~ F7
    end

    subgraph ABI ["System V AMD64 ABI Contract"]
        direction TB
        B1["<b>16B Alignment</b> · rsp % 16 == 0 BEFORE call (for movaps)"]
        B2["<b>Int Args (1–6)</b> · rdi, rsi, rdx, rcx, r8, r9 → ret: rax"]
        B3["<b>Float Args (1–8)</b> · xmm0–xmm7 → ret: xmm0 (al=#xmm)"]
        B4["<b>Callee-Saved</b> · rbx, rbp, rsp, r12–r15 (must restore)"]
        B5["<b>Prologue / Epilogue</b> · push rbp; mov rbp, rsp / leave; ret"]
        B1 ~~~ B2 ~~~ B3 ~~~ B4 ~~~ B5
    end

    SFRAME --> ABI

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class F1 neutral
    class F2 danger
    class F3 trans
    class F4 shared
    class F5,F6 data
    class F7 danger
    class B1 danger
    class B2,B3 code
    class B4 shared
    class B5 trans
    style SFRAME fill:#ffffff,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    style ABI fill:#f8fafc,stroke:#8b5cf6,stroke-width:1.5px,stroke-dasharray: 5 5,color:#4c1d95
```

```asm
subroutine:
    push rbp                # Save caller's base pointer (restores 16-byte rsp alignment)
    mov rbp, rsp            # Establish fixed frame pointer for local variables
    push rbx                # Save callee-saved register if this function uses it
    sub rsp, 24             # Allocate local stack space (keep total frame a multiple of 16)

    # Function body accesses locals via [rbp - 16], [rbp - 24], etc.

    add rsp, 24             # Deallocate local stack space
    pop rbx                 # Restore callee-saved register
    pop rbp                 # Restore caller's base pointer
    ret                     # Pop return address into rip
```

---

## 11. Text Encoding, `atoi`/`itoa`, Calculators & `printf`

### ASCII

ASCII maps 128 characters to 7-bit values (`0x00`–`0x7F`, stored in 1 byte; reference with `man ascii`):
- Digits `'0'`–`'9'` are **`0x30` (48)** through **`0x39` (57)**—subtract `'0'` to parse a digit, add `'0'` to format one.
- Uppercase `'A'`–`'Z'` (`0x41`–`0x5A`) and lowercase `'a'`–`'z'` (`0x61`–`0x7A`) differ only by bit 5 (`0x20`; see Section 4 for case-conversion bit tricks).
- Key control/syntax bytes: NUL `'\0'` (`0x00`), newline `'\n'` (`0x0a`), carriage return `'\r'` (`0x0d`), space `' '` (`0x20`), minus `'-'` (`0x2d`).

### Unicode, UTF-8 & Other Encodings

**Unicode** assigns a unique **code point** (`U+0000` through `U+10FFFF`) to every character across all writing systems and emoji. **UTF-8** is the variable-width byte encoding used on Linux and the web:

| Byte Length | Code Point Range | Bit Pattern | Example |
| :--- | :--- | :--- | :--- |
| **1 byte** | `U+0000`–`U+007F` | `0xxxxxxx` | `'A'` (`U+0041`) → `41` *(identical to ASCII)* |
| **2 bytes** | `U+0080`–`U+07FF` | `110xxxxx 10xxxxxx` | `'é'` (`U+00E9`) → `C3 A9` |
| **3 bytes** | `U+0800`–`U+FFFF` | `1110xxxx 10xxxxxx 10xxxxxx` | `'€'` (`U+20AC`) → `E2 82 AC` |
| **4 bytes** | `U+10000`–`U+10FFFF` | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | `'😀'` (`U+1F600`) → `F0 9F 98 80` |

- **ASCII-compatible & Endian-independent:** Any valid ASCII string is already valid UTF-8, and UTF-8 has no byte-order ambiguity.
- **Self-synchronizing:** Multi-byte sequences start with `110`, `1110`, or `11110` (encoding total byte count), and continuation bytes start with `10`—so `0x00` never appears inside a multi-byte character (C NUL-terminated strings stay safe).
- **Bytes ≠ Characters:** In assembly/C, `strlen` and `write` count **bytes**, not visual characters (`"😀"` is 1 character but **4 bytes**).
- **UTF-16 / UTF-32 & BOM:** Windows APIs and Java/JS internally use **UTF-16** (2 or 4 bytes per code point; endian-dependent, sometimes prefixed with a Byte Order Mark `0xFEFF`); **UTF-32** uses a fixed 4 bytes per code point.

### Signed `atoi` (**A**SCII **to** **I**nteger) & `itoa` (**I**nteger **to** **A**SCII) Design Patterns

- **One-Shot Non-Digit Check (`atoi`):** Subtract `'0'` (`0x30`) from the byte and test `cmp cl, 9; ja done`. Under unsigned wraparound, anything below `'0'` (including `0x00`, spaces, and punctuation) becomes a huge unsigned byte (`> 9`), so one unsigned `ja` catches *every* non-digit.
- **Handling Negative Signs:**
  - In **`atoi`**: if `[rdi] == '-'` (`0x2d`), set a sign flag, `inc rdi`, parse digits, then `neg rax` at the end.
  - In **`itoa`**: if `rdi < 0` (`cmp rdi, 0; jl`), write `'-'` to `[rsi]`, `inc rsi`, `neg rdi`, extract digits with `div 10` (pushing onto the stack so `pop` reverses them into normal order), and add `1` to the returned length.
  - **Zero edge case:** Using a post-test loop (`test rax, rax; jnz`) handles `0` automatically by running the loop once and outputting `"0"`.

### Complete Signed `atoi` & `itoa` Assembly Implementation

```asm
.intel_syntax noprefix
.global _start

.section .text

# ---------------------------------------------------------------------------
# atoi: Parses a signed decimal ASCII string pointed to by rdi.
#       Stops at the first non-digit byte (including NUL) and returns in rax.
# ---------------------------------------------------------------------------
atoi:
    xor rax, rax                # Accumulated result = 0
    xor rcx, rcx                # Clear rcx for byte loads into cl
    xor r8, r8                  # r8 = is_negative flag (0 = positive, 1 = negative)

    cmp BYTE PTR [rdi], '-'     # Check for optional leading minus sign (0x2d)
    jne .atoi_loop
    mov r8, 1                   # Remember negative sign
    inc rdi                     # Advance past '-'

.atoi_loop:
    mov cl, BYTE PTR [rdi]      # Read next ASCII byte
    sub cl, '0'                 # Map '0'..'9' -> 0..9 (bytes < '0' wrap > 9 unsigned)
    cmp cl, 9
    ja .atoi_done               # Unsigned above 9 => non-digit (including 0x00), stop

    imul rax, rax, 10           # result *= 10
    add rax, rcx                # result += digit
    inc rdi                     # Advance string pointer
    jmp .atoi_loop

.atoi_done:
    test r8, r8
    jz .atoi_ret
    neg rax                     # Apply negative sign
.atoi_ret:
    ret

# ---------------------------------------------------------------------------
# itoa: Formats signed 64-bit integer in rdi as decimal ASCII into buffer rsi.
#       Null-terminates the buffer and returns character length (excl. NUL) in rax.
# ---------------------------------------------------------------------------
itoa:
    push rbx                    # Preserve callee-saved rbx
    mov rax, rdi                # Value to format
    mov rbx, 10                 # Base-10 divisor
    xor rcx, rcx                # Digit counter = 0
    xor r8, r8                  # Extra length for '-' sign (0 or 1)

    cmp rax, 0
    jge .itoa_extract           # Non-negative: skip sign handling
    mov BYTE PTR [rsi], '-'     # Write leading '-'
    inc rsi                     # Advance output pointer past '-'
    neg rax                     # Convert to positive magnitude
    mov r8, 1                   # Record 1 extra character written

.itoa_extract:
    xor rdx, rdx                # Clear upper 64 bits of rdx:rax before unsigned div
    div rbx                     # rax = rax / 10 (quotient), rdx = rax % 10 (remainder)
    add dl, '0'                 # Convert remainder (0-9) to ASCII ('0'-'9')
    push rdx                    # Push digit (extracted least-significant first)
    inc rcx                     # Increment digit count
    test rax, rax               # Post-test handles 0 automatically (runs once)
    jnz .itoa_extract

    lea rax, [rcx + r8]         # Return value = digit_count + sign_len
.itoa_write:
    pop rdx                     # Pop digits in most-significant-first order
    mov BYTE PTR [rsi], dl      # Write ASCII character to output buffer
    inc rsi
    loop .itoa_write            # Decrement rcx and repeat while rcx != 0

    mov BYTE PTR [rsi], 0       # Append null terminator ('\0')
    pop rbx                     # Restore callee-saved rbx
    ret

_start:
    sub rsp, 32
    mov DWORD PTR [rsp], 0x3733332d   # "-337" in little-endian ('7','3','3','-')
    mov BYTE PTR [rsp+4], 0

    mov rdi, rsp
    call atoi                         # Parse "-337" -> rax = -337

    lea rsi, [rsp+8]
    mov rdi, rax
    call itoa                         # Format -337 -> "-337\0" at [rsp+8], rax = 4

    mov rdx, rax                      # Byte count returned by itoa
    lea rsi, [rsp+8]
    mov rdi, 1                        # stdout
    mov rax, 1                        # SYS_write
    syscall

    xor rdi, rdi
    mov rax, 60                       # SYS_exit
    syscall
```

### Command-Line Dispatch (`argv` Loops & Expression Parsing)

- **Iterating `argv`:** `argc` sits at `[rsp]`, and 8-byte pointers to `argv[1]..argv[argc-1]` start at `[rsp + 16]`. Keep a callee-saved pointer (e.g., `r12`) pointing to the current `argv` table slot, dereference `[r12]` into `rdi` for `call atoi`, and advance `add r12, 8`.
- **Dispatching Binary vs. Unary Operators:** Branch on `argc` (`[rsp]`) first:
  - **`argc == 4` (Binary: `calc A OP B`):** Operator byte is `[argv[2]]` (`'+'` → `add`, `'-'` → `sub`, `'*'` → `imul`, `'^'` → `xor`, `'|'` → `or`, `'&'` → `and`).
  - **`argc == 3` (Unary: `calc OP A`):** Operator byte is `[argv[1]]` (`'-'` → `neg`, `'~'` → `not`).
  - Unrecognized operator → exit with nonzero status code.
  - *Shell quoting note:* Quote shell metacharacters when invoking from bash: `./calc 6 '*' 7`, `./calc 12 '|' 10`, `./calc '~' 5`.

### Format String Parsing (`printf`) & Hex Escape Decoding (`\xNN`)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph CURSORS ["Two Cursors Tracked in Registers"]
        direction LR
        FMT("<b>Format Cursor (argv[1])</b><br/>Scans byte-by-byte<br/>Stops at NUL (0x00)")
        ARG("<b>Arg Cursor (argv[2+])</b><br/>Starts at [rsp + 24]<br/>Advances +8B per %d / %s")
        FMT --- ARG
    end

    subgraph DISPATCH ["Token Dispatch"]
        direction LR
        LIT("<b>Ordinary / \n / \xNN</b><br/>\n → 0x0a · \xNN → (hi<<4)|lo")
        INT("<b>%d (Signed Int)</b><br/>atoi → itoa → write")
        STR("<b>%s (Raw String)</b><br/>strlen → write (never re-parse!)")
        LIT --- INT --- STR
    end

    OUT("<b>SYS_write (rax=1, fd=1)</b><br/>stdout")

    CURSORS --> DISPATCH --> OUT

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class FMT,ARG trans
    class LIT code
    class INT data
    class STR shared
    class OUT focal
    style CURSORS fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78350f
    style DISPATCH fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
```

A `printf`-style formatter tracks **two cursors**: the current byte pointer inside the format string (`argv[1]`) and a pointer to the next unconsumed `argv` slot (starting at `argv[2]` = `[rsp + 24]`).

| Sequence | Behavior |
| :--- | :--- |
| Ordinary byte | Write byte literally to stdout and advance format cursor by 1. |
| `\n` | Skip both bytes and write `0x0a` (ASCII newline). |
| `\\` / `%%` | Skip both bytes and write a single literal `\` or `%`. |
| `%d` | Skip both bytes, consume next `argv` string → `atoi` → signed `itoa` → `write`. |
| `%s` | Skip both bytes, consume next `argv` string → measure `strlen` → `write` literally *(never re-parse `\` or `%` inside `%s` arguments!)*. |
| `\xNN` | Skip 4 bytes (`\`, `x`, hi hex char, lo hex char), convert each ASCII hex char to a 4-bit nibble, combine into 1 byte, and `write`. |

- **Converting ASCII Hex Char to 4-Bit Nibble (`\xNN`):**
  - `'0'`–`'9'`: `c - '0'` (`0`–`9`)
  - `'a'`–`'f'`: `c - 'a' + 10` (`10`–`15`)
  - `'A'`–`'F'`: `c - 'A' + 10` (`10`–`15`)
  - Combine both nibbles into one byte: `(hi << 4) | lo` (e.g., `\x4a` → `(4 << 4) | 10 = 0x4a = 'J'`).

---

## 12. Building, Signals, Process Lifecycle & GDB Debugging

### Asynchronous Signals & Process Lifecycle

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    P1("<b>Parent Process</b><br/>Calls fork() (rax=57)<br/>Shares pages via CoW")

    subgraph FORK ["Two Processes After fork()"]
        direction LR
        PAR("<b>Parent (rax = child PID)</b><br/>Calls wait4(-1, ...) (rax=61)<br/>Reaps child exit status")
        CHI("<b>Child (rax = 0)</b><br/>execve() (rax=59) replaces image<br/>Same PID · keeps fds (unless O_CLOEXEC)")
    end

    ZOMB("<b>Zombie (Z)</b><br/>Stuck in process table<br/>if parent skips wait4()")
    DONE("<b>Reaped Cleanly</b><br/>Exit code read · PID freed")

    P1 --> PAR
    P1 --> CHI
    CHI -. "exit(code) / SIGCHLD" .-> PAR
    CHI -. "No wait4()" .-> ZOMB
    PAR --> DONE

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class P1 code
    class PAR shared
    class CHI data
    class ZOMB danger
    class DONE focal
    style FORK fill:#ffffff,stroke:#f59e0b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78350f
```

- **Signals:** Software interrupts delivered by the kernel (`SIGSEGV`, `SIGINT`, `SIGCHLD`, `SIGALRM`, `SIGKILL`). Handlers registered via `rt_sigaction` receive a `ucontext` register snapshot and return via `rt_sigreturn` (`rax = 15`).
- **`fork()` & Copy-on-Write (CoW):** `fork()` (`rax = 57`) clones the calling process by sharing read-only page tables and duplicating a 4 KiB page only when either process writes to it.
- **`execve()` Image Replacement:** Replaces the current process's memory (`.text`, heap, stack) with a new executable while keeping the **same PID** and open file descriptors (unless marked `O_CLOEXEC` (**O**pen: **Clo**se-on-**Exec**)).
- **Zombies & Orphans:** A terminated child remains a **zombie (`Z`)** in the process table until its parent calls `wait4()` (`rax = 61`) to reap its exit status. If a parent exits first, its running children become **orphans** and are reparented to PID 1 (`init`/`systemd`), which reaps them automatically.

### Building Executables & Shared Libraries (`.so`)

Every GNU assembly file begins with `.intel_syntax noprefix` (an assembler directive, not a CPU instruction) and exports entry/function symbols with `.global` so the linker (`ld`) can see them:

- **Standalone Executable (`as` + `ld`):**
  ```bash
  as -o app.o app.s
  ld -o app app.o
  ./app; echo $?                   # $? prints the low 8-bit exit code
  ```
- **Standalone Executable with Debug Info (`gcc`):**
  ```bash
  gcc -g -nostdlib -static -masm=intel app.s -o app
  ```
- **Shared Library (`.so`) for Reusable Functions:** Export the symbol with `.global my_func` and end with `ret` (never `sys_exit`, or you terminate the host process):
  ```bash
  as -o libcustom.o libcustom.s
  ld -shared -o libcustom.so libcustom.o
  ```
- **3 Ways to Debug a Shared Library (`.so`) in GDB:**
  1. **Standalone test driver (`_start` + `int3`):** Temporarily add a `_start:` that sets up test arguments in `rdi`/`rsi`, executes `int3`, and calls `my_func`; assemble/link normally (no `-shared`) and `run` under `gdb`.
  2. **Debug the host executable:** `gdb --args ./host_app ./libcustom.so [args]` (always pass the native ELF binary, not a wrapper script).
  3. **Pending breakpoint:** Inside GDB run `b my_func` (answer `y` to make it pending until `dlopen` loads the `.so`), then `run`.

### Software Breakpoints (`0xCC` / `int3`) & Cooperative Debugging

- **How GDB Breakpoints Work Under the Hood:** When you run `break *addr`, GDB saves the original byte at `addr` and temporarily patches **`0xCC`** (the 1-byte `int3` opcode) into `.text`. When the CPU hits `0xCC`, it raises `SIGTRAP`, pausing the process for GDB; on `continue`, GDB restores the original byte, steps past it, and re-inserts `0xCC`.
- **Cooperative Debugging:** You can embed `int3` directly in your own assembly so the program stops itself whenever a debugger is attached (`run` halts at `int3`). Outside a debugger, `int3` terminates the process with `Trace/breakpoint trap`—remove it before release.

### Complete GDB Command Reference

| GDB Command | Action |
| :--- | :--- |
| `gdb ./bin` / `gdb --args ./bin arg1` | Launch GDB on an executable (optionally with CLI arguments). |
| `starti` / `start` | Start and pause at the very first instruction (`_start`) / start of `main`. |
| `run [args]` (`r`) / `run < input` | Run freely until a breakpoint or `int3`, with optional CLI args or stdin redirection. |
| `continue` (`c`) / `quit` (`q`) | Resume execution until next breakpoint / exit GDB. |
| `stepi [n]` (`si`) / `nexti [n]` (`ni`) | Step `n` machine instructions (into `call` vs. over `call`). |
| `finish` | Run until the current function returns. |
| `b *0x401000` / `b *main+42` / `b func` | Set a breakpoint at an address, offset, or symbol. |
| `disassemble [fn]` (`disas`) | Disassemble the current function or named symbol. |
| `set disassembly-flavor intel` | Switch GDB disassembly to Intel syntax (put in `~/.gdbinit`). |
| `layout asm` / `layout regs` | Open TUI split view showing live disassembly and registers. |
| `info registers` (`i r`) | Print hex values of all general-purpose registers and `rflags`. |
| `info proc mappings` | Display the process's live virtual memory map (addresses and `rwx` permissions). |
| `print $rdi` (`p`) / `p/x $rdi` | Print a register or expression in decimal / hexadecimal. |
| `x/<n><u><f> <addr>` | Examine `<n>` units of size `<u>` (`b`=1B, `h`=2B, `w`=4B, `g`=8B) in format `<f>` (`x`=hex, `d`=dec, `s`=string, `i`=instruction, `a`=address). |
| `x/a $rsp+16` → `x/s <addr>` | Read a pointer from the stack (`argv[1]`), then print the string at that address. |
| `x/8gx $rsp` / `x/32bx $rsi` | Dump 8 qwords on the stack / 32 individual bytes at `$rsi`. |
| `display/8i $rip` / `display/4gx $rsp` | Auto-print expressions on every single stop/step. |
| `set $rdi = 0` | Overwrite a register's live value. |
| `set *((uint64_t *) $rsp) = 0x1234` | Overwrite memory live (use `uint8_t*`, `uint16_t*`, `uint32_t*`, `uint64_t*`). |
| `call func(arg1, arg2)` | Invoke a function directly inside the target process using C-like syntax. |
| `jump *0x401234` / `jump target_fn` | Redirect `$rip` directly to an address or function (skip checks / bypass broken code). |

### GDB Scripting & Automation

Put reusable GDB commands in a file (`script.gdb`) and run `gdb -x script.gdb ./binary`, pass one-liners with `-ex '<cmd>'`, or save defaults like `set disassembly-flavor intel` in **`~/.gdbinit`**.

- **Breakpoint Commands & Convenience Variables:**
  ```gdb
  start
  break *main+42
  commands
    silent
    set $val = *(unsigned long long *)($rbp - 0x32)
    printf "Current value: %llx\n", $val
    continue
  end
  continue
  ```
- **Catching Syscalls & Conditional Patching:**
  ```gdb
  start
  catch syscall read
  commands
    silent
    if ($rdi == 42)
      set $rdi = 0
    end
    continue
  end
  continue
  ```

---

## 13. POSIX Sockets & Multi-Process HTTP Server

Linux exposes TCP/IP connections via the **BSD/POSIX** (**P**ortable **O**perating **S**ystem **I**nterface) **socket API** as standard file descriptors (`read`, `write`, `close`).

### Server Socket Lifecycle & Concurrency Models

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 20, 'padding': 8}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, -apple-system, sans-serif', 'lineColor': '#64748b', 'primaryColor': '#f8fafc', 'primaryBorderColor': '#cbd5e1', 'primaryTextColor': '#0f172a', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8'}}}%%
flowchart LR
    subgraph SETUP ["Server Setup (Run Once at Startup)"]
        direction LR
        SOCK("<b>1. socket()</b><br/>rax = 41<br/>AF_INET(2), SOCK_STREAM(1)<br/>→ server_fd (r12)")
        BIND("<b>2. bind()</b><br/>rax = 49<br/>sockaddr_in (16B)<br/>0.0.0.0:80 (0x5000)")
        LISTEN("<b>3. listen()</b><br/>rax = 50<br/>Passive TCP queue")
        SOCK --> BIND --> LISTEN
    end

    ACCEPT("<b>4. accept()</b><br/>rax = 43<br/>Blocks → client_fd (r13)")

    subgraph WORKER ["Per Connection — fork() (rax = 57)"]
        direction LR
        PARENT("<b>Parent (rax &gt; 0)</b><br/>close(client_fd)<br/>Loop back to accept()")
        CHILD("<b>Child (rax == 0)</b><br/>close(server_fd)<br/>read → GET/POST → write")
    end

    EXIT("<b>exit(0)</b><br/>rax = 60<br/>close(client_fd)")

    LISTEN --> ACCEPT
    ACCEPT --> PARENT
    ACCEPT --> CHILD
    PARENT -. "next client" .-> ACCEPT
    CHILD --> EXIT

    classDef code fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef data fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px,color:#065f46
    classDef trans fill:#fffbeb,stroke:#f59e0b,stroke-width:1.5px,color:#78350f
    classDef danger fill:#fff1f2,stroke:#f43f5e,stroke-width:1.5px,color:#881337
    classDef shared fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.5px,color:#4c1d95
    classDef neutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#334155
    classDef focal fill:#b34712,stroke:#9a3412,stroke-width:1.5px,color:#ffffff
    class SOCK,BIND,LISTEN code
    class ACCEPT trans
    class PARENT shared
    class CHILD data
    class EXIT focal
    style SETUP fill:#ffffff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    style WORKER fill:#f8fafc,stroke:#f59e0b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78350f
```

1. **`socket(AF_INET=2, SOCK_STREAM=1, 0)` (`rax = 41`):** Allocates a TCP/IPv4 socket (`server_fd`).
2. **`bind(server_fd, &sockaddr_in, 16)` (`rax = 49`):** Binds to a local IPv4 address and TCP port using a 16-byte `sockaddr_in`:
   - Bytes `0..1`: `sin_family` = `0x0002` (`AF_INET`, little-endian)
   - Bytes `2..3`: `sin_port` = `0x5000` (Port `80` in **big-endian network byte order**, `0x0050` swapped → bytes `00 50`)
   - Bytes `4..7`: `sin_addr` = `0x00000000` (`0.0.0.0` / `INADDR_ANY`)
   - Bytes `8..15`: `sin_zero` = `0` (8 bytes of padding)
   *(Production tip: call `setsockopt` with `SO_REUSEADDR` (**S**ocket **O**ption: **Reuse** **Addr**ess) before `bind` to avoid `EADDRINUSE` (**E**rror: **Addr**ess **In** **Use**) when restarting a server while old sockets are in `TIME_WAIT`.)*
3. **`listen(server_fd, backlog)` (`rax = 50`):** Marks the socket passive to queue incoming TCP handshakes.
4. **`accept(server_fd, NULL, NULL)` (`rax = 43`):** Blocks until a client connects and returns a dedicated **`client_fd`**.
5. **Concurrency Models:**
   - **Iterative:** Handles one client (`read` → `write` → `close`) before looping back to `accept`.
   - **Multi-process (`fork`, `rax = 57`):** Spawns a child worker per connection while the parent closes its copy of `client_fd` and loops back to `accept` (isolated address spaces; reap children with `wait4` or `SIGCHLD` handler to avoid zombies).
   - **Event-driven (`poll`/`epoll`):** Monitors thousands of non-blocking sockets in a single thread without per-connection process overhead.

### Complete Concurrent HTTP `GET` & `POST` Web Server

```asm
.intel_syntax noprefix
.global _start

.section .rodata
http_ok:
    .ascii "HTTP/1.0 200 OK\r\n\r\n"
    .equ http_ok_len, . - http_ok

.section .text
_start:
    # 1. Create an IPv4 TCP socket: socket(AF_INET=2, SOCK_STREAM=1, protocol=0)
    xor rdx, rdx
    mov rsi, 1
    mov rdi, 2
    mov rax, 41                     # SYS_socket
    syscall
    mov r12, rax                    # Save listening server_fd in callee-saved r12

    # 2. Construct 16-byte struct sockaddr_in on the stack for 0.0.0.0:80
    push 0                          # Bytes 8..15: sin_zero padding (8 bytes)
    mov DWORD PTR [rsp-4], 0        # Bytes 4..7:  sin_addr = 0.0.0.0 (INADDR_ANY)
    mov WORD PTR [rsp-6], 0x5000    # Bytes 2..3:  sin_port = htons(80) (0x0050 swapped)
    mov WORD PTR [rsp-8], 2         # Bytes 0..1:  sin_family = AF_INET (2)
    sub rsp, 8                      # Advance rsp to start of 16-byte sockaddr_in

    # 3. Bind socket to port 80: bind(server_fd, &sockaddr_in, 16)
    mov rdx, 16
    mov rsi, rsp
    mov rdi, r12
    mov rax, 49                     # SYS_bind
    syscall
    add rsp, 16                     # Reclaim sockaddr_in stack space

    # 4. Mark socket as passive listener: listen(server_fd, backlog=0)
    xor rsi, rsi
    mov rdi, r12
    mov rax, 50                     # SYS_listen
    syscall

accept_loop:
    # 5. Block until an incoming client connects: accept(server_fd, NULL, NULL)
    xor rdx, rdx
    xor rsi, rsi
    mov rdi, r12
    mov rax, 43                     # SYS_accept
    syscall
    mov r13, rax                    # Save connected client_fd in callee-saved r13

    # 6. Fork a worker process to handle this client concurrently
    mov rax, 57                     # SYS_fork
    syscall
    test rax, rax
    jz handle_client                # rax == 0 means we are in the child worker process

    # Parent process: close its copy of client_fd and wait for the next connection
    mov rdi, r13
    mov rax, 3                      # SYS_close
    syscall
    jmp accept_loop

handle_client:
    # Child process: close inherited listening server_fd (only parent needs it)
    mov rdi, r12
    mov rax, 3                      # SYS_close
    syscall

    # Allocate two 1024-byte stack buffers: one for HTTP request, one for file I/O
    sub rsp, 2048
    mov r14, rsp                    # r14 = req_buf
    lea r15, [rsp + 1024]           # r15 = file_buf

    # Read raw HTTP request bytes from client socket
    mov rdx, 1024
    mov rsi, r14
    mov rdi, r13
    xor rax, rax                    # SYS_read (0)
    syscall
    mov rbx, rax                    # rbx = total request bytes read

    # Inspect first 4 bytes of request: "GET " in little-endian is 0x20544547
    cmp DWORD PTR [r14], 0x20544547
    je do_get

do_post:
    # Request line starts with "POST /path HTTP/1.0\r\n" -> path starts at offset 5
    lea rdi, [r14 + 5]
    mov rsi, rdi
.find_post_space:
    cmp BYTE PTR [rsi], ' '         # Scan forward until space separating path from HTTP version
    je .null_post_path
    inc rsi
    jmp .find_post_space
.null_post_path:
    mov BYTE PTR [rsi], 0           # Overwrite space with '\0' to null-terminate filepath

    # Scan forward for "\r\n\r\n" (0x0a0d0a0d in little-endian) marking end of HTTP headers
    inc rsi
.find_body:
    cmp DWORD PTR [rsi], 0x0a0d0a0d
    je .found_body
    inc rsi
    jmp .find_body
.found_body:
    add rsi, 4                      # Advance past "\r\n\r\n" to start of HTTP body
    mov r8, rsi                     # r8 = pointer to POST body payload

    # Calculate body_len = (req_buf + total_bytes_read) - body_ptr
    lea r9, [r14 + rbx]
    sub r9, r8                      # r9 = byte length of POST body

    # Open/create destination file: open(filepath, O_WRONLY|O_CREAT (0x41), 0777 (0x1ff))
    mov rdx, 0x1ff
    mov rsi, 0x41
    mov rax, 2                      # SYS_open
    syscall
    mov r10, rax                    # r10 = target file_fd

    # Write POST payload bytes to disk
    mov rdx, r9
    mov rsi, r8
    mov rdi, r10
    mov rax, 1                      # SYS_write
    syscall

    # Close destination file
    mov rdi, r10
    mov rax, 3                      # SYS_close
    syscall

    # Send HTTP 200 OK response header to client
    mov rdx, http_ok_len
    lea rsi, [rip + http_ok]
    mov rdi, r13
    mov rax, 1                      # SYS_write
    syscall
    jmp child_exit

do_get:
    # Request line starts with "GET /path HTTP/1.0\r\n" -> path starts at offset 4
    lea rdi, [r14 + 4]
    mov rsi, rdi
.find_get_space:
    cmp BYTE PTR [rsi], ' '         # Scan forward until space after filepath
    je .null_get_path
    inc rsi
    jmp .find_get_space
.null_get_path:
    mov BYTE PTR [rsi], 0           # Overwrite space with '\0' to null-terminate filepath

    # Open requested file read-only: open(filepath, O_RDONLY=0, mode=0)
    xor rdx, rdx
    xor rsi, rsi
    mov rax, 2                      # SYS_open
    syscall
    mov r10, rax                    # r10 = opened file_fd

    # Read file contents into file_buf
    mov rdx, 1024
    mov rsi, r15
    mov rdi, r10
    xor rax, rax                    # SYS_read (0)
    syscall
    mov r9, rax                     # r9 = number of file bytes read

    # Close requested file
    mov rdi, r10
    mov rax, 3                      # SYS_close
    syscall

    # Send HTTP 200 OK response header to client
    mov rdx, http_ok_len
    lea rsi, [rip + http_ok]
    mov rdi, r13
    mov rax, 1                      # SYS_write
    syscall

    # Send file contents back to client: write(client_fd, file_buf, bytes_read)
    mov rdx, r9
    mov rsi, r15
    mov rdi, r13
    mov rax, 1                      # SYS_write
    syscall

child_exit:
    # Close client socket and exit child worker process cleanly
    mov rdi, r13
    mov rax, 3                      # SYS_close
    syscall

    xor rdi, rdi
    mov rax, 60                     # SYS_exit (60)
    syscall
```

---

## 14. Cryptic Acronyms, Mnemonics & Etymology Glossary

> Companion reference for Sections 1–13 of `x86_64_systems_programming_notes.md`, decoding every cryptic abbreviation, legacy Unix name, assembly mnemonic, syscall, signal, and flag used in the notes.

---

### Section 1–2: CPU, Virtual Memory, ELF & Dynamic Linking

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`ALU`** | **A**rithmetic **L**ogic **U**nit | CPU circuit that executes integer arithmetic (`add`, `sub`) and bitwise logic (`and`, `or`, `xor`). |
| **`SIMD`** | **S**ingle **I**nstruction, **M**ultiple **D**ata | Hardware vectorization where one instruction operates on multiple values packed into one register. |
| **`MMX`** | **M**ulti**M**edia e**X**tensions *(trademarked)* | Intel's 1997 first x86 SIMD extension, adding eight 64-bit integer vector registers (`mm0`–`mm7`) for audio, video, and 2D graphics. |
| **`XMM` / `YMM` / `ZMM`** | e**X**tended **MM**X (then **Y**, **Z**) | 128-bit (`xmm`, SSE), 256-bit (`ymm`, AVX), and 512-bit (`zmm`, AVX-512) vector registers. `Y` and `Z` simply follow `X` alphabetically. |
| **`SSE` / `AVX`** | **S**treaming **S**IMD **E**xtensions / **A**dvanced **V**ector **E**xtensions | Successive generations of x86 vector/floating-point instruction sets. |
| **`QWORD` / `DWORD` / `WORD`** | **Q**uad / **D**ouble / **Word** | On x86, a legacy `WORD` is **16 bits** (from the 8086), so `DWORD` = 32 bits and `QWORD` = 64 bits. |
| **`MMU`** | **M**emory **M**anagement **U**nit | CPU hardware that translates virtual addresses to physical RAM via page tables and enforces `R`/`W`/`X` permissions. |
| **`TLB`** | **T**ranslation **L**ookaside **B**uffer | High-speed hardware cache inside the MMU storing recent virtual-to-physical page translations. |
| **`ELF`** | **E**xecutable and **L**inkable **F**ormat | Standard Linux binary format for executables, `.o` object files, `.so` shared libraries, and core dumps. |
| **`.text`** | Program **Text** (machine code) | Early computing term for compiled instructions (mapped `R-X`). |
| **`.rodata`** | **R**ead-**O**nly **Data** | String literals and constant tables (mapped `R--`). |
| **`.bss`** | **B**lock **S**tarted by **S**ymbol | 1950s IBM 704 assembler directive; today holds uninitialized/zero-filled globals (0 bytes on disk, `RW-` in RAM). |
| **`.so`** | **S**hared **O**bject | Linux dynamically linked library (like `.dll` on Windows). |
| **`PIC` / `PIE`** | **P**osition-**I**ndependent **C**ode / **E**xecutable | Code using `rip`-relative addressing so it can load at any virtual address. |
| **`ASLR`** | **A**ddress **S**pace **L**ayout **R**andomization | Kernel defense that randomizes code, stack, heap, and library base addresses on every run. |
| **`PLT` / `GOT`** | **P**rocedure **L**inkage **T**able / **G**lobal **O**ffset **T**able | Stub code (`PLT`) + writable pointer table (`GOT`) that let PIE binaries call shared-library functions resolved at runtime. |
| **`RELRO`** | **Rel**ocation **R**ead-**O**nly | Hardening mode (`Full RELRO`) that resolves all GOT entries at startup and marks the GOT read-only to prevent hijacking. |
| **`dlopen` / `dlsym`** | **D**ynamic **L**ink **Open** / **Sym**bol | Runtime APIs to load a `.so` plugin on demand and look up a function pointer by name. |
| **`RTLD_LAZY`** | **R**un-**T**ime **L**ink **D**ynamic: **Lazy** | `dlopen` flag telling the loader to resolve symbols only when first called instead of upfront. |
| **`LD_PRELOAD`** | **L**oa**d**er **Preload** | Environment variable forcing `ld-linux` to load a custom `.so` before `libc` to hook/override symbols. |
| **`SUID`** | **S**et **U**ser **ID** (upon execution) | File permission bit that runs a binary with its owner's privileges (e.g., `root`); dropped when attaching `gdb`/`strace`. |
| **`.asciz`** | **ASCII** + **Z**ero terminator | Assembler directive that emits ASCII bytes followed by a trailing `0x00` (`'\0'`). |
| **`lea`** | **L**oad **E**ffective **A**ddress | Computes `[base + idx*scale + disp]` and stores the *address* itself without reading RAM. |
| **`movabs`** | **Mov**e **Abs**olute (64-bit immediate) | Loads a full 64-bit constant into a register (normal `mov` immediates max out at 32-bit sign-extended). |

---

### Section 3: The Hardware Stack & Process Startup

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`LIFO`** | **L**ast-**I**n, **F**irst-**O**ut | Stack ordering: the most recently `push`ed value is the first one `pop`ped. |
| **`NX` / `W^X`** | **N**o-e**X**ecute / **W**rite **XOR** e**X**ecute | Hardware/OS policy ensuring a memory page (like the stack) is never both writable and executable at the same time. |
| **`argc` / `argv`** | **Arg**ument **C**ount / **Arg**ument **V**ector | Number of CLI arguments and the `NULL`-terminated array of pointers to those argument strings. |
| **`envp`** | **Env**ironment **P**ointer | `NULL`-terminated array of pointers to `"NAME=VALUE"` environment strings. |
| **`auxv`** | **Aux**iliary **V**ector | Array of `(type, value)` metadata pairs placed on the initial stack by the kernel (e.g., `AT_RANDOM` for stack canaries, `AT_ENTRY` for `_start`). |
| **`AT_*`** | **A**uxiliary **T**ype | Prefix for `auxv[]` entry keys (`AT_RANDOM`, `AT_ENTRY`, `AT_PAGESZ`). |

---

### Section 4–5: Data Representation, Arithmetic & Binary Inspection

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`MSB` / `LSB`** | **M**ost / **L**east **S**ignificant **B**it (or **B**yte) | Highest-weight bit/byte (sign bit in two's complement) vs. lowest-weight bit/byte (bit 0 = even/odd). |
| **`LOBYTE`** | **Lo**w **Byte** | The lowest 8 bits (`0x00`–`0xFF`) of a value, extracted via `and rax, 0xff` or `al`. |
| **`IEEE 754`** | **I**nstitute of **E**lectrical and **E**lectronics **E**ngineers Standard **754** | Universal binary representation for `float` (32-bit) and `double` (64-bit), including `±∞` and `NaN` (**N**ot **a** **N**umber). |
| **`movss` / `movsd`** | **Mov**e **S**calar **S**ingle / **S**calar **D**ouble | Move a single 32-bit `float` (`ss`) or 64-bit `double` (`sd`) in `xmm` registers. |
| **`ucomisd`** | **U**nordered **Com**pare Scalar **I**nteger-flags **S**calar **D**ouble | Compares two 64-bit doubles and sets `ZF`/`CF` in `rflags` (handles `NaN` without raising an exception). |
| **`cvtsi2sd` / `cvttsd2si`** | **C**on**v**er**t** **S**igned **I**nt **to** **S**calar **D**ouble (and **T**runcated reverse) | Converts between integer registers and `xmm` doubles (`tt` = truncate toward zero). |
| **`shl` / `shr` / `sar`** | **Sh**ift **L**eft / **Sh**ift **R**ight / **S**hift **A**rithmetic **R**ight | Bit shifts: `shr` fills `0`s on the left (unsigned); `sar` copies the sign bit (signed). |
| **`rol` / `ror`** | **Ro**tate **L**eft / **Ro**tate **R**ight | Circular bit shifts that wrap shifted-out bits back into the opposite end. |
| **`imul` / `idiv`** | **I**nteger (Signed) **Mul**tiply / **Div**ide | Signed variants of `mul` and `div`. |
| **`SIGFPE`** | **Sig**nal: **F**loating-**P**oint **E**xception | Historical name for arithmetic trap signal `8`—also raised on **integer** divide-by-zero or `div`/`idiv` quotient overflow! |
| **`ldd`** | **L**ist **D**ynamic **D**ependencies | Prints the `.so` shared libraries required by an executable. |
| **`nm`** | **N**a**m**e list | Lists symbol names (functions, globals) in an ELF object or binary. |
| **`xxd`** | He**x** **D**ump | Creates a side-by-side hex + ASCII dump of a file. |
| **`strace` / `ltrace`** | **S**ystem-call **Trace** / **L**ibrary-call **Trace** | Dynamically trace kernel syscalls (`strace`) vs. shared-library C calls (`ltrace`). |

---

### Section 6–7: Linux Syscalls, Error Codes & Control Flow

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`fd`** | **F**ile **D**escriptor | Small non-negative integer (`0`=`stdin`, `1`=`stdout`, `2`=`stderr`, `3+`=opened files/sockets). |
| **`lseek`** | **L**ong **Seek** | Repositions a file offset. Renamed from 16-bit `seek()` when 32-bit `long` offsets were introduced in Version 7 Unix. |
| **`mmap` / `munmap` / `mprotect`** | **M**emory **Map** / **Unmap** / **Protect** | Map virtual pages, unmap them, or change their `R`/`W`/`X` permissions. |
| **`brk`** | Program **Br**ea**k** | Moves the end address of the process's heap data segment. |
| **`dup2`** | **Dup**licate (version **2**) | Duplicates `oldfd` onto a specific target `newfd` (used for shell redirection and pipes). |
| **`execve`** | **Exec**ute (**v**ector args, **e**nvironment) | Replaces the current process image; `v` = `argv[]` array, `e` = `envp[]` array. |
| **`wait4`** | **Wait** (**4** arguments) | Reaps a terminated child process and optionally collects resource usage (`rusage`). |
| **`ENOENT`** | **E**rror: **No** such **Ent**ry (file/dir) | `-2`: Path does not exist. |
| **`EBADF`** | **E**rror: **Bad** **F**ile descriptor | `-9`: File descriptor is invalid or not open for that operation. |
| **`EACCES`** | **E**rror: **Acces**s denied | `-13`: Permission denied (missing the second `s` from early Unix 6-char identifier limits). |
| **`EFAULT`** | **E**rror: Bad address (**Fault**) | `-14`: Pointer passed to the kernel points to unmapped/invalid memory. |
| **`O_RDONLY` / `O_WRONLY` / `O_CREAT`** | **O**pen: **R**ea**d**-**Only** / **Wr**ite-**Only** / **Creat**e | Bitmask flags for `open()` (`O_CREAT` drops the `e` for the same historical Unix length limit). |
| **`ZF` / `SF` / `CF` / `OF`** | **Z**ero / **S**ign / **C**arry / **O**verflow **F**lag | Status bits in `rflags` tested by conditional jumps. |
| **`nop`** | **No** **Op**eration | 1-byte instruction (`0x90`) that does nothing except advance `rip` (used for padding/alignment). |
| **`setcc`** | **Set** byte on **C**ondition **C**ode | Family of instructions (`setz`, `setnz`, etc.) that write `1` or `0` into an 8-bit register based on `rflags` without branching. |
| **`ja`/`jb` vs. `jg`/`jl`** | **J**ump **A**bove/**B**elow vs. **G**reater/**L**ess | `a`/`b` = **unsigned** comparisons (`CF`); `g`/`l` = **signed** comparisons (`SF`/`OF`). |

---

### Section 8–11: Endianness, String Primitives, ABI & Text Encoding

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`htons` / `ntohs`** | **H**ost-**to**-**N**etwork **S**hort (and reverse) | Swaps 16-bit integers (TCP/UDP ports) between x86 little-endian and network big-endian (`htonl`/`ntohl` = 32-bit **L**ong). |
| **`bswap`** | **B**yte **Swap** | Single instruction that reverses byte order of a 32-bit or 64-bit register. |
| **`movzx` / `movsx` / `movsxd`** | **Mov**e **Z**ero-e**x**tend / **S**ign-e**x**tend (**D**word) | Widen smaller integers into larger registers (`movsxd` specifically sign-extends 32-bit to 64-bit). |
| **`cdq` / `cqo`** | **C**onvert **D**word to **Q**word / **Q**word to **O**ctword | Sign-extends `eax`→`edx:eax` or `rax`→`rdx:rax` right before signed `idiv`. |
| **`cmovcc`** | **C**onditional **Mov**e on **C**ondition **C**ode | Moves a register only if a flag condition holds, avoiding branch mispredictions. |
| **`xchg`** | e**Xch**an**g**e | Swaps two values (implicitly atomic with a bus `LOCK` when one operand is memory). |
| **`cld`** | **Cl**ear **D**irection Flag | Sets `DF = 0` so hardware string instructions increment pointers upward. |
| **`rep movsb` / `stosb`** | **Rep**eat **Mov**e / **Sto**re **S**tring **B**yte | Hardware `memcpy` (`movsb`) and `memset` (`stosb`) looping `rcx` times. |
| **`repz cmpsb` / `repnz scasb`** | **Rep**eat while **Z**ero **C**o**mp**are / **N**ot **Z**ero **Sca**n **S**tring **B**yte | Hardware `memcmp` (`cmpsb`) and `strlen`/`memchr` (`scasb`). |
| **`ABI`** | **A**pplication **B**inary **I**nterface | Calling conventions, register ownership, and stack alignment rules (Linux x86-64 uses **System V AMD64 ABI**). |
| **`movaps`** | **Mov**e **A**ligned **P**acked **S**ingle-precision | 16-byte SSE move that requires 16-byte memory alignment—the reason misaligned `rsp` crashes `printf` with `SIGSEGV`. |
| **`ASCII`** | **A**merican **S**tandard **C**ode for **I**nformation **I**nterchange | 7-bit character encoding (`0x00`–`0x7F`). |
| **`UTF-8` / `BOM`** | **U**nicode **T**ransformation **F**ormat (8-bit) / **B**yte **O**rder **M**ark | Variable-width Unicode encoding (`UTF-8`); optional `0xFEFF` header (`BOM`) used by UTF-16 to signal endianness. |
| **`atoi` / `itoa`** | **A**SCII **to** **I**nteger / **I**nteger **to** **A**SCII | Classic C/systems functions for parsing decimal strings into integers and formatting integers back to strings. |

---

### Section 12–13: Signals, Processes, GDB & POSIX Sockets

| Term | Stands For | Why It's Named That / What It Means |
| :--- | :--- | :--- |
| **`SIGSEGV` / `SIGINT` / `SIGCHLD` / `SIGALRM` / `SIGKILL` / `SIGTRAP`** | **Sig**nal: **Seg**mentation **V**iolation / **Int**errupt (`Ctrl+C`) / **Ch**i**ld** exited / **Al**a**rm** timer / **Kill** (unblockable) / **Trap** (`int3` breakpoint) | Kernel-delivered asynchronous software interrupts. |
| **`rt_sigaction` / `rt_sigreturn`** | **R**eal-**T**ime **Sig**nal **Action** / **Return** | Modern Linux syscalls for registering signal handlers and restoring the saved `ucontext` (**U**ser **Context** register snapshot). |
| **`CoW`** | **C**opy-**o**n-**W**rite | `fork()` optimization: parent and child share read-only physical pages until one writes, triggering a lazy copy. |
| **`O_CLOEXEC`** | **O**pen: **Clo**se-on-**Exec** | Flag that automatically closes a file descriptor when `execve()` runs so child programs don't inherit leaked fds. |
| **`int3`** | **Int**errupt **3** (opcode `0xCC`) | 1-byte software breakpoint instruction that raises `SIGTRAP` to pause execution for GDB. |
| **`GDB` / `TUI`** | **G**NU **D**ebugger / **T**ext **U**ser **I**nterface | Debugger and its split-pane terminal UI (`layout asm`, `layout regs`). |
| **`POSIX`** | **P**ortable **O**perating **S**ystem **I**nterface (for Uni**x**) | Standard defining Unix/Linux APIs like sockets, file descriptors, and signals. |
| **`AF_INET`** | **A**ddress **F**amily: **I**nter**net** (IPv4) | Socket domain constant (`2`) for IPv4 networking. |
| **`SOCK_STREAM`** | **Sock**et: **Stream** | Socket type constant (`1`) for reliable, byte-stream TCP connections. |
| **`sockaddr_in`** | **Sock**et **Addr**ess (**In**ternet / IPv4) | 16-byte struct with fields `sin_family` (**S**ockaddr **In**ternet family), `sin_port`, `sin_addr`, and `sin_zero` padding. |
| **`INADDR_ANY`** | **In**ternet **Addr**ess: **Any** (`0.0.0.0`) | Binds a server socket to all available local network interfaces. |
| **`SO_REUSEADDR`** | **S**ocket **O**ption: **Reuse** **Addr**ess | `setsockopt` flag allowing a restarted server to immediately rebind a port still stuck in TCP `TIME_WAIT`. |
| **`EADDRINUSE`** | **E**rror: **Addr**ess **In** **Use** | Error returned by `bind()` when another socket (or a `TIME_WAIT` socket) still holds that IP/port. |
