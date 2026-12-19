# x86-64 Architecture & Linux Systems Programming Reference

---

## 1. CPU Registers & Data Representation

A **CPU register** is a tiny, ultra-fast storage location built directly inside the processor chip. Unlike RAM (which takes dozens to hundreds of clock cycles to access), registers operate at processor speed—virtually all arithmetic, logic, and address calculations happen here.

x86-64 provides **16 general-purpose 64-bit registers**, plus `rip` (next instruction address) and `rflags` (status bits from comparisons and arithmetic).

### Register Names & Roles

| Register | Stands&nbsp;For | General Role | Syscall Role |
| :--- | :--- | :--- | :--- |
| **`rax`** | **R**egister&nbsp;**A**ccumulator | Primary workspace for math and logic; holds a function's **return value** and acts as the lower 64 bits (and quotient) in `mul`/`div` (**caller-saved**). | Tells the kernel **which syscall to run** (`0`=`read`, `1`=`write`, `60`=`exit`), then holds the **result** (bytes transferred, new `fd`, or negative error code). |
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
| **`rip`** | **R**egister&nbsp;**I**nstruction&nbsp;**P**ointer | Points to the **next machine instruction** to execute; also used as a base for `rip`-relative addressing so PIE binaries can find globals under ASLR. | **Saved into `rcx`** when entering kernel mode, then restored by `sysret` so execution resumes right after `syscall`. |
| **`rflags`** | **R**egister&nbsp;**Flags** | Stores individual **status bits** (`ZF`, `SF`, `CF`, `OF`) updated by `cmp`, `test`, and arithmetic so conditional jumps (`je`, `jg`, `jb`) know whether to branch. | **Saved into `r11`** when entering kernel mode, then restored by `sysret` on return. |

**Caller-saved vs. Callee-saved:**
* **Caller-saved (`rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`–`r11`):** A called function can freely overwrite these. If you need a value after `call`, `push` it before and `pop` it after.
* **Callee-saved (`rbx`, `rbp`, `rsp`, `r12`–`r15`):** A called function must restore these before `ret`—safe for values you want to keep across calls. *(See Section 10 for full ABI rules.)*

**Sub-register suffix letters:** `d` = Doubleword (32-bit), `w` = Word (16-bit), `b` = Byte (8-bit), `h` = High byte (bits 8–15), `l` = Low byte (bits 0–7).

**Why the `x` in `rax`/`rbx`/`rcx`/`rdx`?** Legacy 16-bit suffix (*eXtended*) from the 8086, meaning the combined **H**igh + **L**ow 8-bit pair. The leading letter stays the same (**A**ccumulator, **B**ase, **C**ounter, **D**ata): `ah`/`al` = `ax`, `bh`/`bl` = `bx`, `ch`/`cl` = `cx`, `dh`/`dl` = `dx`.

### Sub-Register Bit Slicing
For backward compatibility with 32-bit, 16-bit, and 8-bit code, you can read or write smaller portions ("slices") of any 64-bit register directly:

```mermaid
flowchart LR
    subgraph RAX ["rax (64-bit QWORD: bits 63..0)"]
        direction LR
        U32["Upper 32 bits<br/>(bits 63..32)<br/><i>Zeroed on 32-bit write</i>"]
        subgraph EAX ["eax (32-bit DWORD: bits 31..0)"]
            direction LR
            U16["Bits 31..16"]
            subgraph AX ["ax (16-bit WORD: bits 15..0)"]
                direction LR
                AH["ah<br/>(bits 15..8)"]
                AL["al<br/>(bits 7..0)"]
            end
        end
    end

    style RAX fill:#1e293b,stroke:#64748b,color:#f8fafc
    style U32 fill:#334155,stroke:#94a3b8,color:#e2e8f0
    style EAX fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    style U16 fill:#2563eb,stroke:#93c5fd,color:#ffffff
    style AX fill:#047857,stroke:#34d399,color:#ffffff
    style AH fill:#d97706,stroke:#fbbf24,color:#ffffff
    style AL fill:#b91c1c,stroke:#f87171,color:#ffffff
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
* **Writing to a 32-bit register** (e.g., `mov eax, 1` or `xor eax, eax`) **automatically clears the upper 32 bits** of the 64-bit register to `0`. This is why `xor eax, eax` is the idiomatic, shortest way to zero out all 64 bits of `rax`.
* **Writing to a 16-bit or 8-bit register** (e.g., `mov ax, 1` or `mov al, 1`) **leaves the upper 48 or 56 bits untouched**.

---

## 2. Virtual Memory, Paging & ELF Linking

Linux programs never access physical RAM directly. The kernel and the CPU's **Memory Management Unit (MMU)** give every process its own isolated **virtual address space**, where each address refers to **1 byte**.

### How Virtual Memory Works
* **Address Range & NULL Guard:** On x86-64 Linux, user space spans `0x0000000000000000` through `0x00007fffffffffff` (~127 TiB). Addresses below `0x10000` stay unmapped so `NULL` pointer dereferences crash immediately.
* **Pages & Page Tables:** Virtual memory is divided into fixed **4 KiB (4,096-byte) pages**. Multi-level **page tables** map each virtual page to a physical RAM frame (or mark it unmapped).
* **Hardware Permissions:** Every page enforces **Read (`R`)**, **Write (`W`)**, and **Execute (`X`)** permissions. Violating them (or touching an unmapped address) triggers a hardware page fault and terminates the process with `SIGSEGV`.
* **Dynamic Regions:** Beyond the initial ELF segments, `mmap` and `malloc` map additional regions at runtime.

### Process Memory Segments & ELF Sections
When the kernel loads an **ELF (Executable and Linkable Format)** binary, it maps distinct sections with specific permissions:

```mermaid
flowchart TB
    HI["High Addresses (0x00007fffffffffff)"]
    STACK["Stack (RW-)<br/>Call frames & locals — grows DOWN ↓"]
    GAP["Unmapped Space / mmap() regions"]
    HEAP["Heap (RW-)<br/>malloc / brk — grows UP ↑"]
    BSS[".bss (RW-)<br/>Uninitialized globals (zero-filled)"]
    DATA[".data (RW-)<br/>Initialized globals"]
    RODATA[".rodata (R--)<br/>String literals & constants"]
    TEXT[".text (R-X)<br/>Executable machine code"]
    NULL["Unmapped NULL Guard (< 0x10000)"]

    HI --- STACK
    STACK --> GAP
    HEAP --> GAP
    HEAP --- BSS
    BSS --- DATA
    DATA --- RODATA
    RODATA --- TEXT
    TEXT --- NULL

    style HI fill:#0f172a,stroke:#475569,color:#cbd5e1
    style STACK fill:#b91c1c,stroke:#f87171,color:#ffffff
    style GAP fill:#1e293b,stroke:#64748b,stroke-dasharray: 5 5,color:#94a3b8
    style HEAP fill:#d97706,stroke:#fbbf24,color:#ffffff
    style BSS fill:#047857,stroke:#34d399,color:#ffffff
    style DATA fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    style RODATA fill:#6d28d9,stroke:#a78bfa,color:#ffffff
    style TEXT fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    style NULL fill:#334155,stroke:#64748b,color:#cbd5e1
```

| Segment / Section | Permissions | Contents & Purpose |
| :--- | :--- | :--- |
| **`.text`** | `R-X` | Compiled machine instructions. Read-only and executable so code cannot overwrite itself. |
| **`.rodata`** | `R--` | Read-only data such as string literals (`"Hello, world\0"`) and constant lookup tables. |
| **`.data`** | `RW-` | Initialized global and static variables known at compile time. |
| **`.bss`** | `RW-` | Uninitialized global and static variables (zero bytes on disk; zero-filled by the kernel at startup). |
| **Heap** | `RW-` | Dynamic runtime memory (`malloc`, `brk`, `mmap`), growing upward toward higher addresses. |
| **Stack** | `RW-` | Per-thread call frames, return addresses, and local variables, growing downward toward lower addresses. |

### Addressing Modes, Address Calculation & `lea`
In Intel syntax, square brackets `[...]` **dereference** a memory address (like `*ptr` in C). Without brackets, the operand is the register value or constant itself.

* **Scaled-Index Addressing:** Hardware computes array or struct offsets in one instruction using `[base + index * scale + displacement]`, where `scale` must be `1`, `2`, `4`, or `8`:
  ```asm
  mov rax, 0
  mov rbx, [rsp + rax*8]     # qword at rsp
  inc rax
  mov rcx, [rsp + rax*8]     # next qword (rsp + 8)
  ```
* **`mov` vs. `lea` (Load Effective Address):**
  * `mov rax, [rbx + rcx*8 + 16]` computes the address and **loads 8 bytes from memory** into `rax`.
  * `lea rax, [rbx + rcx*8 + 16]` computes the exact same address and stores the **address itself** in `rax` without touching memory (like `&arr[i]` in C). Compilers also use it as a fast arithmetic instruction, and it's handy for inspecting a computed address before dereferencing:
    ```asm
    mov rax, 1
    pop rcx
    lea rbx, [rsp + rax*8 + 5]
    mov rbx, [rbx]
    ```
* **`rip`-Relative Addressing:** `rip` always points to the **next** instruction. Position-Independent Executables (PIE) locate globals and embedded data relative to `rip` so the kernel can randomize the base address (ASLR) without patching code:
  ```asm
  lea rax, [rip]             # address of next instruction
  lea rax, [rip + 8]         # address of next instruction + 8
  mov rax, [rip]             # load 8 bytes starting at next instruction
  ```

### Transfer Sizes (Partials & Pointer Qualifiers)
* **Partial Registers:** The register's width sets the transfer size. An 8-byte write at `0x133337` writes to `0x133337`..`0x13333e`:
  ```asm
  mov rax, 0x12345
  mov rbx, [rax]             # load 8 bytes
  mov rax, 0x133337
  mov [rax], ebx             # store lower 4 bytes (leaves rbx untouched)
  mov bh, [rax]              # load 1 byte into bh
  ```
* **Immediate Writes:** Writing a constant directly to memory requires an explicit size qualifier (zero-padded to fit):
  * `BYTE PTR [addr]` (1 byte / 8 bits)
  * `WORD PTR [addr]` (2 bytes / 16 bits)
  * `DWORD PTR [addr]` (4 bytes / 32 bits) — e.g., `mov DWORD PTR [rax], 0x1337`
  * `QWORD PTR [addr]` (8 bytes / 64 bits)
  * *NASM note:* Omit `PTR` (e.g., `mov DWORD [rax], 0x1337`).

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

### Stale Stack Data (Old Callee Frames)
When a function returns, `ret` only pops the return address and increments `rsp`—**it does not erase the memory** that the callee used for its local variables. That old stack frame still sits at **lower addresses** (negative offsets from your current `rsp`, to the left on the number line) until another `call`, `push`, or stack write overwrites it.

* **Loading a stale value (`mov`):** Reads the 8-byte value stored at that negative offset into a register:
  ```asm
  call rdi                         # Callee writes data to its stack frame and returns
  mov rax, QWORD PTR [rsp - 0x40]  # Load 8 stale bytes from the old frame as a value
  ```
* **Passing a stale buffer address (`lea`):** Syscalls like `write` need the **memory address** of the first byte in `rsi`, not the bytes themselves—use `lea` instead of `mov`:
  ```asm
  call rdi                         # Callee writes a buffer into its frame and returns
  lea rsi, [rsp - 0x40]            # Compute address of the stale buffer (no memory read)
  mov rdi, 1                       # stdout
  mov rdx, 64                      # byte length
  mov rax, 1                       # SYS_write
  syscall
  ```
* **Don't clobber it first:** Any `push` or `call` you execute *before* reading the stale data will move `rsp` left and overwrite the old frame.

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

## 4. Number Bases, Bitwise Operations & Integer Arithmetic

At the hardware level, all integers, characters, addresses, and flags are binary bit patterns.

### Number Bases: Binary, Hexadecimal & Decimal
* **Binary (Base 2, `0b`):** Digits `0`–`1`; place values are powers of 2 (`1, 2, 4, 8, 16, 32, 64, 128...`).
* **Hexadecimal (Base 16, `0x`):** Digits `0`–`9` and `A`–`F` (`10`–`15`); place values are powers of 16 (`1, 16, 256, 4096...`). Each hex digit maps cleanly to **4 binary bits (1 nibble)**, so 2 hex digits = 1 byte.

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
* **Binary ↔ Hex:** Group binary into 4-bit chunks from the right and swap each chunk with its hex digit (e.g., `1101 0110` → `D` `6` → `0xD6`). Going hex → binary is the exact reverse.
* **Binary or Hex → Decimal:** Multiply each digit by its place value and sum:
  * `0b10110` = $16 + 0 + 4 + 2 + 0 = 22$
  * `0x2F` = $(2 \times 16) + 15 = 47$
* **Decimal → Binary or Hex (Repeated Division):** Divide repeatedly by the target base (`2` or `16`), record the **remainders**, and read them **bottom-to-top**:
  ```text
  Decimal 214 -> Hex:
    214 / 16 = 13 remainder 6
     13 / 16 =  0 remainder 13 (D)
  Read bottom-to-top -> 0xD6
  ```

### Binary & Hex Arithmetic by Hand
Addition and subtraction work identically to base-10, except you **carry/borrow the base** (`2` in binary, `16` in hex):

* **Binary Addition:** `0+0=0`, `0+1=1`, `1+1=10` (write `0`, carry `1`), `1+1+1=11` (write `1`, carry `1`).
* **Hex Addition:** Add digits in decimal; if the sum $\ge 16$, subtract `16` and carry `1` to the next column:
  ```text
      1  (carry)
    0x2B     (B = 11)
  + 0x18     (11 + 8 = 19 -> 19 - 16 = 3, carry 1)
  ------
    0x43     (2 + 1 + 1 = 4)
  ```
* **Hex Subtraction:** If the top digit is smaller, borrow `1` from the left column—which adds **`16`** to the current column:
  ```text
    0x43     (borrow 1 from 4 -> 3; 3 + 16 = 19)
  - 0x18     (19 - 8 = 11 = B; 3 - 1 = 2)
  ------
    0x2B
  ```

### Signed vs. Unsigned & Two's Complement (By Hand)
Hardware doesn't tag a register as "signed" or "unsigned"—the **exact same bit pattern** is interpreted differently depending on the instruction (e.g., `jb` vs. `jl`, `div` vs. `idiv`). Negative integers use **Two's Complement**, where the **most significant bit (MSB)** is the sign bit (`0` = positive, `1` = negative) with weight $-2^{N-1}$:

* **8-bit range:** Unsigned `0` to `255` (`0x00`–`0xFF`) | Signed `-128` to `+127` (`0x80`–`0x7F`).
* **Negate a number (Positive ↔ Negative) by hand — "Flip & Add 1":**
  1. Write the positive number in binary (padded to the bit width, e.g., 8 bits).
  2. **Invert all bits** (`0` ↔ `1`, one's complement).
  3. **Add `1`**.
  ```text
  Find -5 in 8-bit two's complement:
    +5        = 0000 0101  (0x05)
    Flip bits = 1111 1010  (0xFA)
    Add 1     = 1111 1011  (0xFB = -5 signed, or 251 unsigned)
  ```
* **Fast Signed ↔ Unsigned Conversion (for $N$-bit values):**
  * If MSB is `0`, signed and unsigned are **identical**.
  * If MSB is `1`: $\text{signed} = \text{unsigned} - 2^N$ and $\text{unsigned} = \text{signed} + 2^N$.
  * Example (8-bit, $2^8 = 256$): `0xFF` = `255` unsigned → $255 - 256 = -1$ signed. `0x80` = `128` unsigned → $128 - 256 = -128$ signed.

### Common Bit Tricks & Idioms

| Goal | Instruction | How It Works |
| :--- | :--- | :--- |
| **Zero a register** | `xor eax, eax` | Anything XORed with itself is `0` (and 32-bit write clears upper 32 bits). |
| **Even or odd** | `and rax, 1` or `test al, 1` | Checks bit 0 (LSB): `0` = even (`jz`), `1` = odd (`jnz`). `test` checks without modifying the register. |
| **Mask bits** | `and rax, 0xff` | Keeps only bits where the mask has `1`s (here, lowest 8 bits `0x00`–`0xff`) and clears the rest to `0`. |
| **Set specific bits** | `or al, 0x20` | Forces bit 5 to `1` while leaving all other bits unchanged. |
| **Clear specific bits** | `and al, 0xdf` | `0xdf` = `11011111`; clears bit 5 to `0` while keeping all other bits intact. |
| **Lowercase ASCII letter** | `or al, 0x20` | Sets bit 5 (`'A'` `0x41` → `'a'` `0x61`). Safe on letters `'A'`–`'Z'` (already-lowercase stays lowercase). |
| **Uppercase ASCII letter** | `and al, 0xdf` | Clears bit 5 (`'a'` `0x61` → `'A'` `0x41`). Safe on letters `'a'`–`'z'` (already-uppercase stays uppercase). |
| **Swap ASCII case** | `xor al, 0x20` | Flips bit 5 (`'A'` ↔ `'a'`). Only apply to alphabetic characters (check `'A'`–`'Z'` / `'a'`–`'z'` first). |
| **Double a number** | `shl rax, 1` | Shifts bits left by 1 (fast multiply by $2^1$; `shl rax, n` multiplies by $2^n$). |
| **Halve a number (unsigned)** | `shr rax, 1` | Logical right shift fills top bit with `0` (unsigned divide by $2^1$; `shr rax, n` divides by $2^n$). |
| **Halve a number (signed)** | `sar rax, 1` | Arithmetic right shift copies the sign bit into vacated upper bits (signed divide by $2^n$). |

### Reversing Calculations
When reverse-engineering a binary that transforms your input before a `cmp`, **work backward from the final target value** and apply the inverse of each instruction in reverse order:

* **`add` ↔ `sub`:** If the binary does `add rax, 0x10` then `cmp rax, 0x50`, reverse it with `0x50 - 0x10 = 0x40`.
* **`xor` is its own inverse:** `(x ^ key) ^ key == x`. If the binary does:
  ```asm
  xor BYTE PTR [rax], 0x2a
  cmp BYTE PTR [rax], 0x4b
  ```
  reverse it by XORing the target with the same key: `0x4b ^ 0x2a = 0x61` (`'a'`).
* **`shl` ↔ `shr`:** Shifting left by `n` is undone by shifting right by `n` (assuming no high bits were shifted off and lost).
* **Order matters:** Undo the *last* transformation first (e.g., for `(x + 5) ^ 0x2a == target`, undo `^ 0x2a` first, then `- 5`).

### Integer Division (`div` and `idiv`)
x86-64 integer division uses fixed registers and expects a **128-bit dividend** formed by `rdx:rax` (`rdx` = upper 64 bits, `rax` = lower 64 bits):
1. Load the 64-bit dividend into `rax`.
2. Clear `rdx` (`xor rdx, rdx`) for unsigned `div`, or sign-extend `rax` into `rdx` (`cqo`) for signed `idiv`. **Forgetting this leaves garbage in `rdx`, causing wrong results or `SIGFPE`.**
3. Execute `div rbx` (or `idiv rbx`): **quotient** → `rax`, **remainder** → `rdx`.

---

## 5. Binary Inspection & Runtime Introspection

Before running or debugging a compiled binary, inspect its static layout on disk and its dynamic behavior at runtime:

| Tool | Inspection Type | What It Reveals |
| :--- | :--- | :--- |
| **`file binary`** | Static | File format (ELF 64-bit), target CPU (x86-64), linking mode (static vs. dynamic), and whether debug symbols are stripped. |
| **`strings binary`** | Static | Printable ASCII/UTF-8 character sequences embedded in `.rodata` or `.data`. |
| **`readelf -a binary`** | Static | ELF headers, section offsets, memory segment permissions, entry point address, and imported dynamic symbols. |
| **`objdump -d -M intel binary`** | Static | Disassembles executable machine code in `.text` into Intel-syntax assembly. |
| **`objdump -s -j .rodata binary`** | Static | Dumps the raw hex and ASCII contents of the `.rodata` section. |
| **`strace ./binary`** | Dynamic | Traces every **Linux system call** at runtime (names, arguments, return codes). |
| **`ltrace ./binary`** | Dynamic | Traces calls to shared **C library functions** (`printf`, `malloc`, `strcmp`) in dynamically linked binaries. |

### Finding Hardcoded Strings & Data in `.rodata`
Values being checked aren't always embedded directly in instructions as immediate operands—hardcoded strings (such as passwords or expected arguments) usually live in the binary's **`.rodata`** (read-only data) section instead. Three ways to extract them:

1. **GDB (`si` + `x`):** Step (`si`) to the comparison instruction and examine the register pointing to the string (e.g., `x/s $rsi` or `x/s $rdi`).
2. **`strings /path/to/binary`:** Lists all printable strings in the binary. Output can be noisy, but the target string will be in there.
3. **`objdump -s -j .rodata /path/to/binary`:** Dumps the raw hex + ASCII contents of `.rodata` directly without running the binary.

---

## 6. Linux System Calls & Ring Transitions

### What Is a System Call?
The CPU enforces two hardware privilege levels:
* **User Mode (Ring 3):** Where normal applications run—cannot directly touch disk, network, physical RAM, or other processes.
* **Kernel Mode (Ring 0):** Where the Linux kernel runs with full hardware access.

A **system call (syscall)** is the controlled interface allowing Ring 3 code to ask the Ring 0 kernel to perform a privileged operation (opening files, reading sockets, spawning processes, exiting).

### How `syscall` Works at the Hardware Level

```mermaid
flowchart LR
    subgraph RING3 ["User Mode (Ring 3)"]
        PREP["1. Load Registers<br/>rax = syscall #<br/>rdi, rsi, rdx, r10, r8, r9 = args"]
        RET["4. Resume User Code<br/>rax = return value / -errno"]
    end

    subgraph CPU ["CPU Hardware"]
        TRAP["2. syscall<br/>rcx ← rip<br/>r11 ← rflags<br/>Ring 3 → Ring 0"]
    end

    subgraph RING0 ["Kernel Mode (Ring 0)"]
        KERN["3. Linux Kernel<br/>Validates args & runs operation<br/>sysret (Ring 0 → Ring 3)"]
    end

    PREP --> TRAP --> KERN --> RET

    style RING3 fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    style PREP fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    style RET fill:#047857,stroke:#34d399,color:#ffffff
    style CPU fill:#78350f,stroke:#fbbf24,color:#ffffff
    style TRAP fill:#d97706,stroke:#fcd34d,color:#ffffff
    style RING0 fill:#7f1d1d,stroke:#f87171,color:#ffffff
    style KERN fill:#b91c1c,stroke:#fca5a5,color:#ffffff
```

*(Because `syscall` overwrites `rcx` and `r11` in hardware, Linux syscalls use `r10` instead of `rcx` for the 4th argument.)*

### File Descriptors
Opening a file, pipe, or socket returns a non-negative integer **file descriptor (`fd`)**. Every process starts with three open:
* **`0` (`stdin`):** Standard input
* **`1` (`stdout`):** Standard output
* **`2` (`stderr`):** Standard error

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

*(Always invoke `sys_exit` (`rax = 60`) at the end of a standalone assembly program; otherwise the CPU falls off into garbage memory and crashes with `SIGSEGV`.)*

---

## 7. Control Flow & CPU Flags (`rflags`)

By default, the CPU executes instructions sequentially. **Control flow** instructions alter `rip` to implement branches, loops, and function calls.

### How Comparisons Set Flags
Arithmetic and comparison instructions update status bits inside **`rflags`**:
* **Zero Flag (`ZF`):** `1` if the result was zero.
* **Sign Flag (`SF`):** `1` if the result was negative (MSB is `1`).
* **Carry Flag (`CF`):** `1` if an **unsigned** operation overflowed or borrowed.
* **Overflow Flag (`OF`):** `1` if a **signed** two's-complement operation overflowed.

Two instructions set flags without modifying their operands:
* **`cmp a, b`:** Computes `a - b`, updates `ZF`, `SF`, `CF`, `OF`, and discards the result.
* **`test a, b`:** Computes `a & b`, updates `ZF` and `SF`, and discards the result (`test rax, rax` checks `rax == 0`).

### Conditional Jump Instructions
Choose **unsigned** vs. **signed** mnemonics carefully:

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

**Endianness** defines the order in which multi-byte integers are laid out across sequential 1-byte memory addresses:

* **Little-Endian (x86-64 Host Byte Order):** **Least significant byte (LSB)** at the lowest address (`0x12345678` → `78 56 34 12`).
* **Big-Endian (Network Byte Order):** **Most significant byte (MSB)** at the lowest address (`0x12345678` → `12 34 56 78`). Required by TCP/IP headers (IPv4 addresses, TCP ports).

### Why Little-Endian?
* **ALU Arithmetic:** Multi-byte addition and carries naturally start at the lowest byte and propagate upward.
* **Pointer Casting:** Reading a 4-byte `int` as a 1-byte `char` or 2-byte `short` uses the **exact same memory address**—just fewer bytes.

### Multi-Byte Size Examples
Single bytes have no byte order. Zero-padding a value to a wider size places `00` bytes at the **higher addresses** in little-endian:

| Size | Hex Value | Big-Endian Bytes | Little-Endian Bytes (x86) |
| :--- | :--- | :--- | :--- |
| **8-bit (1 byte)** | `0x41` | `41` | `41` |
| **16-bit (2 bytes)** | `0x1234` | `12 34` | `34 12` |
| **32-bit (4 bytes)** | `0x44434241` | `44 43 42 41` | `41 42 43 44` |
| **64-bit (8 bytes)** | `0x0000000044434241` | `00 00 00 00 44 43 42 41` | `41 42 43 44 00 00 00 00` |

### Memory Order vs. Register Values
Endianness only exists **in memory** (hex dumps, debuggers, raw buffers). Pushing and popping a register preserves its value automatically. The main trap is translating between raw memory order and hex register printouts:

```text
Memory ([rdi+0] .. [rdi+7]):  41 42 43 44 45 46 47 48
After `mov rax, [rdi]`:       rax = 0x4847464544434241
```

The bytes never moved—the CPU simply treats `[rdi+0]` (`0x41`) as the least significant byte of `rax`, which prints on the far right in hex.

> **The "Word" Collision:** In x86 assembly, a `WORD` is **always 16 bits** (legacy 8086). In general computer architecture, a **machine word** means the CPU's native register width (64 bits on x86-64).

### Constructing Null-Terminated Strings on the Stack
Because x86-64 is little-endian, reverse ASCII bytes in an immediate literal before pushing it to the stack:

```asm
mov rax, 0x00000067616c662f   # Bytes in reverse order: '\0','\0','\0','g','a','l','f','/'
push rax                      # Memory at [rsp] now contains: 2f 66 6c 61 67 00 00 00 ("/flag\0")
mov rdi, rsp                  # rdi now points to a valid C-style null-terminated string
```

### Reconstructing Structs from Disassembly
Compiled code does not have to check struct fields in memory order. When reversing a struct check (e.g., `mov ax, [rdi+12]` followed by `mov rax, [rdi+0]`):
1. Convert each compared immediate from register hex to little-endian memory bytes.
2. Place those bytes at the exact `[base + offset]` used in the load instruction, not in instruction order.

---

## 9. Extended Data Movement & String Primitives

* **Zero Extension (`movzx`):** Copies a smaller unsigned integer into a wider register and fills upper bits with `0` (e.g., `movzx eax, BYTE PTR [rdi]`).
* **Sign Extension (`movsx` / `movsxd`):** Copies a smaller signed integer into a wider register and replicates its sign bit across upper bits (e.g., `movsx rax, BYTE PTR [rdi]` turns `-1` (`0xff`) into `0xffffffffffffffff`).
* **Conditional Move (`cmovcc`):** Copies a register only if a flag condition holds (e.g., `cmovg rax, rbx`), avoiding branch-misprediction stalls.
* **Hardware String Primitives (`rep movsb` / `rep stosb`):**
  * `rep movsb` copies `rcx` bytes from `[rsi]` to `[rdi]`, advancing both pointers.
  * `rep stosb` fills `rcx` bytes at `[rdi]` with `al` (hardware `memset`).
  *(Clear the Direction Flag with `cld` beforehand so pointers increment upward.)*

---

## 10. Subroutines & System V AMD64 Calling Convention

Linux on x86-64 enforces the **System V AMD64 ABI** so C code, libraries, and assembly interoperate cleanly:

### How `call` and `ret` Work
* **`call target`:** Pushes the next instruction's address (`rip`) onto the stack (`sub rsp, 8; mov [rsp], next_rip`) and jumps to `target`.
* **`ret`:** Pops the saved return address from `[rsp]` back into `rip` (`mov rip, [rsp]; add rsp, 8`).

### Register Ownership & Stack Alignment Rules
* **Arguments:** First six integer/pointer args in **`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`**; extras pushed onto the stack right-to-left.
* **Return Value:** **`rax`** (plus `rdx` for 128-bit values).
* **Caller-Saved (Volatile):** `rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`–`r11`. Callee may overwrite freely; caller must `push`/`pop` around `call` if needed.
* **Callee-Saved (Non-Volatile):** `rbx`, `rbp`, `rsp`, `r12`–`r15`. Callee must save in its prologue and restore before `ret`.
* **16-Byte Stack Alignment:** Right before `call`, `rsp % 16 == 0`. Because `call` pushes an 8-byte return address, `rsp % 16 == 8` on entry; `push rbp` restores 16-byte alignment.

### Standard Stack Frame Layout & Prologue/Epilogue

```mermaid
flowchart TB
    CALLER["Caller's Stack Frame<br/>(Higher Addresses)"]
    RETADDR["Return Address (8 bytes)<br/><i>Pushed by call</i> — [rbp + 8]"]
    OLDRBP["Saved rbp (8 bytes)<br/><i>Pushed by prologue</i> ← <b>rbp</b>"]
    SAVED["Saved Callee-Saved Regs<br/>e.g., rbx — [rbp - 8]"]
    LOCALS["Local Variables & Buffers<br/>[rbp - 16], [rbp - 24] ... ← <b>rsp</b>"]

    CALLER --- RETADDR --- OLDRBP --- SAVED --- LOCALS

    style CALLER fill:#334155,stroke:#94a3b8,color:#e2e8f0
    style RETADDR fill:#b91c1c,stroke:#f87171,color:#ffffff
    style OLDRBP fill:#d97706,stroke:#fbbf24,color:#ffffff
    style SAVED fill:#6d28d9,stroke:#a78bfa,color:#ffffff
    style LOCALS fill:#047857,stroke:#34d399,color:#ffffff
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

## 11. Text Encoding (ASCII & Unicode/UTF-8) & Integer Serialization

### ASCII
ASCII maps 128 characters to 7-bit values (`0x00`–`0x7F`, stored in 1 byte):
* Digits `'0'`–`'9'` are **`0x30` (48)** through **`0x39` (57)**—subtract `'0'` to parse a digit, add `'0'` to format one.
* Uppercase `'A'`–`'Z'` (`0x41`–`0x5A`) and lowercase `'a'`–`'z'` (`0x61`–`0x7A`) differ only by bit 5 (`0x20`; see Section 4 for case-conversion bit tricks).

### Unicode & UTF-8
**Unicode** assigns a unique number called a **code point** (`U+0000` through `U+10FFFF`) to every character across all writing systems and emoji. **UTF-8** is the variable-width byte encoding used on Linux and the web to store those code points:

| Byte Length | Code Point Range | Bit Pattern | Example |
| :--- | :--- | :--- | :--- |
| **1 byte** | `U+0000`–`U+007F` | `0xxxxxxx` | `'A'` (`U+0041`) → `41` *(identical to ASCII)* |
| **2 bytes** | `U+0080`–`U+07FF` | `110xxxxx 10xxxxxx` | `'é'` (`U+00E9`) → `C3 A9` |
| **3 bytes** | `U+0800`–`U+FFFF` | `1110xxxx 10xxxxxx 10xxxxxx` | `'€'` (`U+20AC`) → `E2 82 AC` |
| **4 bytes** | `U+10000`–`U+10FFFF` | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | `'😀'` (`U+1F600`) → `F0 9F 98 80` |

* **ASCII-compatible:** Any valid ASCII string is already valid UTF-8 (leading bit is `0`).
* **Self-synchronizing:** Multi-byte characters start with `110`, `1110`, or `11110` (telling you the total byte length), and all continuation bytes start with `10`—so a null byte (`0x00`) never appears inside a multi-byte character (C strings and `strlen` don't break).
* **Bytes ≠ Characters:** In assembly/C, `strlen` and `write` count **bytes**, not visual characters (`"😀"` is 1 character but **4 bytes**).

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
* **Signals:** Software interrupts delivered by the kernel (`SIGSEGV`, `SIGINT`, `SIGCHLD`). Handlers registered via `rt_sigaction` receive a `ucontext` register snapshot and return via `rt_sigreturn` (`rax = 15`).
* **`fork()` & Copy-on-Write (CoW):** `fork()` (`rax = 57`) clones the process by sharing read-only page tables and duplicating a 4 KiB page only when either process writes to it.
* **Zombie Processes & Reaping:** A terminated child remains a **zombie (`Z`)** in the process table until the parent calls `wait4()` (`rax = 61`) to reap its exit status.

### Building & Debugging Assembly with GDB
Assemble and link raw x86-64 assembly without C runtime startup files (`crt1.o`):

```bash
gcc -g -nostdlib -static -masm=intel program.s -o program
```

| GDB Command | Action |
| :--- | :--- |
| `starti` | Starts the program and pauses on the very first instruction (`_start`). |
| `layout asm` / `layout regs` | Opens a split terminal UI displaying live disassembly and register values. |
| `si` / `ni` | **Step Instruction** (into `call`) / **Next Instruction** (over `call`). |
| `b *0x401000` / `b *label` | Sets a breakpoint at a specific memory address or label. |
| `info registers` (`i r`) | Prints hexadecimal values of all general-purpose registers and `rflags`. |
| `x/8gx $rsp` | Examines **8** **g**iant words (8 bytes each) in he**x** starting at `$rsp`. |
| `x/32bx $rsi` | Examines **32** individual **b**ytes in he**x** starting at `$rsi`. |
| `x/s $rdi` | Prints a null-terminated ASCII **s**tring at `$rdi`. |

### Building & Debugging a Shared Library (`.so`)
Instead of a standalone executable with `_start`, you can assemble a reusable function (e.g., `solve`) into a **shared library (`.so`)** that another program loads at runtime:

1. **Export the symbol & use `ret`:** Declare the function `.global` and return to the caller with `ret` (do **not** call `sys_exit`, or you'll terminate the host process):
   ```asm
   .intel_syntax noprefix
   .global solve

   .section .text
   solve:
       # Function body (e.g., write to stdout with SYS_write)
       ret
   ```
2. **Assemble and link as a shared object:**
   ```bash
   as -o solve.o solve.s
   ld -shared -o solve.so solve.o
   ```
3. **Debugging a `.so` in GDB:** Because the library isn't loaded until the host program calls `dlopen`, set a **pending breakpoint** on your function name before running (`b solve`, answer `y` when GDB asks to make it pending), then `run`—GDB will pause as soon as the host program calls into `solve`.

---

## 13. POSIX Sockets & Multi-Process HTTP Server

Linux exposes TCP/IP connections via the **BSD/POSIX socket API** as standard file descriptors (`read`, `write`, `close`).

### Server Socket Lifecycle

```mermaid
flowchart TD
    SOCK["socket() — rax=41<br/>Create server_fd"]
    BIND["bind() — rax=49<br/>Attach 0.0.0.0:80"]
    LISTEN["listen() — rax=50<br/>Queue connections"]
    ACCEPT["accept() — rax=43<br/>Returns client_fd"]
    FORK{"fork() — rax=57"}
    PARENT["Parent (rax > 0)<br/>close(client_fd)"]
    CHILD["Child (rax == 0)<br/>close(server_fd)<br/>read() → GET/POST → write()"]
    EXIT["close(client_fd)<br/>exit(0) — rax=60"]

    SOCK --> BIND --> LISTEN --> ACCEPT --> FORK
    FORK -->|Parent| PARENT --> ACCEPT
    FORK -->|Child| CHILD --> EXIT

    style SOCK fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    style BIND fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    style LISTEN fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    style ACCEPT fill:#6d28d9,stroke:#a78bfa,color:#ffffff
    style FORK fill:#d97706,stroke:#fbbf24,color:#ffffff
    style PARENT fill:#0f766e,stroke:#2dd4bf,color:#ffffff
    style CHILD fill:#047857,stroke:#34d399,color:#ffffff
    style EXIT fill:#b91c1c,stroke:#f87171,color:#ffffff
```

1. **`socket(AF_INET=2, SOCK_STREAM=1, 0)` (`rax = 41`):** Allocates a TCP/IPv4 socket (`server_fd`).
2. **`bind(server_fd, &sockaddr_in, 16)` (`rax = 49`):** Binds to a local IPv4 address and TCP port using a 16-byte `sockaddr_in`:
   * Bytes `0..1`: `sin_family` = `0x0002` (`AF_INET`, little-endian)
   * Bytes `2..3`: `sin_port` = `0x5000` (Port `80` in **big-endian network byte order**, `0x0050` swapped)
   * Bytes `4..7`: `sin_addr` = `0x00000000` (`0.0.0.0` / `INADDR_ANY`)
   * Bytes `8..15`: `sin_zero` = `0` (8 bytes of padding)
3. **`listen(server_fd, backlog)` (`rax = 50`):** Marks the socket passive to queue incoming connections.
4. **`accept(server_fd, NULL, NULL)` (`rax = 43`):** Blocks until a client connects and returns a dedicated **`client_fd`**.
5. **`fork()` (`rax = 57`):** Spawns a child to serve the client while the parent closes its copy of `client_fd` and loops back to `accept`.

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
