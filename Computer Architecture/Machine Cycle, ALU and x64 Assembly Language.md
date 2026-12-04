# Machine Cycle, ALU and x64 Assembly Language

Covers: 1 Advanced Computer Architectures (overview) · 2 The Machine Cycle · 3 x64 Assembly Language · 3a Jump Offsets

---

## Week 1 — Why Study Architecture

### Reasons to know how the hardware works
- **Faster code**: you know which instructions are slow (memory, branches) and which are fast (registers, SIMD).
- **Smaller code**: assembly can do the same job in far fewer bytes (a "Hello world" can be 20–30 bytes).
- **Understand the whole stack**: transistor → logic → CPU → machine code → compiler → OS.
- **Informed design decisions**: pick hardware for anything from a tiny IoT node (e.g. ESP32 microcontroller: dual-core 240 MHz, 520 KB SRAM, Wi-Fi/Bluetooth, ADC/DAC/I²C/PWM) to a data centre.

### Why we need performance AND low power
| Need performance | Need low power |
|---|---|
| Ever-bigger data sets | Battery life |
| AI / machine learning | Heat (thermal load, cooling cost) |
| Video, augmented reality | Environment / running cost |
| **Semantic gap** growing (high-level languages are far from machine code) | IoT / ubiquitous computing |

---

## Week 2 — The Machine Cycle

### Types of computer
- **Analogue computer**: signals are **continuous** (any value in a range). Op-amp circuits add, multiply, differentiate and integrate, so a circuit can *behave like* a differential equation (e.g. simulate projectile motion).
- **Digital computer**: signals are **discrete** — two values (e.g. 0 V = 0, 5 V = 1). Much easier to build: a switch only has to be "clearly on" or "clearly off", not accurate across a range.
- The **DEC (Digital Electronic Computer)** is by far the most common. Other ways to compute: mechanical, relay, valve, optical, DNA, neuromorphic, **quantum** (n bits hold *one* of 2ⁿ states; n qubits hold a *superposition* of all 2ⁿ states).

### Harvard vs von Neumann

| | **Harvard** | **von Neumann** |
|---|---|---|
| Memory | Separate memory + buses for **instructions** and **data** | **One** memory and bus for both |
| Speed | Can fetch an instruction and data at the same time | Instruction and data fetches compete for the bus (the "von Neumann bottleneck") |
| Telling code from data | Obvious (different memories) | Impossible to tell for sure just by looking at bytes |
| Example | PIC microcontroller, Arduino (ATmega) | Z80, x86 |

- **Modern x86 is von Neumann outside but Harvard-like inside**: separate L1 instruction and L1 data caches/pipelines.
- **Von Neumann organisation**: Memory (code + data) ↔ single bus ↔ CPU (ALU + Control + Clock) ↔ Input/Output.

### 8086 block diagram
- **BIU (Bus Interface Unit)**: sends out addresses, fetches instructions, reads/writes memory and ports. Holds segment registers (CS, DS, SS, ES) and IP.
- **EU (Execution Unit)**: decodes and executes instructions. Contains the **ALU**, control circuitry, general registers (AX, BX, CX, DX, SP, BP, SI, DI) and flags.
- **Instruction queue**: 6-byte **FIFO** kept full by the BIU so the EU doesn't wait for memory on every byte → an early form of **pipelining** (fetch overlaps execute).
- Conditional jumps and calls **break** the pipeline: the prefetched bytes are wrong and must be thrown away.

### The ALU
- The 8086 ALU can ADD, SUB, AND, OR, XOR, INC, DEC, complement and shift 16-bit numbers.
- **How it works**: inputs A and B go through **every** function circuit **in parallel**; a **multiplexer (MUX)** picks which result goes to the output using select lines S0 S1.

| S0 S1 | Output |
|---|---|
| 0 0 | A AND B |
| 0 1 | A OR B |
| 1 0 | A XOR B |
| 1 1 | A + B |

- **1-bit ALU** = an AND gate, OR gate, XOR gate and full adder, all fed A and B, into a 4-input MUX. A 2-bit ALU is two of these with the carry out of bit 0 fed into bit 1.
- **Multiplexer**: control line(s) choose which input reaches the output.

### Adders
- **Half adder**: Sum = A XOR B, Carry = A AND B. **Cannot take a carry in.**
- **Full adder**: two half adders + an OR gate for the carries → accepts carry in.
- **4-bit adder/subtractor**: 4 full adders in a chain (ripple carry). Each B bit goes through an XOR with the Add/Subtract line:
  - Add: B unchanged, carry-in = 0 → A + B.
  - Subtract: XOR inverts B, carry-in = 1 → A + (NOT B + 1) = A + (two's complement of B) = **A − B**.
- Exam answer: *subtraction is done by adding the two's complement, so the same adder hardware does both.*

### Latches and registers (D-type flip-flop)
- **RS flip-flop** = 1 bit of memory.
- **D-type latch, level triggered**: while Clk = 1, Q follows D; when Clk = 0, Q holds the last D.
- **D-type flip-flop, edge triggered**: D is copied to Q **only on the rising edge** of the clock; otherwise no change.
- **Register** = a row of D flip-flops (8, 16, 32, 64, 128… bits) sharing one clock. Each has a name and a job, e.g. **accumulator** (running total), **instruction pointer** (address of the current instruction).

### A simple 4-bit calculator (ALU + accumulator)
- Output of the ALU → **latch (accumulator)** → fed back into the ALU's A input. Data B comes from the instruction.
- **Falling clock edge**: the next instruction (S value + data B) is presented to the ALU.
- **Rising clock edge**: the ALU result is stored in the accumulator.

| S (hex) | S2 S1 S0 | Function |
|---|---|---|
| 0 | 000 | MOV A,N |
| 1 | 001 | AND A,B |
| 2 | 010 | OR A,B |
| 3 | 011 | XOR A,B |
| 4 | 100 | ADD A,B |
| 5 | 101 | Shift R A |
| 6 | 110 | Shift L A |
| 7 | 111 | NOP |

**Worked example — evaluate 5 − 3 (4-bit):**

| Assembly | Machine code | Accumulator |
|---|---|---|
| MOV A,3 | S=0, B=3 | 0011 = 3 |
| XOR A,15 | S=3, B=15 | 1100 = 12 (bits flipped) |
| ADD A,1 | S=4, B=1 | 1101 = 13 = −3 in two's complement |
| ADD A,5 | S=4, B=5 | 13 + 5 = 18 → 4 bits keep 0010 = **2** ✓ |

- **Turning it into a microprocessor**: add a **memory** holding the program (S, B pairs) and an **instruction pointer (IP)** register that counts up by 1 each clock (a binary counter) to point to the next line. **Adding to/subtracting from IP = a jump.**

### Buses
- **Address bus**: output from the CPU only; selects ("wakes up") one device/memory location.
- **Data bus**: **bidirectional**; carries data between CPU and device.
- **Control bus**: read/write, memory/IO request, clock — synchronises the transfer.

### Z80 architecture
- **Control unit**: runs fetch → decode → execute → read → write.
- **Register bank**: data and address registers. **ALU**: arithmetic and logic.

### The instruction cycle (Z80 example)
1. **Fetch (M1)**: PC → address bus, memory-read on control bus; memory puts the byte (the **opcode**) on the data bus → **instruction register**. PC + 1.
2. **Decode**: decoder generates control signals, selects registers, sets up the ALU.
3. **Read**: e.g. `LD H,146` (opcode 26h, then 92h = 146): the second byte is read from memory and loaded into H.
4. **Write**: e.g. write B to the address in IY — address on address bus, B on data bus, write request on control bus.
- A memory-to-memory instruction: M1 opcode fetch/decode (4 clocks) + M2 memory read (3) + M3 memory write (3) = **10 clock cycles**.
- General pattern: **fetch → decode → execute → store**, each taking 1 or more clock cycles.
- Floating-point add pipeline: **Check zero → Shift significand → Add → Normalise (CSAN)**.

---

## Week 3 — x64 Assembly Language

### Definitions
- **Machine code**: binary/hex instructions the CPU responds to directly.
- **Assembly language**: low-level language with a (nearly) **1:1** mapping to machine code instructions.
- **Byte code** (e.g. .NET CIL): looks like assembly but runs on a **virtual machine** (the CLR), not directly on the CPU.

| Assembly: pros | Assembly: cons |
|---|---|
| Very fast — no compiler/interpreter overhead | Unsuitable for complex problems — long, slow to write |
| Very small code | Not portable (tied to one CPU family) |
| Shows exactly what the CPU executes — great for debugging/optimising | Hard to read and maintain; easy to make memory errors |

### Instruction types
Binary arithmetic (add/sub) · Decimal arithmetic (BCD adjust) · Logical (AND/OR/shift) · Data transfer (mov) · Stack (push/pop) · Control transfer (jmp/call) · String · Input/Output (in/out) · Prefix (modifies other instructions) · System (CPU config) · Floating point (x87) · Extensions (MMX, SSE…, AVX, AES-NI).

### Registers
- 8086 general purpose: **AX, BX, CX, DX** — each splits into high and low bytes (AH/AL etc.). x86-32 extends to **EAX**, x64 to **RAX**. x64 adds **R8–R15**.
- **AL, AH, AX, EAX, RAX share the same bits** — like a **union** in C:
  - RAX = bits 63–0, EAX = bits 31–0, AX = bits 15–0, AH = bits 15–8, AL = bits 7–0.
  - e.g. RAX = 0xDEADBEEFCAFEFEED → EAX = 0xCAFEFEED, AX = 0xFEED, AH = 0xFE, AL = 0xED.

| Register | Name / job |
|---|---|
| RAX | **Accumulator** — arithmetic results, function return value |
| RBX | Base — general use / base address |
| RCX | Counter — loop count (`loop`, `rep`); 1st integer argument (Windows x64) |
| RDX | Data — I/O port number, high half of mul/div; 2nd argument (Windows x64) |
| RSI / RDI | **Source / Destination index** — string operations |
| RBP | **Base pointer** — base of the current stack frame |
| RSP | **Stack pointer** — top of the stack |
| RIP | **Instruction pointer** — address of the next instruction |
| RFLAGS | Flags — result status of the last calculation |

- Windows x64 calling convention (used in all the C++/MASM examples): **RCX, RDX, R8, R9** = 1st–4th arguments; **RAX** = return value.
- Other register sets: **x87** ST0–ST7 (80-bit), **MMX** MM0–7 (64-bit), **XMM** (128-bit SSE), **YMM** (256-bit AVX), **ZMM** (512-bit AVX-512), segment (CS DS SS ES FS GS), control (CR0–CR15), debug (DR0–DR15).

### The flag register

| Flag | Meaning |
|---|---|
| **CF** Carry | Carry/borrow out of the MSB — compares unsigned magnitude |
| **PF** Parity | Even number of 1s in low byte |
| **AF** Auxiliary carry | Carry out of bit 3 — for BCD |
| **ZF** Zero | Result was 0 |
| **SF** Sign | Copy of MSB of result (1 = negative) |
| **OF** Overflow | Signed result too big for the register |
| **TF** Trap | Single-step (debugging) |
| **IF** Interrupt enable | Allow maskable interrupts |
| **DF** Direction | String ops: 0 = SI/DI increase, 1 = decrease |

- Conditional flags: CF, PF, AF, ZF, SF, OF. Control flags: TF, IF, DF.

### Logical instructions
- **AND** (mask bits off), **OR** (set bits), **XOR** (flip bits; `xor rax,rax` = fastest way to zero), **NOT** (one's complement), **TEST** (AND but only sets flags).
- Bit ops: **BT** (bit test → CF), **BTC/BTR/BTS** (test then complement/reset/set), **BSF** (scan up from bit 0 for first 1), **BSR** (scan down from MSB), **POPCNT** (count 1s).
  - e.g. AX = 0001 0000 0000 0010: BSF gives **1**; BSR gives **12** (the highest set bit). *(Slide shows 3 for BSR — the bit position is 12.)*
- **BCD → ASCII**: `OR AL,30h` turns 9 (0000 1001) into 39h = 57 = '9'. Quicker than ADD. (ASCII '0'–'9' = 48–57, 'A' = 65, 'a' = 97, space = 32.)
- **Masking to split packed BCD**: AL = 1000 1001 (89 in BCD)
  - `MOV DL,AL / AND DL,00001111b` → DL = **9**
  - `MOV DH,AL / AND DH,11110000b / SHR DH,4` → DH = **8**

### Shifts and rotates
- **SHL/SAL**: shift left, 0 in at bit 0, bit 7 out to CF. = ×2.
- **SHR**: logical shift right, 0 in at the top. = unsigned ÷2.
- **SAR**: arithmetic shift right, **sign bit copied** in at the top. = signed ÷2.
- **ROL/ROR**: rotate — bit falling off one end comes back in the other end (and is copied to CF).
- **RCL/RCR**: rotate **through carry** — CF goes in, bit out goes to CF (9-bit rotate for a byte).
- **SHLD/SHRD**: double-precision shifts across two registers.

**Worked example** — AL = 1000 1001, CF = 0 before each:

| Instr | Result | CF |
|---|---|---|
| SHL/SAL AL,1 | 0001 0010 | 1 |
| SHR AL,1 | 0100 0100 | 1 |
| SAR AL,1 | 1100 0100 | 1 |
| ROL AL,1 | 0001 0011 | 1 |
| ROR AL,1 | 1100 0100 | 1 |
| RCL AL,1 | 0001 0010 | 1 |
| RCR AL,1 | 0100 0100 | 1 |

**Exam-style example** — RAX = 24 (0001 1000) before each:
- `shl rax,1` → 48 (×2)
- `or rax,31` → 0001 1000 OR 0001 1111 = **31**
- `xor rax,rax` → **0**

### Control transfer
- Normally IP increases automatically to the next instruction.
- **Branch** (jmp, jz, jc…): just changes IP.
- **Call**: **pushes the return address** on the stack, then changes IP. **ret** pops it back into IP.
- Jumps normally follow **CMP**: `cmp ax,bx` computes ax − bx, **sets flags, changes neither register**.

| Unsigned (use CF) | Signed (use SF, OF) |
|---|---|
| **JA** above: CF=0 and ZF=0 | **JG** greater: ZF=0 and SF=OF |
| **JAE** above/equal: CF=0 | **JGE**: SF=OF |
| **JB** below: CF=1 | **JL** less: SF≠OF |
| **JBE** below/equal: CF=1 or ZF=1 | **JLE**: ZF=1 or SF≠OF |

- Plus **JZ/JE** (ZF=1), **JNZ/JNE** (ZF=0), **JC** (CF=1), **JNC** (CF=0), **JCXZ/JRCXZ** (CX/RCX = 0), JO/JNO, JS/JNS, JP/JNP.
- Why two sets: "above/below" is for unsigned numbers, "greater/less" for signed. 1111 1111 is 255 (above 1) unsigned but −1 (less than 1) signed.

### Short and long jumps
- **Conditional jumps are short**: 1-byte signed offset → jump back **−128** or forward **+127** bytes.
- **Offset is counted from the byte AFTER the jump instruction** (IP has already moved on).
- **Unconditional JMP** can go further: short (1-byte offset), near/direct (±32 K in 16-bit, ±2 GB in x64), far (inter-segment), or via a register (`JMP AX` — dangerous, check it!).

### Loops
- **LOOP**: decrement CX, jump if CX ≠ 0 (the `for` loop of assembly; Z80 equivalent: `djnz`).
- **LOOPZ/LOOPE**: loop while ZF=1 and CX ≠ 0. **LOOPNZ/LOOPNE**: loop while ZF=0 and CX ≠ 0.
- **REP** prefix repeats a string instruction CX times.

### Delay loops — calculating N

$$C_T = C_0 + N \cdot C_{BK} - C_{CR}$$

- $C_T$ = total clock cycles wanted, $C_0$ = setup overhead, $C_{BK}$ = cycles per pass round the loop, $C_{CR}$ = cycles saved on the last pass (LOOP takes 17 cycles if it jumps, 5 if it doesn't → saves 12).
- Rearranged:
$$N = \frac{C_T - C_0 + 12}{C_{BK}}, \qquad C_T = \frac{T_{delay}}{T_{clock}}$$

**Worked example** — 2.5 µs delay on a 1 GHz CPU:
```
WASTE: MOV CX,N    ; 4   (C0 = 4)
       NOP         ; 3
       NOP         ; 3
       LOOP WASTE  ; 17 or 5   (CBK = 3+3+17 = 23)
```
- $T_{clock} = 10^{-9}$ s, $C_T = 2.5\times10^{-6} / 10^{-9} = 2500$ cycles
- $N = (2500 - 4 + 12)/23 = 2508/23 = 109.04 \approx$ **109** → `mov cx,109` (6Dh)
- **Longer delays**: nest loops. Work out the inner loop's delay first, then treat the whole inner loop as one instruction in the outer calculation.

**Worked example — speed test (nested loop):**
```
mov bx,30000     ; 4
back2: mov cx,30000 ; 4
back1: nop          ; 3
       loop back1   ; 17 or 5
       dec bx       ; 2
       jnz back2    ; 16 or 4
```
- Inner: $C_T = 4 + 30000(3+17) - 12 = 599{,}992$
- Outer: $C_T = 4 + 30000(599{,}992 + 2 + 16) - 12 \approx 1.8\times10^{10}$ cycles
- Program took 15 s → effective clock = $1.8\times10^{10}/15 = 1.2\times10^{9}$ = **1200 MHz**, but the CPU was rated at **300 MHz** → it is completing about **4 instructions per clock**. Reason: **pipelining + superscalar execution** (several execution units working at once), so the old "count the cycles" method underestimates modern CPUs.

### Data formats

| Type | Size | Range |
|---|---|---|
| unsigned char | 8 bit | 0 to 255 |
| unsigned int (16) | 16 bit | 0 to 65 535 |
| signed char | 8 bit | −128 to 127 |
| signed word | 16 bit | −32 768 to 32 767 |
| short int (32) | 32 bit | ≈ ±2.1 × 10⁹ |
| long int (64) | 64 bit | ≈ ±9.2 × 10¹⁸ |
| Packed BCD (x87) | 80 bit | 18 decimal digits, 2 digits per byte + sign |

- General: n-bit unsigned = 0 to $2^n-1$; n-bit two's complement = $-2^{n-1}$ to $2^{n-1}-1$.

### Two's complement
- **Why**: a separate sign bit would need different hardware for add and subtract. With two's complement **one adder does both** and there is only one zero.
- **How**: invert every bit, add 1. MSB = 1 means negative.

**Worked example — 120 − 65:**
- 120 = 0111 1000; 65 = 0100 0001
- Invert 65: 1011 1110; add 1: 1011 1111 (= −65)
- 0111 1000 + 1011 1111 = 1 0011 0111 → drop the carry → 0011 0111 = **55** ✓
- `neg ax` does the two's complement in one instruction (used to turn a negative number into |ax| before printing it with a '−').

### Strings
- Two formats: **null-terminated** (ends with byte 0 — the C way) or **length-prefixed** (first byte = length, rare).
- **SI = source, DI = destination**. `LEA SI,label` loads the address.
- **MOVSB**: copy byte [DS:SI] → [ES:DI]; then SI, DI ±1 (DF=0 → increase, DF=1 → decrease).
- **CMPSB**: compare [SI] with [DI], sets flags. Used with **REPE** (repeat while equal) / **REPNE** (repeat while not equal): `REPE CMPSB` then `JNE strings_not_equal`.
- Others: **LODS** (load into AL/AX…), **STOS** (store from AL/AX…), **SCAS** (scan for a value).

### Anatomy of an x64 instruction
Up to **15 bytes**, variable length. Fields in order:

| Field | Bytes | Job |
|---|---|---|
| **Prefixes** | 0–4 | Legacy: LOCK F0, REPNE F2, REP/REPE F3, segment override (2E CS, 36 SS, 3E DS, 26 ES, 64 FS, 65 GS), operand-size 66, address-size 67. **REX** 40–4F (x64) |
| VEX | 0, 2, 3 | AVX instructions |
| **Opcode** | 1–3 | The operation |
| **ModR/M** | 0–1 | Addressing mode + registers |
| **SIB** | 0–1 | Scale × Index + Base (complex addresses) |
| **Displacement** | 0, 1, 2, 4 | Constant added to the address |
| **Immediate** | 0, 1, 2, 4 (8 for mov r64) | Constant operand in the instruction |

- **REX prefix** = 0100 W R X B:
  - **W** = 1 → 64-bit operand size.
  - **R** = extra (4th) bit for ModR/M.reg; **X** = extra bit for SIB.index; **B** = extra bit for ModR/M.rm or SIB.base. These let you reach R8–R15.
- **ModR/M** = Mod (2 bits) | Reg (3 bits) | R/M (3 bits):
  - **Mod**: 11 = register (no memory); 00 = [reg] no displacement; 01 = [reg + disp8]; 10 = [reg + disp32].
  - **Reg**: a register, *or* extra opcode bits ("/digit").
  - **R/M**: a register or memory base. R/M = 100 → an SIB byte follows. Mod 00 + R/M 101 → RIP-relative disp32.
- **SIB** = Scale (2 bits: 00=×1, 01=×2, 10=×4, 11=×8) | Index (3) | Base (3). Base = 101 with Mod 00 → no base, disp32 instead.

**Register numbers (Intel encoding)** — 4th bit comes from REX:

| Code | 64 | 32 | 16 | 8 |
|---|---|---|---|---|
| 0000 | rax | eax | ax | al |
| 0001 | rcx | ecx | cx | cl |
| 0010 | rdx | edx | dx | dl |
| 0011 | rbx | ebx | bx | bl |
| 0100 | rsp | esp | sp | spl (ah without REX) |
| 0101 | rbp | ebp | bp | bpl (ch) |
| 0110 | rsi | esi | si | sil (dh) |
| 0111 | rdi | edi | di | dil (bh) |
| 1000–1111 | r8–r15 | r8d–r15d | r8w–r15w | r8b–r15b |

*(The slide lists rax, rbx, rcx, rdx in alphabetical order — the real encoding order is rax, rcx, rdx, rbx, as above. Use this order to decode.)*

**Worked example 1 (slide)** — `00007FF7408D1DA0  49 83 E8 08   sub r8,8`
- **49** = 0100 1001 → REX, W=1 (64-bit), B=1 (R/M register is r8–r15).
- **83** = opcode "group 1, r/m, imm8 (sign-extended)".
- **E8** = 11 101 000 → Mod 11 (register), Reg 101 = /5 = **SUB**, R/M 000 + REX.B → 1000 = **r8**.
- **08** = immediate 8.
- Length 4 → next instruction at ...1DA0 + 4 = **...1DA4**.

**Worked example 2 (exam style)** — `00007FF60F9B1B3E  48 8B 99 00 01 00 00   mov rbx,qword ptr [rcx+100h]`
- **[A] address** 00007FF60F9B1B3E, **48** = REX.W prefix (64-bit), **8B** = opcode MOV r64, r/m64, **99** = ModR/M = 10 011 001 → Mod 10 (disp32), Reg 011 = **rbx** (destination), R/M 001 = **rcx** (base).
- **00 01 00 00** = displacement, **little-endian** → 0x00000100.
- Meaning: read 8 bytes (**qword**) from memory at address RCX + 100h (**ptr [ ]** = treat the contents of the brackets as an address) into RBX.
- Length = 7 bytes → next instruction at 0x7FF60F9B1B3E + 7 = **0x7FF60F9B1B45**.

**Worked example 3 (exam style, SIB)** — `0000000000C31A74  48 8B 04 D5 00 C0 C3 00   mov rax,qword ptr [rdx*8+0C3C000h]`
- 48 REX.W · 8B MOV r64,r/m64 · **04** = 00 000 100 → Reg = rax, R/M 100 → SIB follows.
- **D5** = 11 010 101 → Scale ×8, Index 010 = rdx, Base 101 with Mod 00 → no base, disp32.
- **00 C0 C3 00** → 0x00C3C000.
- Length 8 → next instruction at 0xC31A74 + 8 = **0xC31A7C**.

### Addressing modes

| Mode | Where the operand is | Example |
|---|---|---|
| **Immediate** | Inside the instruction | `add eax,14` · `mov rax,10` |
| **Register** | In a register | `add r8b,al` · `mov ax,bx` |
| **Direct** | At a fixed memory address (label) | `mov rax,[variable]` |
| **Register indirect** | At the address held in a register | `mov ax,[bx]` |
| **Indexed / based (+displacement)** | Base + index × scale + displacement | `mov r8w,1234[8*rax+rcx]` = word at 8·rax + rcx + 1234 |
| **RIP-relative** (new in x64) | Relative to the current instruction pointer | `mov al,[rip]` — makes **position-independent code** easy |

- Size keywords tell the assembler how much memory to touch: **byte ptr** (8), **word ptr** (16), **dword ptr** (32), **qword ptr** (64), **xmmword ptr** (128).

### Using the disassembler
- `x++; x += 10;` compiles (speed or size optimisation) to a single `add` of 11 — the compiler combines them.
- Compilers prefer **ADD/SUB over INC/DEC**: INC/DEC only update *some* flags, which creates a **false dependency** on earlier flag-setting instructions and slows the pipeline. ADD/SUB overwrite all flags.

### Inline-assembly prime test (worked disassembly)
- Algorithm: divide testPrime by 2, 3, 4…; if any remainder is 0 → not prime; if testNum reaches testPrime → prime.
- `div ebx` → EAX = (EDX:EAX) / EBX, **remainder in EDX** (so EDX must be zeroed first).
- Offsets in the disassembly:
  - `00D11805  74 1E  je prime` → next byte 00D11807 + 1E = **00D11825** (prime label) ✓
  - `00D1181C  75 E1  jne retest` → next byte 00D1181E; target 00D117FF; 117FF − 1181E = −1F → two's complement **E1** ✓
  - `00D11823  EB 05  jmp over` → 00D11825 + 5 = **00D1182A** ✓

---

## Week 3a — Jump Offsets (offset sheet)

### Rule
- **Offset = target address − address of the byte after the jump.** Negative offsets are in two's complement.
- Quick counting method: start on the offset byte itself as **FF**, count back FF, FE, FD… or forward FF → 00, 01, 02… and stop on the **first byte of the target instruction**.
- −9 in hex: 9 = 0000 1001 → invert 1111 0110 → +1 = 1111 0111 = **F7**. (Or 256 − 9 = 247 = F7.)

### Worked example (from the sheet)
```
00B617D8  66 B8 0A 00   back2:  mov ax,10
00B617DC  90            back1:  nop
00B617DD  74 FD                 jz  back1
00B617DF  72 F7                 jc  back2
00B617E1  74 0B                 jz  frwrd2
00B617E3  EB 00                 jmp frwrd1
00B617E5  66 48         frwrd1: dec ax
00B617E7  66 BB 0A 00           mov bx,10
00B617EB  66 03 C3              add ax,bx
00B617EE  66 4B         frwrd2: dec bx
```
| Jump at | Next byte | Target | Offset |
|---|---|---|---|
| DD `jz back1` | DF | DC | DC − DF = −3 → **FD** |
| DF `jc back2` | E1 | D8 | D8 − E1 = −9 → **F7** |
| E1 `jz frwrd2` | E3 | EE | EE − E3 = **0B** (+11) |
| E3 `jmp frwrd1` | E5 | E5 | **00** |

- 66 = operand-size prefix (16-bit `ax` inside 32/64-bit code).
- Exam answer: *the offset is a signed byte measured from the instruction after the jump; backwards jumps are stored as two's complement.*
