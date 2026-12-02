# Systems & Application Security — Comprehensive Architecture & Concepts Reference

A deep, first-principles study reference covering the seven core domains of computer security: **Access Control & OS Security**, **Applied Cryptography**, **Network Protocols & Traffic Analysis**, **Reverse Engineering**, **Memory Safety & Binary Mitigations**, **Web Application Security**, and **Defense in Depth**.

---

## 1. Access Control & Operating System Security

**Access control** is the set of rules an operating system or application uses to decide whether a **subject** (a user, thread, or running process) is allowed to perform an **operation** (`read`, `write`, `execute`, `append`, `delete`) on an **object** (a file, directory, network socket, IPC queue, or memory page).

Every access control system separates two stages:
1. **Authentication (AuthN):** Verifying *who* the subject is (passwords, SSH keys, X.509 certificates, Kerberos tickets, session tokens).
2. **Authorization (AuthZ):** Verifying *what* that authenticated subject is allowed to do according to a security policy.

### Formal Access Control Models

| Model | Core Idea | Formal Mechanism | Real-World Implementation |
| :--- | :--- | :--- | :--- |
| **Access Control Matrix (ACM)** | A conceptual table where rows are subjects, columns are objects, and each cell lists permitted actions (`r`, `w`, `x`). | Stored column-wise as **Access Control Lists (ACLs)** attached to objects, or row-wise as **Capabilities** held by subjects. | POSIX ACLs (`getfacl`/`setfacl`), Windows DACLs, seL4 microkernel. |
| **Discretionary Access Control (DAC)** | The owner of an object decides who else can access it and can delegate permissions. | Owner, group, and other permission bits modifiable by the file owner (`chmod`, `chown`). | Standard Linux/macOS filesystems, Windows NTFS. |
| **Mandatory Access Control (MAC)** | A central, system-wide policy governs all access—even the file owner or `root` cannot override it. | The kernel binds immutable security labels/contexts to both subjects and objects and validates every syscall against policy. | SELinux, AppArmor, FreeBSD MAC. |
| **Bell–LaPadula (BLP)** | Enforces **Confidentiality** (stops sensitive data from leaking downward to lower clearances or unauthorized projects). | **No Read Up** (Simple Security Property) and **No Write Down** (Star-Property). | Classified military/government multi-level security (MLS) systems. |
| **Biba Model** | Enforces **Integrity** (stops untrusted data from contaminating trusted processes or files). | Exact dual of BLP: **No Read Down** and **No Write Up**. | High-integrity industrial control and kernel integrity subsystems. |
| **Role-Based Access Control (RBAC)** | Permissions attach to functional **Roles** (`db_admin`, `auditor`) rather than individual people. | Users are assigned roles and activate only the roles needed for a given session (Least Privilege). | Kubernetes RBAC, AWS IAM Roles, PostgreSQL/MySQL roles. |

### Bell–LaPadula Multi-Level Security (Levels + Categories)

In multi-level security (MLS), every subject and object carries a **security label** `(Level, Categories)`:
* **Level (`L`):** A strict linear hierarchy of clearance (e.g., `TS > S > C > UC`).
* **Categories (`C`):** An unordered set of non-hierarchical compartments representing "need-to-know" domains (e.g., `{NATO, NUCLEAR, CRYPTO}`).

A label `(L1, C1)` **dominates** `(L2, C2)` if and only if **both** conditions hold:
1. `L1 >= L2` (its clearance level is greater than or equal)
2. `C2` is a subset of `C1` (it holds *every* category present in `C2`)

Using dominance, Bell–LaPadula enforces two rules on every operation:
* **Simple Security Property (No Read Up):** Subject `S` may **read** Object `O` only if **`S` dominates `O`** (`L_S >= L_O` AND `C_O ⊆ C_S`).
* **Star-Property (No Write Down):** Subject `S` may **write** Object `O` only if **`O` dominates `S`** (`L_O >= L_S` AND `C_S ⊆ C_O`). Without this rule, a malicious or buggy Top Secret program could read a Top Secret file and copy its contents into an Unclassified file.

#### Worked Bell–LaPadula Evaluation Examples
Suppose clearance hierarchy is `TS > S > C > UC`:
* Subject `S = (S, {NATO, CRYPTO})` reading Object `O = (C, {NATO})`:
  * Level check: `S >= C` (Pass). Category check: `{NATO} ⊆ {NATO, CRYPTO}` (Pass). **Result: READ ALLOWED.**
* Subject `S = (TS, {NATO})` reading Object `O = (C, {NUCLEAR})`:
  * Level check: `TS >= C` (Pass). Category check: `{NUCLEAR} ⊆ {NATO}` (Fail—missing `NUCLEAR`). **Result: READ DENIED.**
* Subject `S = (S, {NATO})` writing Object `O = (TS, {NATO, CRYPTO})`:
  * Level check: `TS >= S` (Pass). Category check: `{NATO} ⊆ {NATO, CRYPTO}` (Pass). **Result: WRITE ALLOWED** (writing *up* cannot leak data downward).
* Subject `S = (S, {NATO})` writing Object `O = (S, {})`:
  * Level check: `S >= S` (Pass). Category check: `{NATO} ⊆ {}` (Fail—writing into a file lacking `{NATO}` would leak compartmented data). **Result: WRITE DENIED.**

### Linux Kernel Credentials (`struct cred`)

Every thread in the Linux kernel points to a copy-on-write `struct cred` storing four separate UID/GID pairs:

| Credential Pair | Kernel Field | Modified By | Enforcement Semantics |
| :--- | :--- | :--- | :--- |
| **Real UID / GID** | `ruid` / `rgid` | `setuid()`, `setreuid()`, `setresuid()` | Identifies the actual user who started the process. Controls who can send signals (`kill`) or attach a debugger (`ptrace`). |
| **Effective UID / GID** | `euid` / `egid` | `execve()` (on SUID/SGID), `seteuid()`, `setresuid()` | Checked by the Virtual File System (`inode_permission`) for **all file and directory operations** (`open`, `unlink`, `chmod`) and privileged syscalls. |
| **Saved Set-UID / GID** | `suid` / `sgid` | `execve()`, `setresuid()` | Saves a backup copy of `euid` at `execve()` so a privileged daemon can temporarily drop to `ruid` (`seteuid(ruid)`) while handling untrusted input and later restore `euid = 0` (`seteuid(suid)`). |
| **Filesystem UID / GID** | `fsuid` / `fsgid` | `setfsuid()`, `setfsgid()` (also mirrors `euid`/`egid`) | Used exclusively for VFS permission checks so user-space file servers (NFS, Samba) can check permissions as a client without letting that client send signals to the daemon. |

### POSIX Permission Bits, `umask`, Special Bits & Capabilities

```text
16-Bit POSIX Inode Mode (0104755)
+-------------------+-------------------+-------------------+-------------------+
| File Type (4b)    | Special Bits (3b) | Owner (3b)        | Group / Other     |
| 0100000 = Regular | 4 = SUID (04000)  | 7 = rwx (4+2+1)   | 5 = r-x / 5 = r-x |
| 0040000 = Dir     | 2 = SGID (02000)  |                   |                   |
| 0120000 = Symlink | 1 = Sticky (01000)|                   |                   |
+-------------------+-------------------+-------------------+-------------------+
```

* **Files vs. Directories (`rwx`):** On a regular file, `r` reads bytes, `w` modifies bytes, and `x` allows `execve()`. On a **directory**, `r` lists filenames (`readdir`), `w` allows creating/renaming/deleting entries inside it (even files you do not own, unless Sticky is set!), and `x` (search/traverse) is required to access *any* path passing through that directory.
* **`umask`:** A bitmask of permissions *removed* from newly created files and directories (`new_mode = requested_mode & ~umask`). With standard `umask 0022`, files created with `0666` become `0644` (`rw-r--r--`) and directories created with `0777` become `0755`.
* **SUID (`04000`, `-rwsr-xr-x`) & SGID (`02000`, `-rwxr-sr-x`):** Executing a `root`-owned SUID binary on a filesystem without `nosuid` sets `euid = 0` and `suid = 0` for that process (used by utilities like `passwd` to update `/etc/shadow`). The Linux kernel ignores SUID on `#!` scripts because an attacker could swap the script file between the kernel reading the `#!` line and the interpreter opening the script.
* **Sticky Bit (`01000`, `drwxrwxrwt`):** On world-writable directories (`/tmp`), restricts `unlink()` and `rename()` so only the file owner, the directory owner, or `CAP_FOWNER` can delete or rename entries.
* **Linux Capabilities:** Breaks monolithic `root` authority into 41 granular bitmasks tracked across five sets in `/proc/<pid>/status` (`CapInh`, `CapPrm`, `CapEff`, `CapBnd`, `CapAmb`):
  * `CAP_NET_BIND_SERVICE`: Bind TCP/UDP sockets to ports `< 1024`.
  * `CAP_NET_RAW`: Open raw and packet sockets (`SOCK_RAW` / `AF_PACKET`).
  * `CAP_DAC_OVERRIDE` / `CAP_DAC_READ_SEARCH`: Bypass filesystem read/write/execute permission checks.
  * `CAP_SETUID` / `CAP_SETGID`: Perform arbitrary UID/GID transitions via `setresuid()`.
  * `CAP_SYS_PTRACE`: Inspect or modify another process's virtual memory.
  * `CAP_SYS_ADMIN`: Mount filesystems, load kernel modules, and manipulate Linux namespaces.

### Kernel Sandboxing & Common Privileged-Process Pitfalls
* **`seccomp-bpf`:** A kernel-enforced syscall firewall. A process loads a Berkeley Packet Filter program via `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, ...)` that inspects every syscall's number, CPU architecture (`AUDIT_ARCH_X86_64`), and register arguments before kernel dispatch, returning `ALLOW`, `ERRNO`, or `KILL_PROCESS`. *(Critical rule: filters must verify `arch == AUDIT_ARCH_X86_64`, otherwise an attacker on x86-64 can invoke 32-bit `int 0x80` syscalls where syscall numbers differ.)*
* **Linux Namespaces & Cgroups:** Containers combine **Namespaces** (isolating global kernel tables: `PID`, `NET`, `MNT`, `IPC`, `UTS`, `USER`) with **Cgroups** (limiting CPU, RAM, and I/O quotas).
* **TOCTOU (`access()` $\to$ `open()`):** Because `access()` checks `ruid` while `open()` checks `euid`, checking permissions before opening creates a microsecond race window where an attacker can replace a benign file with a symlink to `/etc/shadow`. **Defense:** Open once with `O_NOFOLLOW` and inspect `fstat(fd, &st)` on the already-open descriptor.
* **Environment & Descriptor Leaks:** Calling `system("cmd")` or `execvp("cmd", argv)` in a privileged binary trusts the caller's `$PATH`. Likewise, any file descriptor opened without `O_CLOEXEC` remains open in child processes across `execve()`.

---

## 2. Applied Cryptography: Primitives, Modes & Cryptanalysis

Cryptography uses mathematical hardness assumptions to enforce four distinct properties across untrusted channels:
1. **Confidentiality:** Unauthorized observers cannot learn plaintext content from ciphertext.
2. **Integrity:** Any modification to ciphertext or associated metadata is detected and rejected.
3. **Authenticity:** Proves a message originated from the holder of a specific secret or private key.
4. **Forward Secrecy (PFS):** Compromise of long-term private keys does not expose previously recorded session traffic.

### Bitwise XOR & One-Time Pad (OTP) Mechanics
XOR (`^`) compares bits independently (`0^0=0`, `1^1=0`, `0^1=1`, `1^0=1`) and is its own inverse: `(P ^ K) ^ K = P`.

* **Perfect Secrecy vs. Zero Integrity:** If a key `K` is truly random, at least as long as plaintext `P`, and never reused, then `C = P ^ K` achieves information-theoretic confidentiality—every plaintext of length `|C|` is equally likely. However, OTP provides **zero integrity**. If an attacker knows plaintext `P` and intercepts `C = P ^ K`, they can forge valid ciphertext for any chosen plaintext `P'` of the same length without knowing `K`:
  ```text
  C' = C ^ P ^ P' = (P ^ K) ^ P ^ P' = P' ^ K
  ```
  When the receiver decrypts `C' ^ K`, they receive `P'`.
* **Key Reuse (Many-Time Pad):** Reusing the same key `K` across two messages `P1` and `P2` cancels the key completely:
  ```text
  C1 ^ C2 = (P1 ^ K) ^ (P2 ^ K) = P1 ^ P2
  ```
  Guessing a common word ("crib-dragging", such as `" the "` or `"HTTP/1.1"`) and XORing it against `C1 ^ C2` at every offset reveals readable text from the other message wherever the guess aligns.

### Symmetric Block Ciphers, Padding & Modes of Operation

A **block cipher** like **AES** (128-bit / 16-byte block size; 128-, 192-, or 256-bit key) is a keyed bijection over a single 16-byte block.
* **PKCS#7 Padding:** Block modes like ECB and CBC require plaintext lengths to be an exact multiple of 16 bytes. If a message needs `k` bytes (`1 <= k <= 16`) to fill the final block, PKCS#7 appends `k` copies of byte value `k`:
  * 15-byte message $\to$ appends 1 byte: `0x01`
  * 13-byte message $\to$ appends 3 bytes: `0x03 0x03 0x03`
  * 16-byte message $\to$ appends a full 16-byte padding block: `0x10` repeated 16 times (so unpadding is always unambiguous).

**Modes of operation** specify how multi-block messages are encrypted:

```text
ECB Mode (Electronic Codebook — independent blocks, leaks patterns):
  P[0] --> [ AES_ENC(K) ] --> C[0]
  P[1] --> [ AES_ENC(K) ] --> C[1]     (If P[0] == P[1], then C[0] == C[1])

CBC Mode (Cipher Block Chaining):
  Encryption:  C[i] = AES_ENC(K, P[i] ^ C[i-1]),  where C[0] = IV
  Decryption:  P[i] = AES_DEC(K, C[i]) ^ C[i-1]

CTR Mode (Counter Mode — turns block cipher into a stream cipher):
  Keystream:   S[i] = AES_ENC(K, Nonce || Counter_i)
  Encryption:  C[i] = P[i] ^ S[i]
  Decryption:  P[i] = C[i] ^ S[i]
```

| Mode | Integrity / Auth? | Nonce / IV Rule | Primary Cryptanalytic Weaknesses |
| :--- | :--- | :--- | :--- |
| **AES-ECB** | None | None | Identical 16-byte blocks yield identical ciphertexts; allows block reordering/splicing and chosen-plaintext byte-by-byte secret recovery. |
| **AES-CBC** | None | Cryptographically random, unpredictable 16-byte IV per message | Flipping bits in `C[i-1]` flips the exact same bits in decrypted `P[i]`; distinguishable PKCS#7 padding errors enable full **Padding Oracle** decryption and encryption. |
| **AES-CTR / ChaCha20** | None | Strictly unique `(Key, Nonce)` pair | Reusing a nonce produces `C1 ^ C2 = P1 ^ P2` (Many-Time Pad); ciphertexts remain malleable to bit-flipping without a MAC. |
| **AES-GCM / ChaCha20-Poly1305** | **Yes (AEAD)** | Strictly unique 96-bit Nonce per message | Nonce reuse leaks both plaintext XORs and the internal GHASH authentication subkey `H`, allowing arbitrary tag forgery. |

### Deep Dive: Classic Block-Cipher Oracle Attacks

#### 1. AES-ECB Chosen-Plaintext Byte-at-a-Time Recovery
Suppose a server encrypts `AES_ECB(attacker_prefix || secret || padding)` under a fixed key:
1. **Align Secret Byte 0:** Send a 15-byte prefix (`"A" * 15`). Block 0 now holds `AAAAAAAAAAAAAAA || secret[0]`. Record the 16-byte ciphertext `Target_Block_0`.
2. **Brute-Force Byte 0:** Send `"A" * 15 + guess` for every possible byte `guess` (`0x00`–`0xFF`). Because ECB is deterministic, the single `guess` whose Block 0 ciphertext equals `Target_Block_0` is guaranteed to be `secret[0]`.
3. **Shift & Repeat:** Send a 14-byte prefix (`"A" * 14`) so Block 0 holds `AAAAAAAAAAAAAA || secret[0] || secret[1]`, then brute-force `"A" * 14 + secret[0] + guess`. Once 16 bytes are recovered, shift attention to Block 1 (`15` bytes of padding pushes `secret[16]` to the end of Block 1).

#### 2. AES-CBC Bit-Flipping & PKCS#7 Padding Oracle Attacks
* **CBC Bit-Flipping:** In CBC decryption, `P[i] = AES_DEC(K, C[i]) ^ C[i-1]`. Modifying byte `j` of `C[i-1]` (or the `IV` when targeting Block 0) to `C[i-1][j] ^ old_byte ^ new_byte` forces decrypted byte `P[i][j]` to become `new_byte`. The trade-off is that block `P[i-1]` decrypts to random garbage because `C[i-1]` was altered.
* **CBC Padding Oracle Decryption:** Suppose a server decrypts user-supplied `(IV, C)` and returns different responses for *valid PKCS#7 padding* vs. *invalid padding*. To decrypt block `C[i]` without knowing key `K`:
  1. Let `I[i] = AES_DEC(K, C[i])` be the unknown intermediate state before XORing with `C[i-1]`.
  2. Construct a forged preceding block `C'` and iterate `C'[15]` through `0..255` until the oracle accepts the padding (indicating decrypted byte `P'[15] == 0x01`, verifying edge cases by perturbing `C'[14]`).
  3. Since `I[i][15] ^ C'[15] = 0x01`, we solve `I[i][15] = C'[15] ^ 0x01`.
  4. Recover the real plaintext byte: `P[i][15] = I[i][15] ^ C[i-1][15]`.
  5. To find byte `14`, set `C'[15] = I[i][15] ^ 0x02` (forcing the final byte to `0x02`) and brute-force `C'[14]` until the oracle accepts `\x02\x02`. Repeat down to index `0` (at most `16 * 256 = 4096` queries per block).
* **CBC Padding Oracle Encryption (Forging Arbitrary Ciphertext):** To forge valid ciphertext for *any* chosen padded plaintext `P[0..n-1]` without knowing `K`: pick a random final block `C[n]`, run the padding oracle on `C[n]` to recover its intermediate state `I[n] = AES_DEC(K, C[n])`, set `C[n-1] = I[n] ^ P[n-1]`, and repeat backward until `C[0]` yields the forged `IV`.
* **Defense:** Never roll unauthenticated CBC. Use **AEAD** (`AES-256-GCM` or `ChaCha20-Poly1305`), or **Encrypt-then-MAC** verifying an HMAC tag in constant time *before* attempting decryption.

### Cryptographic Hashes, MACs & Password Hashing

A **cryptographic hash function** (`SHA-256`, `SHA-3`, `BLAKE2b`) maps arbitrary-length input to a fixed-size digest (e.g., 256 bits) with three formal security properties:
1. **Preimage Resistance (One-Wayness):** Given digest `h`, finding *any* `m` such that `H(m) = h` requires `2^n` operations.
2. **Second-Preimage Resistance:** Given `m1`, finding `m2 != m1` such that `H(m1) = H(m2)` requires `2^n` operations.
3. **Collision Resistance:** Finding *any* pair `m1 != m2` such that `H(m1) = H(m2)` requires `2^(n/2)` operations due to the **Birthday Paradox** (for 256-bit SHA-256, `2^128` work; for 128-bit MD5, only `2^64`—and structural weaknesses reduce MD5 collisions to milliseconds).

* **Proof-of-Work (PoW):** Uses preimage resistance to force computational effort: the client must find a `nonce` such that `SHA256(challenge || nonce)` begins with `k` zero bits (`2^k` hashes on average), while verification takes a single hash.
* **Merkle–Damgård Length-Extension Attack:** `MD5`, `SHA-1`, and `SHA-256` process input in 64-byte blocks and output their final internal state registers directly as the digest. If an app authenticates messages using `tag = SHA256(secret || msg)`, an attacker who knows `tag` and `len(secret)` can append Merkle–Damgård padding plus `&admin=true` and continue hashing from `tag` to compute a valid `SHA256(secret || msg || pad || "&admin=true")` without ever knowing `secret`.
* **HMAC (Hash-Based Message Authentication Code):**
  ```text
  HMAC(K, m) = H( (K' ^ opad) || H( (K' ^ ipad) || m ) )
  ```
  Nesting two hash passes completely prevents length-extension attacks. Always compare MACs using a **constant-time comparison** (`hmac.compare_digest`) so early byte mismatches do not leak timing side channels.
* **Password Hashing (KDFs):** General hashes (`SHA-256`) are engineered for high throughput (billions/sec on GPUs), making them vulnerable to offline cracking. Passwords require **salted, memory-hard KDFs**: **Argon2id** (modern standard), **scrypt**, or **bcrypt**. A unique random **salt** per user prevents precomputed rainbow tables and hides duplicate passwords.

### Public-Key Cryptography: Diffie–Hellman, RSA & PKI

* **Diffie–Hellman Key Exchange (DHKE / ECDHE):**
  * Over a finite field modulo large prime `p` with generator `g`: Alice chooses secret `a` and sends `A = g^a mod p`; Bob chooses secret `b` and sends `B = g^b mod p`. Both independently compute the shared secret `S = B^a mod p = A^b mod p = g^(ab) mod p`, then run `HKDF(S)` (or `SHA256(S)`) to derive symmetric AES keys.
  * Modern systems perform this over elliptic curves (**ECDH / X25519**, computing `A = a * G`, `B = b * G`, `S = (ab) * G`), achieving equivalent security with 256-bit keys instead of 3072-bit primes. Using fresh ephemeral scalars `a, b` per connection provides **Perfect Forward Secrecy**.
  * *Critical Limitation:* Raw DHKE provides **no authentication**—an active Man-in-the-Middle can establish separate DH keys with Alice and Bob unless public values are signed via certificates/digital signatures.
* **RSA Encryption & Digital Signatures:**
  * Generate two large primes `p, q`; compute modulus `N = p * q` and totient `phi(N) = (p - 1)(q - 1)`.
  * Pick public exponent `e` (standard: `65537 = 0x10001`) coprime to `phi(N)`; compute private exponent `d = e^(-1) mod phi(N)` via the Extended Euclidean Algorithm.
  * **Encryption / Verification:** `c = m^e mod N` | **Decryption / Signing:** `m = c^d mod N`.
  * **Why Raw ("Textbook") RSA Fails:**
    1. *Determinism:* Encrypting the same message twice yields identical ciphertexts.
    2. *Small Exponent Attack:* With `e = 3` and unpadded small `m` (`m^3 < N`), no modular wrap occurs, so `m` is simply the integer cube root of `c`.
    3. *Multiplicative Malleability:* `(m1 * m2)^e = c1 * c2 (mod N)` allows blinding ciphertexts (`c' = c * r^e mod N`) or forging signatures by multiplying known signatures.
    4. *Shared Primes:* If two keys share prime `p`, `gcd(N1, N2) = p` factors both keys instantly.
    * **Fix:** Always use randomized padding: **RSA-OAEP** for encryption and **RSA-PSS** for signatures (or modern **Ed25519** signatures).
* **Public Key Infrastructure (PKI) & X.509 Certificates:** To verify that a server's public key genuinely belongs to `example.com`, a trusted **Certificate Authority (CA)** cryptographically signs an **X.509 certificate** binding `(Domain Name, Public Key, Validity Period, Extensions)`. Browsers validate the full signature chain from the server's leaf certificate $\to$ intermediate CA(s) $\to$ a pre-installed Root CA in the OS trust store.

---

## 3. Network Protocols, Wire Internals & Traffic Analysis

Network communication uses layered **encapsulation**: each protocol layer wraps the layer above it with addressing, routing, and state headers.

```text
+-------------------+-------------------+-------------------+-------------------------------+
| Ethernet II (14B) | IPv4 Header (20B) | TCP Header (20B+) | Application Payload (HTTP/TLS)|
| DstMAC | SrcMAC   | SrcIP   | DstIP   | SrcPort | DstPort | GET /index.html HTTP/1.1\r\n  |
| EtherType: 0x0800 | TTL | Proto: 6    | SEQ #   | ACK #   | Host: example.com\r\n\r\n     |
+-------------------+-------------------+-------------------+-------------------------------+
  Layer 2 (Link)      Layer 3 (Network)   Layer 4 (Transport)  Layer 7 (Application)
```

### Detailed Wire Header Layouts

```text
Layer 2 — Ethernet II (14 Bytes):
  [ Dst MAC (6B) | Src MAC (6B) | EtherType (2B: 0x0800=IPv4, 0x0806=ARP, 0x86DD=IPv6) ]

Layer 3 — IPv4 (20 Bytes minimum, IHL * 4):
  [ Ver=4 (4b) | IHL (4b) | DSCP/ECN (8b) | Total Length (16b) ]
  [ Identification (16b)                  | Flags (3b) | Fragment Offset (13b) ]
  [ TTL (8b)   | Protocol (8b: 1=ICMP, 6=TCP, 17=UDP)  | Header Checksum (16b) ]
  [ Source IPv4 Address (32b) ]
  [ Destination IPv4 Address (32b) ]

Layer 4 — TCP (20 Bytes minimum, Data Offset * 4):
  [ Source Port (16b)            | Destination Port (16b) ]
  [ Sequence Number (32b) ]
  [ Acknowledgment Number (32b) ]
  [ Offset(4b) | Res(3b) | Flags(9b: NS,CWR,ECE,URG,ACK,PSH,RST,SYN,FIN) | Window Size(16b) ]
  [ Checksum (16b)               | Urgent Pointer (16b) ]
```

### TCP State Machine & Handshake Mechanics
TCP guarantees reliable, in-order byte delivery over unreliable IP networks by tracking every transmitted byte with 32-bit **Sequence (`SEQ`)** and **Acknowledgment (`ACK`)** numbers:
1. **3-Way Handshake (Connection Setup):**
   * Client $\to$ Server: `SYN (seq = x)`
   * Server $\to$ Client: `SYN-ACK (seq = y, ack = x + 1)`
   * Client $\to$ Server: `ACK (seq = x + 1, ack = y + 1)`
2. **Data Transfer:** Sending `N` bytes of payload advances the sender's `SEQ` by `N`; the receiver responds with `ACK = prev_seq + N`.
3. **Teardown:** Graceful close uses a 4-way `FIN` / `ACK` exchange; immediate abort sends a single `RST` (Reset) packet.

### TLS 1.3 Handshake Flow
TLS wraps plaintext application protocols (HTTP $\to$ HTTPS) in an authenticated, encrypted tunnel:
1. **ClientHello:** Client sends supported cipher suites, an ephemeral **ECDHE** public key share (`a * G`), and the target hostname (**SNI**).
2. **ServerHello + Encrypted Extensions:** Server replies with its ephemeral ECDHE share (`b * G`), derives the shared handshake key, and sends its **X.509 Certificate** plus a **CertificateVerify** signature (proving ownership of the certificate's private key) and a **Finished** HMAC over the entire handshake transcript.
3. **Verification & Application Data:** Client validates the X.509 chain against its trusted Root CAs, verifies the hostname and signature, sends its own **Finished** message, and switches to **AEAD** (`AES-GCM` / `ChaCha20-Poly1305`) for all application data.

### Layer-by-Layer Trust Weaknesses & Interception Vectors

| Layer | Protocol | Role & State | Fundamental Trust Weakness | Architectural Defense |
| :--- | :--- | :--- | :--- | :--- |
| **L2** | **ARP** | Broadcasts `Who has IP X?` on a local LAN to map IPv4 $\to$ MAC addresses. | Stateless and unauthenticated. Sending unsolicited ARP replies (**ARP Cache Poisoning**) convinces both victim and gateway to forward all LAN frames through an attacker's NIC (**Active MitM**). | Dynamic ARP Inspection (DAI) on switches, static ARP entries, L7 encryption (TLS/SSH). |
| **L3** | **IPv4 / ICMP** | Routes packets hop-by-hop using destination IP prefixes; decrements `TTL` at each router. | `Source IP` is self-reported and unverified (**IP Spoofing**), allowing IP-based ACL bypasses and UDP reflection/amplification attacks (DNS, NTP, Memcached). | BCP38 ingress filtering, IPsec (AH/ESP). |
| **L4** | **TCP** | Connection-oriented stream synchronized via `SEQ`/`ACK` counters. | Any on-path observer (or off-path attacker who guesses `SEQ`) can inject payload segments (**TCP Session Hijacking**) or terminate connections with forged `RST` packets. Uncompleted `SYN` floods exhaust server backlog queues. | Cryptographically random ISNs (RFC 6528), SYN cookies, TLS. |
| **L7** | **DNS** | Hierarchical lookup mapping hostnames to records (`A`, `AAAA`, `CNAME`, `TXT`, `MX`) over UDP/TCP 53. | Classic UDP DNS is plaintext and relies only on a 16-bit Transaction ID (`TXID`) + ephemeral source port; vulnerable to passive sniffing and race-condition **DNS Spoofing**. | DNSSEC (cryptographic record signing), DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT). |

### Packet Capture, Filtering & Socket Inspection Commands

```bash
# Capture full-length frames (-s 0) without DNS lookups (-nn) into a PCAP file
tcpdump -i eth0 -nn -s 0 -w capture.pcap 'tcp port 80 or udp port 53'

# Display ASCII payloads of TCP packets carrying data (PSH flag set)
tcpdump -nn -A -r capture.pcap 'tcp[tcpflags] & tcp-push != 0'

# Reassemble and print full TCP stream #0 from a capture using tshark
tshark -r capture.pcap -q -z follow,tcp,ascii,0

# Inspect all listening TCP/UDP sockets, local bindings, and owning PIDs
ss -tulnp
```

---

## 4. Reverse Engineering: Compilation, ELF Internals & Binary Analysis

**Reverse engineering** reconstructs high-level algorithms, data structures, custom file formats, and validation constraints from compiled machine code without source code.

### From C Source to Running ELF Process
Understanding what the compiler and linker do makes reading disassembly systematic:
1. **Compilation (`gcc -S`):** Translates C into assembly; strips variable names, comments, and type names, keeping only memory offsets, register sizes, and control-flow jumps.
2. **Assembly & Linking (`as`, `ld`):** Packs machine code into an **ELF (Executable and Linkable Format)** file divided into sections (`.text`, `.rodata`, `.data`, `.bss`, `.plt`, `.got`) and loadable segments (`PT_LOAD`).
3. **Kernel Load & Dynamic Linking:**
   * The Linux kernel maps `PT_LOAD` segments with hardware permissions (`R-X` for code, `R--` for constants, `RW-` for data/stack/heap) and maps the dynamic linker (`/lib64/ld-linux-x86-64.so.2`).
   * `ld.so` resolves shared libraries (`DT_NEEDED`, e.g., `libc.so.6`), populates function addresses in the **Global Offset Table (`.got`)**, executes `.init_array` constructors, and jumps to `_start`.
   * `_start` loads `main`'s address into `%rdi` and calls `__libc_start_main()`, which initializes `libc` and invokes `main(argc, argv, envp)`.

### Recognizing Compiled C Constructs in x86-64 Assembly

| High-Level C Construct | Assembly Pattern (Intel Syntax) | How to Identify It |
| :--- | :--- | :--- |
| **`if (a == b)`** | `cmp eax, ebx; jne .L_else` | Compilers invert the condition to jump *over* the `if` body to the `else` block. |
| **`for (i = 0; i < n; i++)`** | `xor ecx, ecx` ... `inc rcx; cmp rcx, rdi; jb .L_loop` | Look for an induction register incremented right before a backward conditional jump (`jb`/`jl`). |
| **`switch (x)` Jump Table** | `cmp eax, 5; ja .L_default; jmp QWORD PTR [rax*8 + jump_table]` | Bounds check followed by an indirect jump indexing an array of code pointers in `.rodata`. |
| **Struct Field Access** | `mov eax, [rdi]; mov rcx, [rdi + 0x8]; movzx edx, BYTE PTR [rdi + 0x10]` | Consistent fixed offsets from one base pointer reveal field sizes and alignment padding. |
| **Array Indexing (`arr[i]`)** | `mov eax, [rbp + rcx*4 - 0x40]` | Scaled-index addressing (`*1`, `*2`, `*4`, `*8`) reveals element width (`char`, `short`, `int`, `long`/ptr). |
| **Compiler Strength Reduction** | `lea rax, [rdi + rdi*2]` (`rdi * 3`) or `imul` by magic constant + `sar` | Compilers replace slow `mul`/`div` by constants with fast `lea` and reciprocal fixed-point shifts. |

### Binary Triage, Static, Dynamic & Symbolic Analysis Workflow

| Stage | Tools | Artifacts & Insights Recovered |
| :--- | :--- | :--- |
| **1. Triage** | `file`, `readelf -h -S -l -d`, `ldd`, `strings -n 5 -t x`, `checksec` | CPU ISA (`x86-64`), static vs. dynamic linking, stripped status, section permissions, imported libraries, binary mitigations, hardcoded strings with file offsets. |
| **2. Static Analysis** | `objdump -d -M intel`, Ghidra, Binary Ninja | Control Flow Graph (CFG), decompiled pseudo-C, cross-references (`xrefs`) from strings (`"Invalid key"`) back to validation routines, `.rodata` constant tables. |
| **3. Dynamic Analysis** | `strace -f -s 512`, `ltrace -C -s 512`, `gdb` | Exact runtime syscalls (`openat`, `read`, `connect`), shared library arguments (`strcmp`, `memcmp`), and live register/stack inspection at breakpoints. |
| **4. Symbolic Execution** | `angr`, Z3 SMT Solver | Models input bytes as symbolic variables and collects path constraints across branches to mathematically solve for an input reaching a target address. |

### Custom Binary Formats, Patching & Anti-Analysis
* **Custom File Formats:** Binary files typically start with **Magic Bytes** (e.g., `7f 45 4c 46` for ELF, `50 4b 03 04` for ZIP), followed by a fixed-size **Header** (format version, flags, section count, payload length), structured **Body Sections**, and optional **Checksums** (CRC32/SHA-256). Reversing the parser reveals exact field offsets, integer widths, and endianness.
* **Binary Patching:** Editing machine opcodes directly in `.text` permanently changes behavior—for example, inverting a conditional jump (`je` `0x74` $\leftrightarrow$ `jne` `0x75`), converting a conditional jump to unconditional (`jmp` `0xeb`), or replacing a check call with `nop` (`0x90`).
* **Anti-Debugging Detection:** Programs detect attached debuggers by calling `ptrace(PTRACE_TRACEME, 0, 1, 0)` (returns `-1` if already traced), inspecting `TracerPid:` in `/proc/self/status`, or measuring CPU cycle deltas across instructions with `rdtsc`.

---

## 5. Memory Safety, Binary Exploitation & Hardware Mitigations

Memory-safe languages (Rust, Go, Python) track buffer bounds (**spatial safety**) and object lifetimes (**temporal safety**) at compile time or runtime. In **C and C++**, pointers compile down to bare virtual memory addresses—writing past a buffer silently overwrites adjacent control data or heap allocator metadata.

### Process Virtual Memory & x86-64 Stack Frame Layout

```text
High Addresses (0x00007fffffffffff)
+---------------------------------------+
| Stack (grows downward)                |
|   [ Caller's Stack Frame ]            |
|   [ Saved Return Address (%rip) ]     | <-- Overwritten to hijack instruction pointer on `ret`
|   [ Saved Frame Pointer (%rbp) ]      | <-- Overwritten right before Saved %rip
|   [ Stack Canary ([rbp - 0x8]) ]      | <-- Random 64-bit secret (LSB is always 0x00)
|   [ Adjacent Local Variables ]        | <-- Overwritten by local-variable buffer overflows
|   [ Local Buffer (char buf[64]) ]     | <-- Writes grow UPWARD toward Saved %rip
+---------------------------------------+
| Shared Libraries (libc.so, ld.so)     | <-- Randomized base address (ASLR)
+---------------------------------------+
| Heap (grows upward via brk / mmap)    | <-- Managed by glibc ptmalloc2 chunks & bins
+---------------------------------------+
| .bss / .data / .rodata / .text        | <-- Randomized base address if compiled with PIE
+---------------------------------------+
Low Addresses
```

### Stack & String Memory Corruption Concepts

| Concept | Root Cause | Mechanics & Subtle Edge Cases |
| :--- | :--- | :--- |
| **Local Variable Overwrite** | Unbounded write (`gets`, `strcpy`, oversized `read`) into a stack buffer positioned below a security-critical local variable (`int is_admin = 0`). | Writing `offset` padding bytes followed by a little-endian integer overwrites the adjacent variable without needing to touch Saved `%rip` or trigger a Stack Canary check. |
| **Null-Byte Length Mismatch** | Mixing C string functions (`strlen`, `strcpy`, which terminate at `\x00`) with raw byte functions (`read`, `memcpy`, which copy `\x00` verbatim). | Placing `\x00` early in input causes `strlen(buf)` to report a small safe length, while `read()` still copies hundreds of bytes past the end of the buffer. |
| **Control-Flow Hijack (`Saved %rip`)** | Overflowing past local variables and Saved `%rbp` to overwrite Saved `%rip` with another function's address. | Under the System V AMD64 ABI, `%rsp` must be **16-byte aligned** (`%rsp % 16 == 0`) before calling `libc` functions; misalignment causes a `SIGSEGV` on SSE `movaps` instructions (resolved by inserting a single `ret` instruction beforehand). |
| **PIE Partial Overwrite** | PIE randomizes executable base addresses at **4 KiB (`0x1000`) page granularity**, meaning the **lowest 12 bits (3 hex nibbles) of every function offset never change**. | Overwriting only the lowest 2 bytes of Saved `%rip` keeps the upper randomized bytes intact and redirects execution within the same binary (at most a 4-bit / 1-in-16 nibble guess, no address leak required). |
| **Shellcode Injection** | When `NX` is disabled (or an `rwx` `mmap` buffer exists), raw machine instructions are placed into memory and `%rip` jumps to them. | **Null-free shellcode** avoids `\x00` bytes so `strcpy` does not truncate it (e.g., `xor eax, eax` instead of `mov rax, 0`). **NOP sleds** (repeated `0x90` bytes) widen the valid landing target when exact stack addresses shift slightly across environments. |
| **Format String Bugs** | Passing user input directly as the format string (`printf(user_buf)` instead of `printf("%s", user_buf)`). | Because `printf` pulls variadic arguments from registers (`rsi`, `rdx`, `rcx`, `r8`, `r9`) and then the stack, `%p` / `%x` leaks memory pointers (defeating ASLR/Canaries), `%s` dereferences stack pointers to read arbitrary strings, and `%n` (`%hn`, `%hhn`) writes the printed character count to a stack-supplied address. |
| **Integer Overflow & Signedness** | Fixed-width wraparound (`uint16_t sz = len + 1` wrapping `65535 + 1` $\to$ `0`) or signed bounds checks (`if (len < 64)` passing when `len = -1`, then casting `-1` to `size_t` `0xffffffffffffffff` in `memcpy`). | Bypasses validation checks and allocates a tiny buffer before copying a massive payload into it. |

### Heap Allocator Internals (`glibc ptmalloc2`) & Heap Bugs

When a C program calls `malloc(size)`, `ptmalloc2` returns a pointer to the user data region of a **heap chunk** preceded by metadata:

```text
Allocated Chunk:                         Freed Chunk (in tcache / fastbin):
+---------------------------------+      +---------------------------------+
| prev_size (8B, if prev is free) |      | prev_size (8B)                  |
+---------------------------------+      +---------------------------------+
| size (8B) | flags (A | M | P)   |      | size (8B) | flags (A | M | P)   |
+---------------------------------+      +---------------------------------+
| User Data (pointer returned     |      | fd (next free chunk pointer)    |  <-- Mangled via Safe-Linking
| by malloc starts here)          |      +---------------------------------+      in glibc >= 2.32
| ...                             |      | key (tcache double-free token)  |
+---------------------------------+      +---------------------------------+
```

* **`tcache` (Thread-Local Cache):** Per-thread singly linked LIFO bins (up to 7 chunks per size class) for fast allocation without locking.
* **Heap Buffer Overflow:** Writing past one chunk's user data corrupts the adjacent chunk's `size` field or a freed chunk's `fd` pointer.
* **Use-After-Free (UAF):** Calling `free(ptr)` without setting `ptr = NULL` leaves a **dangling pointer**. When a subsequent `malloc()` of the same size class reclaims that exact chunk from `tcache`, writing attacker-controlled bytes into the new allocation overwrites fields—or C++ `vtable` / function pointers—still referenced through the dangling pointer.
* **Double Free:** Freeing the same chunk twice inserts duplicate entries into a freelist so two separate `malloc()` calls return overlapping pointers to the exact same memory region.

### Exploit Mitigations & Conceptual Bypass Mechanics (`checksec`)

| Mitigation | Enforcement Layer | How It Works | Conceptual Bypass |
| :--- | :--- | :--- | :--- |
| **Stack Canary** | Compiler (`-fstack-protector-strong`) | Places a random 64-bit secret (LSB `\x00` to stop `strcpy` leaks) at `[rbp - 8]` and verifies it against `%fs:0x28` before `ret` (aborting via `__stack_chk_fail`). | Leak the canary first via format string or OOB read and rewrite it intact; or use a non-linear arbitrary write that skips `[rbp - 8]`. |
| **NX / DEP** | CPU MMU (`XD` bit in page tables) | Enforces **W^X** (Write XOR Execute): stack and heap pages are `RW-`, raising `SIGSEGV` on instruction fetch from data pages. | **Return-Oriented Programming (ROP):** Chain short instruction sequences ending in `ret` (`pop rdi; ret`) already present in executable `.text` or `libc` pages to load arguments and call `system("/bin/sh")` (`ret2libc`) or `mprotect()`. |
| **ASLR & PIE** | Kernel + Compiler (`-fPIE -pie`) | Randomizes virtual base addresses of stack, heap, `libc`, and PIE executables on every `execve()`. | Leak any single runtime pointer inside `libc` or `.text` and subtract its known static offset to recover the randomized base address. |
| **Full RELRO** | Dynamic Linker (`-Wl,-z,relro,-z,now`) | Resolves all dynamic PLT symbols at load time and remaps `.got.plt` read-only (`R--`). | Eliminates GOT overwrite attacks; forces targeting stack return addresses, heap function pointers, or `atexit` / `FILE` structures. |
| **Safe-Linking** | Allocator (`glibc >= 2.32`) | XOR-mangles `tcache`/`fastbin` `fd` pointers with `(chunk_addr >> 12)`. | Requires a heap address leak before forging a valid mangled freelist pointer. |
| **CFI / Intel CET** | Hardware + Compiler | Hardware **Shadow Stack** verifies return addresses against a protected copy; `ENDBR64` restricts valid indirect jump targets. | Eliminates traditional ROP and arbitrary indirect jumps, restricting attackers to data-only attacks. |

---

## 6. Web Application Security: Parsers, Sessions & Browser Isolation

Web security defends two distinct trust boundaries: preventing untrusted HTTP input from controlling **backend interpreters** (SQL engines, OS shells, template engines, filesystems) and preventing untrusted websites from acting inside **victim browsers**.

### HTTP State Management: Cookies, Sessions & JWTs

HTTP is stateless—every request arrives independently. Applications maintain authenticated identity across requests using two models:
1. **Server-Side Sessions + Cookies:** On login, the server generates a cryptographically random Session ID (`>= 128` bits of entropy), maps `sid -> {user_id, role}` in server storage (Redis/DB), and sends:
   ```http
   Set-Cookie: sid=<random_token>; Path=/; HttpOnly; Secure; SameSite=Lax
   ```
   * **`HttpOnly`:** Blocks client-side JavaScript (`document.cookie`) from reading the cookie, mitigating session theft during XSS.
   * **`Secure`:** Restricts the browser to sending the cookie only over HTTPS.
   * **`SameSite=Lax` / `Strict`:** Prevents browsers from attaching the cookie on cross-origin state-changing requests (mitigating CSRF).
2. **JSON Web Tokens (JWTs):** A stateless, Base64URL-encoded three-part string (`header.payload.signature`). Because the header and payload are **encoded, not encrypted**, anyone can decode and read them; security rests solely on the cryptographic signature.
   * *Classic JWT Flaws:* Accepting `"alg": "none"` (unsigned tokens), algorithm confusion (signing with an RSA public key using HMAC `HS256` when the server expects `RS256`), weak HMAC secrets vulnerable to offline brute-force, or failing to revoke compromised tokens before expiration (`exp`).

### Server-Side Injection & Parser Vulnerabilities

| Vulnerability | Root Cause | Mechanics & Impact | Architectural Defense |
| :--- | :--- | :--- | :--- |
| **SQL Injection (SQLi)** | Concatenating untrusted strings directly into SQL queries (`"SELECT * FROM users WHERE name='" + u + "'"`). | Input breaks out of string literals to alter the SQL syntax tree: **Auth Bypass** (`' OR 1=1 --`), **Cross-Table Extraction** (`' UNION SELECT ... --`, requiring exact column count & type match), and **Boolean / Time-Based Blind Extraction** (inferring characters one by one via true/false responses or `SLEEP()` delays). | **Parameterized queries / prepared statements**—the database driver binds parameters separately from the compiled SQL syntax tree. |
| **OS Command Injection** | Interpolating untrusted input into shell commands (`os.system`, `popen`, `subprocess(..., shell=True)`). | Shell metacharacters (`;`, `\|`, `&&`, `\$()`, backticks, newlines) break out of the intended argument and execute arbitrary OS commands. | Never invoke a shell (`shell=False`); pass explicit argument vectors directly to `execve()` (`subprocess.run(["ping", "-c", "1", host])`). |
| **Server-Side Template Injection (SSTI)** | Compiling user input as template *source code* (`Template("Hello " + name).render()`) rather than passing it as data. | Template expressions (`{{7*7}}`) execute server-side and walk language object hierarchies (e.g., Python's `__class__.__mro__` subclasses) to reach OS command execution. | Pass user input strictly as template context variables (`render_template("hello.html", name=name)`). |
| **Path Traversal** | Joining a user-supplied filename to a base directory without canonical path resolution. | Relative segments (`../../../../etc/passwd`, or double/URL-encoded variants) escape the intended root directory to read or overwrite arbitrary files. | Resolve the canonical path (`os.path.realpath()`) and assert `os.path.commonpath([BASE_DIR, target]) == BASE_DIR`. |
| **Server-Side Request Forgery (SSRF)** | Backend fetches an arbitrary user-supplied URL (`requests.get(url)`). | Abuses the server's trusted network position to reach internal-only loopback services (`127.0.0.1`), RFC1918 intranet hosts, or cloud instance metadata endpoints (`169.254.169.254`). | Allowlist target hosts, resolve DNS and block loopback/private/link-local CIDRs immediately before connecting (preventing DNS rebinding), and disable automatic redirects. |
| **Insecure Deserialization** | Reconstructing live objects from untrusted binary or YAML streams (`pickle.loads`, unsafe `yaml.load`, Java `ObjectInputStream`). | Deserialization triggers object lifecycle hooks (`__reduce__`, `readObject`) to execute arbitrary code during parsing. | Never deserialize untrusted data with arbitrary-object formats; use data-only formats (JSON, Protocol Buffers) with strict schema validation. |
| **HTTP Request Smuggling** | Front-end reverse proxy and back-end server disagree on message framing (`Content-Length` vs. `Transfer-Encoding: chunked` — **CL.TE** or **TE.CL**). | An attacker embeds a hidden second HTTP request inside a single body; the back-end leaves the prefix in its shared TCP buffer, hijacking the next victim's request or bypassing front-end ACLs. | Speak HTTP/2 end-to-end or strictly reject requests containing ambiguous framing headers. |

### Client-Side Browser Security (SOP, CORS, XSS & CSRF)

* **Same-Origin Policy (SOP):** The browser's core isolation boundary. Two URLs share an **Origin** if and only if their exact `(scheme, host, port)` tuple matches (`https://app.example:443` != `http://app.example:80` != `https://api.app.example:443`). SOP blocks JavaScript on `https://evil.example` from reading DOM elements, `localStorage`, or HTTP responses from `https://bank.example`.
* **CORS (Cross-Origin Resource Sharing):** A controlled opt-in exception to SOP. A server explicitly returns `Access-Control-Allow-Origin: https://trusted.example` (and `Access-Control-Allow-Credentials: true` if cookies are permitted). *(Critical flaw: reflecting any client-supplied `Origin` header alongside `Allow-Credentials: true` disables SOP completely.)*
* **Cross-Site Scripting (XSS):** Injecting attacker-controlled JavaScript into `https://bank.example`'s DOM bypasses SOP entirely because the script executes *inside* the victim origin:
  * *Reflected XSS:* Untrusted input in a URL/form parameter is echoed unescaped in the immediate HTTP response.
  * *Stored XSS:* Malicious payload is saved in backend storage (e.g., a comment or profile bio) and executes in every visitor's browser.
  * *DOM-Based XSS:* Client-side JavaScript reads attacker-controlled sources (`location.hash`, `location.search`, `postMessage`) and writes them into executable sinks (`element.innerHTML`, `document.write()`, `eval()`).
  * **Defenses:** Context-aware output encoding (HTML body, HTML attribute, JS string, URL), `HttpOnly` cookies, and a strict nonce-based **Content Security Policy (`CSP`)** (`script-src 'nonce-<random>'; object-src 'none'; base-uri 'none'`).
* **Cross-Site Request Forgery (CSRF):** Tricks a victim's browser into issuing a state-changing request (e.g., changing email/password or transferring funds) to `bank.example` from `evil.example`—the browser automatically attaches `bank.example`'s cookies. Unlike XSS, the attacker cannot read the response, only trigger the action. **Defenses:** `SameSite=Lax`/`Strict` cookies + cryptographically random per-session anti-CSRF tokens validated on all state-changing endpoints.

---

## 7. Integrated Security: Vulnerability Chaining & Defense in Depth

Real-world compromises rarely stem from a single catastrophic flaw; instead, they chain multiple modest weaknesses across architectural layers to cross successive trust boundaries:

```text
Stage 1: Attack Surface Mapping
  |-- Enumerate listening services (`ss`/`nmap`), HTTP routes, virtual hosts, and binary mitigations (`checksec`).
  v
Stage 2: Information Disclosure (Breaking Confidentiality / ASLR)
  |-- Exploit Path Traversal, SQLi, SSRF, or a Format String leak to expose source code, API keys, or runtime pointers.
  v
Stage 3: Initial Execution Foothold (Network -> Unprivileged Service Account)
  |-- Combine leaked secrets/addresses with Command Injection, SSTI, Deserialization, or a ROP chain to run as `www-data`.
  v
Stage 4: Local Privilege Escalation (Service Account -> root)
  |-- Audit `id`, `sudo -l`, SUID/SGID binaries (`find / -perm -4000`), capabilities (`getcap -r /`), cron jobs, and localhost services.
  |-- Exploit confused-deputy file/command handling, TOCTOU, leaked file descriptors, or kernel/capability flaws to obtain `euid = 0`.
```

### Unifying Security Principles & Auditing Reference

Nearly every injection and memory-corruption bug—SQLi, XSS, Command Injection, SSTI, Stack Overflows, and Format Strings—shares a single root cause: **control/data confusion**, where untrusted data bytes are interpreted as executable control instructions. Secure systems layer independent defenses (**Defense in Depth**) so no single bug yields full compromise:

| Observed Surface / Anti-Pattern | Primary Vulnerabilities to Audit | Core Architectural Defense |
| :--- | :--- | :--- |
| **User input concatenated into queries, shells, templates, or HTML** | SQLi, OS Command Injection, SSTI, XSS | Parameterized queries, `shell=False` argument arrays, context variables, context-aware output encoding + `CSP`. |
| **Custom cryptography, ECB/CBC tokens, or `H(secret \|\| msg)`** | ECB CPA, CBC bit-flipping, Padding Oracle, Nonce reuse, Length Extension | AEAD (`AES-256-GCM` / `ChaCha20-Poly1305`), unique nonces, `HMAC-SHA256` with constant-time comparison, Argon2id for passwords. |
| **Plaintext LAN / unverified network services** | ARP spoofing (MitM), TCP session hijacking, DNS spoofing, credential sniffing | TLS 1.3 with strict X.509 certificate + hostname validation, SSH, DNSSEC/DoH, DAI. |
| **C/C++ binary parsing untrusted network or file input** | `checksec` gaps, stack/heap overflows, null-byte mismatches, format strings, UAF, integer overflows | Memory-safe languages (Rust) or full hardening (`ASLR`, `PIE`, `NX`, `Stack Canaries`, `Full RELRO`, `Safe-Linking`, `CET`). |
| **Privileged (`root`/SUID/CAP) local service or helper** | `ruid`/`euid` confusion, `PATH` hijacking, `access()`/`open()` TOCTOU, leaked FDs | Drop privileges early (`setresuid`), `O_NOFOLLOW`, `O_CLOEXEC`, `seccomp-bpf`, MAC (SELinux/AppArmor), Linux namespaces. |
