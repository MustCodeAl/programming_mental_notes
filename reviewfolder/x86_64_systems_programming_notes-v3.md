# x86-64 Architecture & Linux Systems Programming Reference

---

## 1. CPU Registers & Data Representation

A **CPU register** is a tiny, ultra-fast storage location built directly inside the processor chip. Unlike main memory (RAM), which requires bus transactions and takes dozens to hundreds of CPU clock cycles to access, registers operate at processor speed (often within a single clock cycle). Virtually all arithmetic, logic, and address calculations happen inside registers.

The x86-64 architecture provides **16 general-purpose 64-bit registers** alongside the instruction pointer (`rip`, which holds the memory address of the next instruction to execute) and the flags register (`rflags`, which stores status bits from recent comparisons and arithmetic).

### Sub-Register Bit Slicing
For backward compatibility with 32-bit (IA-32), 16-bit (8086), and 8-bit architectures, you can read or write smaller portions ("slices") of any 64-bit register directly:

| 64-bit (`QWORD`) | Lower 32-bit (`DWORD`) | Lower 16-bit (`WORD`) | Lower 8-bit (`BYTE`) | System V AMD64 ABI / Hardware Role |
| :--- | :--- | :--- | :--- | :--- |
| `rax` | `eax` | `ax` | `al` | Primary return value; Linux syscall number |
| `rdi` | `edi` | `di` | `dil` | 1st integer/pointer argument |
| `rsi` | `esi` | `si` | `sil` | 2nd integer/pointer argument |
| `rdx` | `edx` | `dx` | `dl` | 3rd integer/pointer argument; upper 64 bits of 128-bit multiply/divide |
| `rcx` | `ecx` | `cx` | `cl` | 4th function argument; implicit counter for shifts and string loops |
| `r10` | `r10d` | `r10w` | `r10b` | 4th Linux syscall argument (replaces `rcx` during `syscall`) |
| `r8` | `r8d` | `r8w` | `r8b` | 5th function/syscall argument |
| `r9` | `r9d` | `r9w` | `r9b` | 6th function/syscall argument |
| `rsp` | `esp` | `sp` | `spl` | Hardware stack pointer (always points to the current top of the stack) |
| `rbp` | `ebp` | `bp` | `bpl` | Frame/base pointer (anchors local variables on the stack; callee-saved) |
| `rbx` | `ebx` | `bx` | `bl` | General-purpose storage (callee-saved) |
| `r12`–`r15` | `r12d`–`r15d` | `r12w`–`r15w` | `r12b`–`r15b` | General-purpose storage (callee-saved) |

### The 32-Bit Zero-Extension Rule
x86-64 handles partial writes differently depending on register width:
* **Writing to a 32-bit register** (such as `mov eax, 1` or `xor eax, eax`) **automatically clears the upper 32 bits** of the 64-bit `rax` register to `0`. Because of this hardware rule, `xor eax, eax` is the idiomatic way to zero out all 64 bits of `rax` using fewer machine-code bytes than `mov rax, 0`.
* **Writing to a 16-bit or 8-bit register** (such as `mov ax, 1` or `mov al, 1`) **leaves the upper 48 or 56 bits untouched**. If `rax` previously held garbage in its upper bytes, writing only to `al` preserves those upper bits.

---

## 2. Virtual Memory, Paging & ELF Linking

When a Linux program runs, it never interacts with physical RAM chips directly. Instead, the operating system kernel and the CPU's **Memory Management Unit (MMU)** provide every process with its own isolated **virtual address space** (on x86-64 Linux, user space spans `0x0000000000000000` through `0x00007fffffffffff`).

### How Virtual Memory Works
* **Pages and Page Tables:** Virtual memory is divided into fixed-size blocks called **pages** (typically **4 KiB**, or 4,096 bytes). The kernel maintains multi-level **page tables** that map each virtual page to a physical frame in RAM (or mark it unmapped).
* **Hardware Permissions:** Every page table entry enforces **Read (`R`)**, **Write (`W`)**, and **Execute (`X`)** permissions. Attempting to write to a read-only page, execute data on a non-executable stack, or dereference an unmapped address triggers a hardware page fault, causing the kernel to terminate the process with `SIGSEGV` (Segmentation Fault).

### Process Memory Segments & ELF Sections
When the kernel loads an **ELF (Executable and Linkable Format)** binary into memory, it maps distinct sections with specific permissions:

| Segment / Section | Permissions | Contents & Purpose |
| :--- | :--- | :--- |
| **`.text`** | `R-X` | Compiled machine instructions. Read-only and executable so code cannot accidentally overwrite itself. |
| **`.rodata`** | `R--` | Read-only data such as string literals (`"Hello, world\0"`) and constant lookup tables. |
| **`.data`** | `RW-` | Initialized global and static variables whose values are known at compile time. |
| **`.bss`** | `RW-` | Uninitialized global and static variables. Takes zero bytes on disk; the kernel zero-fills this region in memory at startup. |
| **Heap** | `RW-` | Dynamic runtime memory (`malloc`, `brk`, `mmap`), growing upward toward higher addresses. |
| **Stack** | `RW-` | Per-thread call frames, return addresses, and local variables, growing downward toward lower addresses. |

### Addressing Modes, `mov` vs. `lea` & Pointer Qualifiers
In Intel syntax, square brackets `[...]` **dereference** a memory address (reading or writing the bytes stored at that location), much like `*ptr` in C. Without brackets, an operand refers to the register value or constant itself.

* **Scaled-Index Addressing:** x86-64 can compute complex array or struct offsets in a single instruction using `[base + index * scale + displacement]`, where `scale` must be `1`, `2`, `4`, or `8` (matching standard byte, 16-bit, 32-bit, and 64-bit element sizes).
* **`mov` vs. `lea` (Load Effective Address):**
  * `mov rax, [rbx + rcx*8 + 16]` calculates the address `rbx + rcx*8 + 16`, **reads 8 bytes from memory** at that location, and stores the loaded value into `rax`.
  * `lea rax, [rbx + rcx*8 + 16]` calculates that exact same address `rbx + rcx*8 + 16`, **does not touch memory**, and stores the resulting address itself into `rax` (like `&arr[i]` in C). Compilers frequently use `lea` as a fast three-operand arithmetic instruction.
* **`rip`-Relative Addressing:** Modern Position-Independent Executables (PIE) locate global variables relative to the current instruction pointer (`lea rsi, [rip + msg]`), allowing the kernel to load the program at any randomized base address (ASLR) without patching code bytes.
* **Pointer Size Qualifiers:** When copying an immediate number into memory, the CPU does not know how many bytes to write unless you specify a size qualifier:
  * `BYTE PTR [addr]` (1 byte / 8 bits)
  * `WORD PTR [addr]` (2 bytes / 16 bits)
  * `DWORD PTR [addr]` (4 bytes / 32 bits)
  * `QWORD PTR [addr]` (8 bytes / 64 bits)

### Linear Addressing & Virtual Memory
Registers are fast but limited, so bulk data lives in memory. Each address refers to **1 byte**.

* **Usable 64-bit Linux range:** `0x10000` to `0x7fffffffffff` (~127 TiB of virtual address space). Addresses below `0x10000` stay unmapped so `NULL` pointer dereferences crash immediately.
* **Dynamic regions:** Beyond the initial ELF segments, `mmap` and `malloc` map additional regions at runtime.

### Addressing Modes, Address Calculation & `lea`
In Intel syntax, `[...]` dereferences an address (like `*ptr` in C). Without brackets, the operand is the register value or constant itself.

* **Scaled-index addressing:** Hardware supports `[base + index * scale + displacement]`, where `scale` is `1`, `2`, `4`, or `8`:
  ```asm
  mov rax, 0
  mov rbx, [rsp + rax*8]     # qword at rsp
  inc rax
  mov rcx, [rsp + rax*8]     # next qword (rsp + 8)
  ```
* **`mov` vs. `lea`:**
  * `mov rax, [rbx + rcx*8 + 16]` computes the address and **loads 8 bytes from memory** into `rax`.
  * `lea rax, [rbx + rcx*8 + 16]` computes the address and stores the **address itself** in `rax` without touching memory (like `&arr[i]`). Compilers also use it for fast arithmetic, and it's useful for checking a computed address before dereferencing it:
    ```asm
    mov rax, 1
    pop rcx
    lea rbx, [rsp + rax*8 + 5]
    mov rbx, [rbx]
    ```
* **`rip`-relative addressing:** `rip` always points to the **next** instruction. `lea` and `mov` can reference it directly to access data embedded near code (used by PIE binaries under ASLR):
  ```asm
  lea rax, [rip]             # address of next instruction
  lea rax, [rip + 8]         # address of next instruction + 8
  mov rax, [rip]             # load 8 bytes starting at next instruction
  ```

### Transfer Sizes (Partials & Pointer Qualifiers)
* **Partial registers:** The register's width sets the transfer size. An 8-byte write at `0x133337` writes to `0x133337`..`0x13333e`.
  ```asm
  mov rax, 0x12345
  mov rbx, [rax]             # load 8 bytes
  mov rax, 0x133337
  mov [rax], ebx             # store lower 4 bytes
  mov bh, [rax]              # load 1 byte into bh
  ```
  > **32-bit partial load:** `mov eax, [rbx]` zeroes the upper 32 bits of `rax`. Storing a 32-bit partial (`mov [rax], ebx`) leaves `rbx` untouched.
* **Immediate writes:** Writing a constant directly to memory requires an explicit size qualifier (zero-padded to fit):
  * `BYTE PTR [addr]` (1 byte)
  * `WORD PTR [addr]` (2 bytes)
  * `DWORD PTR [addr]` (4 bytes) — e.g., `mov DWORD PTR [rax], 0x1337`
  * `QWORD PTR [addr]` (8 bytes)
  * *NASM note:* Use `DWORD [addr]` without `PTR`.

---

## 3. The Hardware Stack

The stack is a LIFO region tracked by `rsp`. It holds temporary values, local variables, and function return addresses.

### Downward Growth
On x86-64, the stack grows toward **lower** addresses (`push` decrements `rsp`; `pop` increments it):

* **`push reg`:** `sub rsp, 8` then `mov [rsp], reg`. Leaves `reg` unchanged.
* **`pop reg`:** `mov reg, [rsp]` then `add rsp, 8`. Can pop into any register.
* **32-bit immediate limit:** `push imm` only accepts up to a 32-bit immediate (sign-extended to 64 bits). For a 64-bit constant, load it into a register first (`mov rax, 0x...; push rax`).
* **Bulk allocation:** Subtract from `rsp` to reserve space (`sub rsp, 64`), and add it back before returning (`add rsp, 64`).

### Stack Addresses as a Number Line
Treat stack addresses as a horizontal number line rather than a vertical box:

```text
smaller addresses                                      larger addresses
...  rsp-0x10      rsp-0x08      rsp      rsp+0x08      rsp+0x10  ...
     <-- push moves rsp left              pop moves rsp right -->
```

* `[rsp+8]` reads a **larger** address (older data).
* `[rsp-8]` reads a **smaller** address (below the current top of the stack).

### Initial Process Stack Layout (`execve`)
Before jumping to `_start`, the kernel places program launch data at the initial `rsp` and higher addresses:

```text
Higher Addresses
+-----------------------------------+
| NULL                              |  End of envp[]
| envp[0], envp[1], ...             |  Pointers to "KEY=VALUE" strings
| NULL                              |  End of argv[]
| argv[0], argv[1], ...             |  Pointers to argument strings
| argc                              |  <-- Initial rsp (64-bit int)
+-----------------------------------+
Lower Addresses (stack grows this way)
```
---

## 4. Bitwise Operations & Integer Arithmetic

At the hardware level, all integers, characters, memory addresses, and CPU flags are stored as binary bit patterns. Bitwise instructions manipulate individual bits directly without carries between columns.

### Essential Bitwise Idioms
* **Zeroing a Register (`xor eax, eax`):** XORing any value with itself always produces `0`.
* **Bit Masking (`and rax, 0xff`):** Keeps only the lowest 8 bits (`0x00`–`0xff`) and clears all upper bits to `0`.
* **Setting Specific Bits (`or al, 0x20`):** Forces bit 5 to `1` while leaving all other bits unchanged.
* **Clearing Specific Bits (`and al, 0xdf`):** `0xdf` is `11011111` in binary; ANDing with it forces bit 5 to `0` while keeping every other bit intact.
* **Bit Shifts (`shl` / `shr` / `sar`):**
  * `shl rax, n` shifts bits left by `n` positions (fast unsigned multiplication by $2^n$).
  * `shr rax, n` shifts bits right logically, filling vacated upper bits with `0` (unsigned division by $2^n$).
  * `sar rax, n` shifts bits right arithmetically, copying the original sign bit into vacated upper bits (signed division by $2^n$).

### Integer Division (`div` and `idiv`)
Unlike `add` or `imul`, x86-64 integer division uses fixed registers and expects a **128-bit dividend** formed by concatenating `rdx` (upper 64 bits) and `rax` (lower 64 bits), written as `rdx:rax`:
1. Load the 64-bit dividend into `rax`.
2. Clear `rdx` (`xor rdx, rdx`) for unsigned `div`, or sign-extend `rax` into `rdx` (`cqo`) for signed `idiv`. **Forgetting to prepare `rdx` leaves leftover values in the upper 64 bits, causing either wrong results or a hardware divide-overflow exception (`SIGFPE`).**
3. Execute `div rbx` (or `idiv rbx`): the **quotient** is written to `rax`, and the **remainder** is written to `rdx`.

---

## 5. Binary Inspection & Runtime Introspection

Before running or debugging a compiled binary, systems programmers inspect both its static file layout on disk and its dynamic behavior at runtime:

| Tool | Inspection Type | What It Reveals |
| :--- | :--- | :--- |
| **`file binary`** | Static | File format (ELF 64-bit), target CPU (x86-64), linking mode (static vs. dynamic), and whether debug symbols are stripped. |
| **`strings binary`** | Static | Printable ASCII/UTF-8 character sequences embedded in `.rodata` or `.data`. |
| **`readelf -a binary`** | Static | ELF headers, section offsets, memory segment permissions, entry point address, and imported dynamic symbols. |
| **`objdump -d -M intel binary`** | Static | Disassembles executable machine code in `.text` back into human-readable Intel-syntax assembly instructions. |
| **`strace ./binary`** | Dynamic | Traces every **Linux system call** made by the process at runtime, printing syscall names, arguments, and return codes. |
| **`ltrace ./binary`** | Dynamic | Traces calls to shared **C library functions** (such as `printf`, `malloc`, or `strcmp`) in dynamically linked binaries. |

---

## 6. Linux System Calls & Ring Transitions

### What Is a System Call?
Modern operating systems separate execution into two hardware privilege levels enforced by the CPU:
* **User Mode (Ring 3):** Where normal applications run. Code in Ring 3 cannot directly read raw disk sectors, send network packets, allocate physical RAM pages, or terminate other processes. Attempting privileged hardware operations directly causes a CPU protection fault.
* **Kernel Mode (Ring 0):** Where the Linux kernel runs with unrestricted access to CPU hardware, memory tables, filesystems, and network interfaces.

A **system call (syscall)** is the controlled interface that allows a Ring 3 user program to ask the Ring 0 kernel to perform a privileged operation on its behalf (such as opening a file, reading bytes from a socket, spawning a new process, or exiting cleanly).

### How `syscall` Works at the Hardware Level
1. Your program loads the **syscall number** (an integer identifying which kernel service you want) into `rax`, and places up to six arguments into **`rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`**.
2. Your program executes the **`syscall`** instruction.
3. The CPU saves the user-space return address (`rip`) into `rcx`, saves `rflags` into `r11`, switches privilege level from Ring 3 to Ring 0, and jumps to the kernel's system call dispatcher.
4. The kernel validates the arguments, performs the requested operation, places the result (or a negative error code like `-ENOENT`) into `rax`, and executes `sysret` to return control to user space at the instruction immediately following `syscall`.

*(Note: Because `syscall` overwrites `rcx` and `r11` in hardware, the Linux syscall ABI uses `r10` instead of `rcx` for the 4th argument, unlike regular C function calls.)*

### File Descriptors
When a process opens a file, pipe, or network socket via `open` or `socket`, the kernel returns a non-negative integer called a **file descriptor (`fd`)**. Every new Linux process starts with three standard descriptors already open:
* **`0` (`stdin`):** Standard input (keyboard or piped input).
* **`1` (`stdout`):** Standard output (terminal screen or piped output).
* **`2` (`stderr`):** Standard error (diagnostic output stream).

### Essential x86-64 Linux Syscalls

| Syscall | `rax` | `rdi` | `rsi` | `rdx` | Return Value (`rax`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`read`** | `0` | `int fd` | `char *buf` | `size_t count` | Bytes read (`0` on EOF, `< 0` on error) |
| **`write`** | `1` | `int fd` | `const char *buf` | `size_t count` | Bytes written (`< 0` on error) |
| **`open`** | `2` | `const char *pathname` | `int flags` (`0`=`O_RDONLY`, `0x41`=`O_WRONLY\|O_CREAT`) | `umode_t mode` (`0777` = `0x1ff`) | New file descriptor `fd` (`< 0` on error) |
| **`close`** | `3` | `int fd` | — | — | `0` on success (`< 0` on error) |
| **`socket`** | `41` | `int domain` (`2`=`AF_INET`) | `int type` (`1`=`SOCK_STREAM`) | `int protocol` (`0`=`IP`) | Socket file descriptor `sockfd` |
| **`accept`** | `43` | `int sockfd` | `struct sockaddr *addr` (`0` = NULL) | `socklen_t *addrlen` (`0` = NULL) | Connected client socket `client_fd` |
| **`bind`** | `49` | `int sockfd` | `const struct sockaddr *addr` | `socklen_t addrlen` (`16`) | `0` on success (`< 0` on error) |
| **`listen`** | `50` | `int sockfd` | `int backlog` | — | `0` on success (`< 0` on error) |
| **`fork`** | `57` | — | — | — | `0` in child process; child PID in parent |
| **`execve`** | `59` | `const char *filename` | `char *const argv[]` | `char *const envp[]` | Does not return on success |
| **`exit`** | `60` | `int status` | — | — | Terminates process immediately (never returns) |
| **`wait4`** | `61` | `pid_t pid` (`-1` = any child) | `int *wstatus` | `int options` (`0`) | Reaped child PID |

*(Note: Always invoke `sys_exit` (`rax = 60`) at the end of a standalone assembly program. Without it, the CPU continues executing whatever bytes sit after your last instruction in memory, crashing with `SIGSEGV`.)*

---

## 7. Control Flow & CPU Flags (`rflags`)

By default, the CPU fetches and executes instructions sequentially in memory. **Control flow** instructions alter `rip` to implement `if`/`else` branches, `while`/`for` loops, and function calls.

### How Comparisons Set Flags
Arithmetic and comparison instructions update individual status bits inside the **`rflags`** register:
* **Zero Flag (`ZF`):** Set to `1` if the result of an operation was zero.
* **Sign Flag (`SF`):** Set to `1` if the result was negative (most significant bit is `1`).
* **Carry Flag (`CF`):** Set to `1` if an **unsigned** operation overflowed or borrowed.
* **Overflow Flag (`OF`):** Set to `1` if a **signed** two's-complement operation overflowed.

Two instructions exist purely to set flags without modifying their operands:
* **`cmp a, b`:** Computes `a - b`, updates `ZF`, `SF`, `CF`, and `OF`, and discards the difference.
* **`test a, b`:** Computes bitwise `a & b`, updates `ZF` and `SF`, and discards the result. `test rax, rax` is the standard way to check whether `rax == 0`.

### Conditional Jump Instructions
Conditional jumps inspect `rflags` and jump to a target label if the condition holds; otherwise, execution falls through to the next instruction. Choose **unsigned** vs. **signed** mnemonics carefully:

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

---

## 8. Byte Ordering (Endianness)

**Endianness** defines the order in which multi-byte integers (16-bit, 32-bit, or 64-bit values) are laid out across sequential 1-byte memory addresses:

* **Little-Endian (x86-64 Host Byte Order):** The **least significant byte (LSB)** is stored at the lowest memory address, and the most significant byte (MSB) is stored at the highest address. For example, the 32-bit integer `0x12345678` is stored in four consecutive memory bytes as `78 56 34 12`.
* **Big-Endian (Network Byte Order):** The **most significant byte (MSB)** is stored at the lowest memory address (`12 34 56 78`), matching human left-to-right reading order. All standard TCP/IP headers (such as IPv4 addresses and TCP port numbers) require big-endian encoding.

### Why Little-Endian?
* **ALU Arithmetic:** Multi-byte addition and carries naturally start at the least significant byte and propagate upward.
* **Pointer Casting:** A value's address is always the address of its lowest byte. Reading a 4-byte `int` as a 1-byte `char` or 2-byte `short` uses the **exact same memory address**—you just read fewer bytes. (Big-endian requires offsetting the pointer.)

### Multi-Byte Size Examples
Single bytes have no byte order; endianness only applies to values 2 bytes or wider. Zero-padding a value to a wider size places the `00` bytes at the **higher addresses** in little-endian:

| Size | Hex Value | Big-Endian Bytes | Little-Endian Bytes (x86) |
| :--- | :--- | :--- | :--- |
| **8-bit (1 byte)** | `0x41` | `41` | `41` |
| **16-bit (2 bytes)** | `0x1234` | `12 34` | `34 12` |
| **32-bit (4 bytes)** | `0x44434241` | `44 43 42 41` | `41 42 43 44` |
| **64-bit (8 bytes)** | `0x0000000044434241` | `00 00 00 00 44 43 42 41` | `41 42 43 44 00 00 00 00` |

### Memory Order vs. Register Values
Endianness only exists **in memory** (hex dumps, debuggers, raw buffers, exploits). Pushing a register and popping it back preserves the value automatically. The main trap is translating between raw memory order and hex register printouts:

```text
Memory ([rdi+0] .. [rdi+7]):  41 42 43 44 45 46 47 48
After `mov rax, [rdi]`:       rax = 0x4847464544434241
```

The bytes never moved—the CPU simply treats `[rdi+0]` (`0x41`) as the least significant byte of `rax`, which prints on the far right in hex.

### x86 Data Size Terminology
Disassembly and assembler directives use fixed names for operand widths:

| Name | Bits | Bytes | `rax` Sub-Register | Memory Directive |
| :--- | :--- | :--- | :--- | :--- |
| **byte** | 8 | 1 | `al` | `BYTE PTR [rdi]` |
| **word** (`short`) | 16 | 2 | `ax` | `WORD PTR [rdi]` |
| **dword** (doubleword) | 32 | 4 | `eax` | `DWORD PTR [rdi]` |
| **qword** (quadword) | 64 | 8 | `rax` | `QWORD PTR [rdi]` |

> **The "Word" Collision:** In x86 assembly, a `WORD` is **always 16 bits** (a legacy holdover from the 16-bit 8086). In general computer architecture, a **machine word** means the CPU's native register width (64 bits on x86-64).

### Constructing Null-Terminated Strings on the Stack
Because x86-64 registers are little-endian, loading an immediate hex constant into a register and pushing it onto the stack writes the lowest byte of the constant to `[rsp]` first. To place the 8-byte string `"/flag\0\0\0"` on the stack, reverse its ASCII bytes in the immediate literal:

```asm
mov rax, 0x00000067616c662f   # Bytes in reverse order: '\0','\0','\0','g','a','l','f','/'
push rax                      # Memory at [rsp] now contains: 2f 66 6c 61 67 00 00 00 ("/flag\0")
mov rdi, rsp                  # rdi now points to a valid C-style null-terminated string
```

### Reconstructing Structs from Disassembly
Compiled code does not have to check struct fields in memory order. When reversing a struct check (e.g., `mov ax, [rdi+12]` followed by `mov rax, [rdi+0]`), always:
1. Convert each compared immediate from register hex to little-endian memory bytes.
2. Place those bytes at the exact `[base + offset]` used in the load instruction, rather than concatenating in the order the instructions appear.
---

## 9. Extended Data Movement & String Primitives

Beyond basic `mov` and `add`, x86-64 includes specialized instructions that eliminate branches and accelerate memory operations:

* **Zero Extension (`movzx`):** Copies a smaller unsigned integer into a wider register and fills upper bits with `0` (for example, `movzx eax, BYTE PTR [rdi]` loads an unsigned `uint8_t` into 64-bit `rax`).
* **Sign Extension (`movsx` / `movsxd`):** Copies a smaller signed two's-complement integer into a wider register and replicates its sign bit across all upper bits so negative values stay negative (for example, `movsx rax, BYTE PTR [rdi]` turns `-1` (`0xff`) into `0xffffffffffffffff`).
* **Conditional Move (`cmovcc`):** Copies a register only if a flag condition holds (such as `cmovg rax, rbx`). Because `cmov` avoids jumping, it prevents CPU branch-misprediction stalls on unpredictable data.
* **Hardware String Primitives (`rep movsb` / `rep stosb`):**
  * `rep movsb` copies `rcx` bytes from `[rsi]` to `[rdi]`, advancing both pointers automatically.
  * `rep stosb` fills `rcx` bytes starting at `[rdi]` with the byte value in `al` (hardware `memset`).
  *(Ensure the Direction Flag is cleared with `cld` beforehand so pointers increment upward.)*

---

## 10. Subroutines & System V AMD64 Calling Convention

To allow compiled C code, libraries, and assembly routines to interoperate cleanly, Linux on x86-64 enforces the **System V AMD64 ABI** calling convention:

### How `call` and `ret` Work
* **`call target`:** Pushes the address of the next instruction (`rip`) onto the stack (`sub rsp, 8; mov [rsp], next_rip`) and jumps to `target`.
* **`ret`:** Pops the saved return address from `[rsp]` back into `rip` (`mov rip, [rsp]; add rsp, 8`), resuming execution in the caller.

### Register Ownership & Stack Alignment Rules
* **Argument Passing:** The first six integer or pointer arguments are passed in **`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`**. Additional arguments are pushed onto the stack right-to-left.
* **Return Value:** Returned in **`rax`** (and `rdx` for 128-bit values).
* **Caller-Saved (Volatile) Registers:** `rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, `r10`, `r11`. A called function may freely overwrite these without restoring them. If the caller still needs any of their values after a `call`, the caller must `push` them before `call` and `pop` them afterward.
* **Callee-Saved (Non-Volatile) Registers:** `rbx`, `rbp`, `rsp`, `r12`, `r13`, `r14`, `r15`. If a function modifies any of these registers, it **must** save their original values on the stack in its prologue and restore them in its epilogue before `ret`.
* **16-Byte Stack Alignment:** Immediately before executing a `call` instruction, `rsp` must be a multiple of 16 (`rsp % 16 == 0`). Because `call` pushes an 8-byte return address, `rsp % 16 == 8` upon entry to the callee. Pushing `rbp` (8 bytes) in the function prologue restores 16-byte alignment (`rsp % 16 == 0`).

### Standard Stack Frame Prologue & Epilogue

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

## 11. Text Encoding & Integer Serialization (`atoi` / `itoa`)

Computers store text as integer byte codes defined by **ASCII**:
* Decimal digits `'0'` through `'9'` occupy contiguous byte values **`0x30` (48)** through **`0x39` (57)**.
* Subtracting `'0'` (`0x30`) from an ASCII digit yields its numeric integer value (`0`–`9`); adding `'0'` converts a numeric digit (`0`–`9`) back into its printable ASCII character.
* Uppercase letters `'A'`–`'Z'` (`0x41`–`0x5a`) and lowercase letters `'a'`–`'z'` (`0x61`–`0x7a`) differ by a single bit (`0x20`, bit 5).

### Complete `atoi` & `itoa` Assembly Implementation

```asm
.intel_syntax noprefix
.global _start

.section .text

# ---------------------------------------------------------------------------
# atoi: Parses an unsigned decimal ASCII string pointed to by rdi.
#       Stops at the first non-digit byte and returns the integer in rax.
# ---------------------------------------------------------------------------
atoi:
    xor rax, rax                # Initialize accumulated result = 0
    xor rcx, rcx                # Clear rcx so upper bytes stay 0 when loading cl
.atoi_loop:
    mov cl, BYTE PTR [rdi]      # Read next ASCII character
    cmp cl, '0'                 # If char < '0' (0x30), end of number
    jb .atoi_done
    cmp cl, '9'                 # If char > '9' (0x39), end of number
    ja .atoi_done

    sub cl, '0'                 # Convert ASCII digit ('0'-'9') to integer (0-9)
    imul rax, rax, 10           # Shift existing digits left in base 10: result *= 10
    add rax, rcx                # Add new digit: result += digit
    inc rdi                     # Advance pointer to next byte in string
    jmp .atoi_loop
.atoi_done:
    ret

# ---------------------------------------------------------------------------
# itoa: Formats unsigned 64-bit integer in rdi as a null-terminated decimal
#       ASCII string written to buffer in rsi. Returns byte length in rax.
# ---------------------------------------------------------------------------
itoa:
    push rbx                    # Preserve callee-saved rbx
    mov rax, rdi                # Move dividend into rax for div instruction
    mov rbx, 10                 # Base-10 divisor
    xor rcx, rcx                # Digit counter = 0

.itoa_extract:
    xor rdx, rdx                # Clear upper 64 bits of rdx:rax before unsigned div
    div rbx                     # rax = rax / 10 (quotient), rdx = rax % 10 (remainder)
    add dl, '0'                 # Convert remainder (0-9) to ASCII character ('0'-'9')
    push rdx                    # Push character onto stack (extracts least-significant first)
    inc rcx                     # Increment digit count
    test rax, rax               # Check if quotient has reached 0
    jnz .itoa_extract           # Repeat until all digits are extracted

    mov rax, rcx                # Save total character count as return value
.itoa_write:
    pop rdx                     # Pop digits in reverse (most-significant first) order
    mov BYTE PTR [rsi], dl      # Write ASCII character into output buffer
    inc rsi                     # Advance output buffer pointer
    loop .itoa_write            # Decrement rcx and repeat while rcx != 0

    mov BYTE PTR [rsi], 0       # Append null terminator ('\0')
    pop rbx                     # Restore callee-saved rbx
    ret

_start:
    # Reserve 32 bytes on the stack to test atoi and itoa
    sub rsp, 32
    mov DWORD PTR [rsp], 0x37333331   # Store "1337" in little-endian ('7','3','3','1')
    mov BYTE PTR [rsp+4], 0           # Null-terminate input string

    mov rdi, rsp
    call atoi                         # Parse "1337" -> rax = 1337

    mov rdi, rax
    lea rsi, [rsp+8]
    call itoa                         # Format 1337 -> "1337\0" at [rsp+8], rax = 4

    # Write formatted string to stdout (fd = 1)
    mov rdx, rax                      # Byte count returned by itoa
    lea rsi, [rsp+8]                  # Pointer to formatted ASCII buffer
    mov rdi, 1                        # stdout file descriptor
    mov rax, 1                        # SYS_write (1)
    syscall

    # Terminate process cleanly with status code 0
    xor rdi, rdi
    mov rax, 60                       # SYS_exit (60)
    syscall
```

---

## 12. Signals, Process Lifecycle & GDB Debugging

### Asynchronous Signals & Process Lifecycle
* **Signals:** Software interrupts delivered by the kernel to notify a process of events (such as `SIGSEGV` on invalid memory access, `SIGINT` on `Ctrl+C`, or `SIGCHLD` when a child process exits). Handlers registered via `rt_sigaction` receive a `ucontext` snapshot of all CPU registers and return via `rt_sigreturn` (`rax = 15`).
* **`fork()` and Copy-on-Write (CoW):** Calling `fork()` (`rax = 57`) clones the calling process. Rather than copying all physical RAM immediately, the kernel shares the parent's page tables marked read-only and duplicates an individual 4 KiB page only when either process writes to it.
* **Zombie Processes & Reaping:** When a child process calls `exit()`, the kernel frees its memory but retains its exit status entry in the process table until the parent calls `wait4()` (`rax = 61`). An un-reaped terminated child remains a **zombie (`Z`)** process.

### Building & Debugging Assembly with GDB
Assemble and link raw x86-64 assembly without C runtime startup files (`crt1.o`) using `gcc`:

```bash
gcc -g -nostdlib -static -masm=intel program.s -o program
```

Inside **GDB**, use machine-level commands to single-step instructions and inspect registers and memory:

| GDB Command | Action |
| :--- | :--- |
| `starti` | Starts the program and pauses on the very first instruction (`_start`). |
| `layout asm` / `layout regs` | Opens a split terminal UI displaying live assembly disassembly and register values. |
| `si` / `ni` | **Step Instruction** (steps into `call`) / **Next Instruction** (steps over `call`). |
| `b *0x401000` / `b *label` | Sets a hardware execution breakpoint at a specific memory address or label. |
| `info registers` (`i r`) | Prints the current hexadecimal values of all general-purpose registers and `rflags`. |
| `x/8gx $rsp` | Examines **8** **g**iant words (8 bytes each) in he**x** starting at `$rsp`. |
| `x/32bx $rsi` | Examines **32** individual **b**ytes in he**x** starting at `$rsi`. |
| `x/s $rdi` | Prints a null-terminated ASCII **s**tring stored at the address in `$rdi`. |

---

## 13. POSIX Sockets & Multi-Process HTTP Server

Network communication on Linux uses the **BSD/POSIX socket API**, exposing TCP/IP connections as standard file descriptors that work with `read`, `write`, and `close`.

### Server Socket Lifecycle
1. **`socket(AF_INET=2, SOCK_STREAM=1, 0)` (`rax = 41`):** Allocates a kernel TCP/IPv4 socket and returns its file descriptor (`server_fd`).
2. **`bind(server_fd, &sockaddr_in, 16)` (`rax = 49`):** Associates the socket with a local IPv4 address and TCP port described by a 16-byte `sockaddr_in` structure:
   * Bytes `0..1`: `sin_family` = `0x0002` (`AF_INET`, little-endian)
   * Bytes `2..3`: `sin_port` = `0x5000` (Port `80` in **big-endian network byte order**, since `80` = `0x0050`)
   * Bytes `4..7`: `sin_addr` = `0x00000000` (`0.0.0.0` / `INADDR_ANY`, bind all interfaces)
   * Bytes `8..15`: `sin_zero` = `0` (8 bytes of zero padding)
3. **`listen(server_fd, backlog)` (`rax = 50`):** Marks the socket as passive so the kernel queues incoming TCP handshake connections.
4. **`accept(server_fd, NULL, NULL)` (`rax = 43`):** Blocks until a client connects, completes the TCP three-way handshake, and returns a new **`client_fd`** dedicated to that specific connection.
5. **`fork()` (`rax = 57`):** Spawns a child process to parse and serve the client's HTTP request concurrently while the parent closes its copy of `client_fd` and loops back to `accept` the next client.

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
    mov rdi, 2
    mov rsi, 1
    xor rdx, rdx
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
    mov rdi, r12
    mov rsi, rsp
    mov rdx, 16
    mov rax, 49                     # SYS_bind
    syscall
    add rsp, 16                     # Reclaim sockaddr_in stack space

    # 4. Mark socket as passive listener: listen(server_fd, backlog=0)
    mov rdi, r12
    xor rsi, rsi
    mov rax, 50                     # SYS_listen
    syscall

accept_loop:
    # 5. Block until an incoming client connects: accept(server_fd, NULL, NULL)
    mov rdi, r12
    xor rsi, rsi
    xor rdx, rdx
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
    mov rdi, r13
    mov rsi, r14
    mov rdx, 1024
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
    mov rsi, 0x41
    mov rdx, 0x1ff
    mov rax, 2                      # SYS_open
    syscall
    mov r10, rax                    # r10 = target file_fd

    # Write POST payload bytes to disk
    mov rdi, r10
    mov rsi, r8
    mov rdx, r9
    mov rax, 1                      # SYS_write
    syscall

    # Close destination file
    mov rdi, r10
    mov rax, 3                      # SYS_close
    syscall

    # Send HTTP 200 OK response header to client
    mov rdi, r13
    lea rsi, [rip + http_ok]
    mov rdx, http_ok_len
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
    xor rsi, rsi
    xor rdx, rdx
    mov rax, 2                      # SYS_open
    syscall
    mov r10, rax                    # r10 = opened file_fd

    # Read file contents into file_buf
    mov rdi, r10
    mov rsi, r15
    mov rdx, 1024
    xor rax, rax                    # SYS_read (0)
    syscall
    mov r9, rax                     # r9 = number of file bytes read

    # Close requested file
    mov rdi, r10
    mov rax, 3                      # SYS_close
    syscall

    # Send HTTP 200 OK response header to client
    mov rdi, r13
    lea rsi, [rip + http_ok]
    mov rdx, http_ok_len
    mov rax, 1                      # SYS_write
    syscall

    # Send file contents back to client: write(client_fd, file_buf, bytes_read)
    mov rdi, r13
    mov rsi, r15
    mov rdx, r9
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
