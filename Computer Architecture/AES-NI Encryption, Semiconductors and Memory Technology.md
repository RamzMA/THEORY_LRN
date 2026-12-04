# AES-NI Encryption, Semiconductors and Memory Technology

Covers: 13 AES-NI Encryption · 14 Semiconductors — From Sand to Silicon, FETs and Memory

---

## Week 13 — AES-NI Encryption

### XOR as a cipher
- **XOR** truth table: 1⊕1 = 0, 1⊕0 = 1, 0⊕1 = 1, 0⊕0 = 0.
- Key property: **XOR is its own inverse** — (M ⊕ K) ⊕ K = M. The same operation encrypts and decrypts.

**Worked example — stream cipher with a PRNG key stream:**
- Sender and receiver use the **same seed** in the same PRNG (LCG: `seed = seed * 1103515245 + 12345; key = (seed >> 16) & 255`) → identical key bytes.

| | S | e | c | r | e | t |
|---|---|---|---|---|---|---|
| Message M | 53 | 65 | 63 | 72 | 65 | 74 |
| Key stream S | 8F | 61 | 06 | D8 | 7A | D9 |
| Cipher C = M ⊕ S | **DC** | **04** | **65** | **AA** | **1F** | **AD** |

- Check one: 53 ⊕ 8F = 0101 0011 ⊕ 1000 1111 = 1101 1100 = **DC** ✓
- Receiver: C ⊕ S = 53 65 63 72 65 74 = "Secret" ✓
- Weakness: anyone who knows the seed/algorithm can regenerate the key stream.

### Cipher Block Chaining (CBC)
- Message split into **blocks**. Each block is XORed with the **previous cipher block** before being encrypted, so identical message blocks give different cipher blocks.
- First block uses an **IV (initialisation vector / nonce — "number used once")** instead.
$$C_i = B(M_i \oplus C_{i-1}), \quad C_0 = IV$$
$$M_i = B^{-1}(C_i) \oplus C_{i-1}$$
- B = block encryption function (must be **reversible**).

**Worked example** — 4-bit blocks, IV = 1010, B = identity (does nothing) to show the chaining:
- M = 0110, 1111, 0000
- C₁ = IV ⊕ M₁ = 1010 ⊕ 0110 = **1100**
- C₂ = C₁ ⊕ M₂ = 1100 ⊕ 1111 = **0011**
- C₃ = C₂ ⊕ M₃ = 0011 ⊕ 0000 = **0011**
- Decrypt: M₁ = IV ⊕ C₁ = 0110 ✓; M₂ = C₁ ⊕ C₂ = 1111 ✓; M₃ = C₂ ⊕ C₃ = 0000 ✓

| | **ECB** (each block alone) *(beyond slides)* | **CBC** |
|---|---|---|
| Same plaintext block → | Same ciphertext block (patterns leak) | Different ciphertext |
| Needs IV | No | Yes |
| Encrypt in parallel | Yes | **No** — each block needs the previous cipher block |
| Decrypt in parallel | Yes | **Yes** — every C_{i−1} is already known |

### AES (Advanced Encryption Standard)
- **Block cipher**: 128-bit blocks, key 128 bits (10 rounds) — the version used here.
- One round of the block function B:
$$B = \text{AddRoundKey}(\text{MixColumns}(\text{SubBytes}(\text{ShiftRows}(\text{block}))), \text{key}_i)$$
  - **SubBytes**: replace each byte using the **S-box** lookup table (non-linear — the main source of confusion).
  - **ShiftRows**: rotate the rows of the 4×4 byte state by 0, 1, 2, 3 positions.
  - **MixColumns**: mix the 4 bytes in each column (spreads each byte's effect — diffusion).
  - **AddRoundKey**: XOR with the round key — no separate inverse needed (XOR undoes itself).
- **Every step has an inverse**, so applying the inverses in reverse order recovers the data.
- Full AES-128: XOR with key 0 → **9 normal rounds** → **1 last round without MixColumns** → **11 round keys** (key 0 + 10 expanded keys).

### The AES-NI instructions (x64)
All operate on 128-bit XMM registers.

| Instruction | Does |
|---|---|
| **AESENC** xmm1, xmm2 | One encryption round: ShiftRows → SubBytes → MixColumns → XOR round key |
| **AESENCLAST** | Final round: ShiftRows → SubBytes → XOR round key (**no MixColumns**) |
| **AESDEC** | One decryption round: InvShiftRows → InvSubBytes → InvMixColumns → XOR round key |
| **AESDECLAST** | Final decryption round (no InvMixColumns) |
| **AESKEYGENASSIST** xmm1, xmm2, imm8 | Helps make the next round key from the previous one (imm8 = RCON) |
| **AESIMC** | InvMixColumns on a round key — converts encryption keys 1–9 into the form AESDEC needs |

- Why two "last" instructions: the final round has no MixColumns step.
- Why AESIMC: decryption uses the "equivalent inverse cipher", which needs keys 1–9 passed through InvMixColumns first (keys 0 and 10 unchanged).

### Key expansion
- 1 key in → **11 round keys** out: K₁ = f(K₀), K₂ = f(K₁), … K₁₀ = f(K₉).
- Key split into four 32-bit words: X3 (most significant), X2, X1, X0 (least significant).
$$\text{AESKEYGENASSIST} \rightarrow [\,\text{RotWord}(\text{SubWord}(X3)) \oplus \text{RCON},\ \text{SubWord}(X3),\ \text{RotWord}(\text{SubWord}(X1)) \oplus \text{RCON},\ \text{SubWord}(X1)\,]$$
- **SubWord**: S-box each of the 4 bytes.
- **RotWord**: rotate the word right by one byte: [X₇₋₀, X₃₁₋₂₄, X₂₃₋₁₆, X₁₅₋₈] = `(X >> 8) | (X << 24)`.
- **RCON** (round constant) for rounds 1–10: **01, 02, 04, 08, 10, 20, 40, 80, 1B, 36** (= 1, 2, 4, 8, 16, 32, 64, 128, 27, 54). Doubles each round; after 80 it would overflow a byte, so it wraps using the AES polynomial → 1B, 36.

**Worked example — AESKEYGENASSIST xmm1, xmm0, 1**, key = 30D56A09 9B8239E3 A632947B 2866A12E (X3 X2 X1 X0):
1. **SubWord** via S-box (row = high nibble, column = low nibble):
   - X3 = 30 D5 6A 09 → S[30] = 04, S[D5] = 03, S[6A] = 02, S[09] = 01 → **04030201**
   - X1 = A6 32 94 7B → **24232221**
2. **RotWord**: 04030201 → **01040302**; 24232221 → **21242322**
3. **XOR RCON (1)**: 01040302 ⊕ 1 = **01040303**; 21242322 ⊕ 1 = **21242323**
4. Result xmm1 = **[01040303, 04030201, 21242323, 24232221]**

**Then the `expand` routine builds the new key:**
```asm
pshufd  xmm1, xmm1, 255   ; copy the top word (01040303) into all 4 lanes
vpslldq xmm2, xmm0, 4     ; shift old key left 4 bytes
pxor    xmm0, xmm2        ;   (3 shift+XOR steps = running XOR of the key words)
vpslldq xmm2, xmm0, 4
pxor    xmm0, xmm2
vpslldq xmm2, xmm0, 4
pxor    xmm0, xmm2
pxor    xmm0, xmm1        ; XOR with the keygen result
movdqa  [rdx], xmm0       ; store round key
add     rdx, 16           ; next slot (16 bytes = 128 bits)
```
- New round key 1 = **240765BC 14D20FB5 8F503656 2962A22D**.
- An older SSE version using `shufps xmm2,xmm0,16` and `shufps xmm2,xmm0,140` gives the **same result** — key-generation code can vary while being functionally identical.

### Packed integer instructions and shuffles
| Instruction | Does |
|---|---|
| **paddq** | Add as 2 × 64-bit |
| **paddd** | Add as 4 × 32-bit |
| **paddw** | Add as 8 × 16-bit |
| **paddb** | Add as 16 × 8-bit |
| **pxor** | Bitwise XOR of all 128 bits |
| **movdqa** | Move 128 bits (aligned) |

- **pshufd xmm0, xmm1, N** — each 2-bit field of N picks which **source** 32-bit word goes into that **destination** position (N₀ → lane 0 … N₃ → lane 3).
  - N = 255 = 11 11 11 11 → every lane = X3 (broadcast top word).
  - N = 240 = 11 11 00 00 → lanes 3,2 = X3; lanes 1,0 = X0 → [X3, X3, X0, X0].
  - N = 27 = 00 01 10 11 → [X0, X1, X2, X3] (reverses the order).
- **shufps xmm0, xmm1, N** — like pshufd but the **low two lanes come from the destination (xmm0)** and the **high two lanes from the source (xmm1)**.
  - N = 140 = 10 00 11 00 → lane 3 = src[2], lane 2 = src[0], lane 1 = dst[3], lane 0 = dst[0].
  - N = 16 = 00 01 00 00 → lane 3 = src[0], lane 2 = src[1], lane 1 = dst[0], lane 0 = dst[0].

### Encryption and decryption in assembly (CBC)
- Arguments: **RCX** = number of 16-byte blocks, **RDX** = text/cipher buffer, **R8** = 11 round keys, **R9** = IV/nonce.
- **Encrypt** (keys in xmm1–xmm11):
```asm
pxor   xmm0, [rdx+rax]   ; CBC: XOR plaintext with previous cipher (or IV)
pxor   xmm0, xmm1        ; round 0: XOR key 0
aesenc xmm0, xmm2        ; rounds 1-9 with keys 1-9
...
aesenc xmm0, xmm10
aesenclast xmm0, xmm11   ; round 10, key 10
movdqa [rdx+rax], xmm0   ; overwrite plaintext with cipher; xmm0 also chains to next block
add eax, 16
loop encrypt_blocks      ; RCX-- , repeat
```
- **Decrypt**: first convert keys 1–9 with **aesimc**; then `pxor` with key 10, `aesdec` with keys 9 → 1, `aesdeclast` with key 0, then XOR with the previous **cipher** block (or IV).

### Speed: C++ vs AES-NI assembly (same ≈ 5.8 MB file)

| | C++ (not optimised) | AES-NI ASM | Speed-up |
|---|---|---|---|
| Encrypt | 329.6 ms (17.5 MB/s) | 7.07 ms (817 MB/s) | **≈ 46×** |
| Decrypt | 554.6 ms (10.4 MB/s) | 1.41 ms (4109 MB/s) | **≈ 394×** |

- **Why AES-NI is so much faster**: each round (dozens of table lookups and shifts in C) becomes **one instruction** in dedicated hardware — also safer against cache-timing side channels (no lookup tables in memory).
- **Why decryption is faster than encryption with AES-NI**: in **CBC**, encrypting block i needs cipher block i−1 first → **strictly sequential**, so the AESENC pipeline can't overlap blocks. Decrypting only needs cipher blocks, which are all known up front → **independent blocks**, so the CPU can **pipeline several AESDECs at once** (out-of-order execution).
- Exam answer: *CBC encryption is serial (each block depends on the previous cipher block) but CBC decryption is parallel, so the pipelined AES hardware overlaps decryption rounds.*

---

## Week 14 — Semiconductors, Transistors and Memory

### Charge and atoms
- Two types of charge, **positive** and **negative**; charge is **conserved**; **like charges repel, unlike attract**.
- Atom: nucleus (protons + neutrons, ≈ 10⁻¹⁴ m) with electrons around it (atom ≈ 10⁻¹⁰ m = 0.1 nm, 0.1–0.5 nm wide).

| Particle | Mass | Charge |
|---|---|---|
| Proton | 1 AMU | +e |
| Neutron | 1 AMU | 0 |
| Electron | 1/1836 AMU | −e |

- Electrons sit in **discrete energy levels**. Scale: red light 600 nm, deep UV lithography 193 nm, **EUV 13.5 nm** (used to print the smallest chip features).

### Covalent bonds and semiconductors
- **Covalent bond**: atoms **share** electrons to reach a stable shell (2, 8, 8, 18…). e.g. F₂ — each fluorine shares one electron to get 8.
- **Silicon**: 14 electrons, **valence 4** → bonds to 4 neighbours to make a stable 8.
- **Intrinsic (pure) silicon**: every electron is locked in a bond → **very poor conductor** at low temperature.
- **Heat** frees some electrons → **conduction electrons**; each leaves a **hole**, which moves like a **positive charge**. Bound electrons = **valence electrons**.

### Doping

| | **N-type** | **P-type** |
|---|---|---|
| Dopant | **Phosphorus** (valence **5**) | **Boron** (valence **3**) |
| Gives | Extra **electrons** (negative carriers) | Extra **holes** (positive carriers) |
| Conductivity | Good | Good |

- Intrinsic = equal electrons and holes → poor conductor.

### Band theory
- Single atoms → discrete energy **levels**; in a solid crystal these spread into **bands**.
- **Valence band** (bound electrons) and **conduction band** (free electrons), separated by a **band gap**.

| | Band gap | Conducts? |
|---|---|---|
| **Insulator** | Large | Needs a lot of energy to free an electron |
| **Conductor** | None (bands overlap) | Very easily |
| **Semiconductor** | **≈ 1 eV** (Si ≈ 1.1 eV) | When heated or doped |

### The PN junction diode
- Formed where N-type meets P-type. Electrons and holes cross the junction and **recombine** → a thin region with no free carriers = **depletion region** (non-conducting).
- **Forward bias** (+ to P, − to N): positive terminal pushes holes, negative pushes electrons towards the junction → depletion region **disappears** → current flows (once above ≈ 0.6–0.7 V for silicon).
- **Reverse bias** (+ to N, − to P): carriers pulled **away** → depletion region **widens** → no current.
- **I–V curve**: almost zero current in reverse; current rises sharply above the forward threshold.
- **Uses**: **rectification** (AC → DC), **circuit protection** (reverse polarity, over-voltage, flyback), **logic** (diode OR gate).

### MOSFET (n-channel)
- **MOS** = Metal–Oxide–Semiconductor; **FET** = Field-Effect Transistor. Three terminals: **source, gate, drain**. Built on one face of the wafer (**planar** technology).
- n+ source and drain regions in a **p-type** substrate; the gate is metal (or polysilicon) separated from the silicon by a thin **insulating oxide (SiO₂)**.
- **Gate 0 V → OFF**: between source and drain there's p-type material; no free electrons in the channel → no current.
- **Gate +V → ON**: the gate's electric field **attracts electrons and repels holes** under it → an n-type **channel** forms → current flows source → drain.
- **p-channel** MOSFET: the opposite — turns **on when the gate is low**.

### CMOS inverter
- **CMOS = Complementary MOS**: a **p-channel** FET (to +5 V) on top of an **n-channel** FET (to 0 V) in a "totem pole", gates tied together = input.
  - Input **high** → n-channel on, p-channel off → output pulled to **0 V**.
  - Input **low** → p-channel on, n-channel off → output pulled to **5 V**.
- **Why CMOS is used everywhere**: one transistor is always off, so there's **no current path** from 5 V to 0 V in either steady state, and the gate is insulated → power is used **only while switching**.

### Making silicon wafers
1. **Extraction**: silica sand (SiO₂) heated to ≈ 2000 °C with carbon → impure silicon. (SiO₂ + C → Si + CO₂ as on the slide; commercially SiO₂ + 2C → Si + 2CO.)
2. **Purification**: react with hydrogen chloride → liquid **trichlorosilane**: Si + 3HCl → HSiCl₃ + H₂; **distil** it (removes impurities).
3. **Reforming**: heat pure trichlorosilane with hydrogen at ≈ 1000 °C: HSiCl₃ + H₂ → Si + 3HCl → very pure Si. *(Slide versions of these two equations don't balance — these do.)*
4. **Czochralski process**: melt Si in a quartz crucible; dip a perfect **seed crystal** on a rod; slowly pull it out while rotating → a single-crystal cylinder (**boule**, ≈ 300 mm diameter).
5. Slice the boule into **wafers**; polish (chemical + mechanical).

### Photolithography (building a chip)
1. Heat the wafer in oxygen → layer of **SiO₂** grows.
2. Spin on a thin layer of **photoresist**.
3. Shine light through a **mask**; exposed resist becomes soluble and is washed away.
4. **Hydrofluoric acid** etches the exposed SiO₂: SiO₂ + 4HF → SiF₄ + 2H₂O.
5. Heat with **boron or phosphorus** → dopes the silicon through the holes.
6. **Repeat** grow → mask → etch → dope many times to build transistors on one side of the wafer (**planar** process).

### Memory hierarchy
- Goal: combine the **fastest, most reliable, most durable and cheapest** storage. Small fast memory near the CPU, big slow memory further away.

| Level | Location | Capacity | Access by | Latency | Volatile? |
|---|---|---|---|---|---|
| Registers | On CPU | Bytes | Instruction | 0.5 ns | Yes |
| Cache | On/near CPU | MB | Address | 1 ns L1, 2 ns L2, 10 ns L3 | Yes |
| Main memory | Motherboard | GB | Address | 50 ns | Yes |
| Disk | In case | TB | Interface | 0.1 ms SSD, 10 ms mechanical | No |
| DVD | In/out of case | GB | Interface | 100 ms | No |

- **Latency** = time to get the **first** byte. Disks/DVDs can still have high **transfer rates** once started.
- Characteristics to compare memory: **location, capacity, access method, speed, volatility**.

### Static vs dynamic RAM

| | **SRAM** | **DRAM** |
|---|---|---|
| Cell | **Flip-flop**, 6 (up to 8) FETs per bit | **1 FET + 1 capacitor** per bit (charge on a capacitor/FET gate) |
| Speed | Very fast (≈ 2–10 ns) | Slower (≈ 60–100 ns) |
| Density / cost | Low density, expensive | **High density, cheap** |
| Refresh | **None** (holds while powered) | **Must be refreshed** (re-read and rewritten) about every **2 ms** — capacitor charge leaks |
| Power | Some leakage | No dissipation when not accessed (but refresh costs power) |
| Volatile | Yes | Yes |
| Use | **Caches**, registers | **Main memory** |

- Same silicon area → DRAM holds ≈ 3× more (slide: ≈ 2 MB SRAM vs ≈ 6 MB DRAM per mm²).

### How DRAM is accessed
- Memory cells form a grid of **rows** and **columns**. The address is **split in two halves** sent one after the other on the same pins:
  - **RAS (Row Address Strobe/Select)** first → selects a whole row; every cell in that row is read into the **sense amplifiers**.
  - **CAS (Column Address Strobe/Select)** after → selects the column (bit) within that row.
- **Read**: the selected cell's data is output **and written back** (reading a capacitor destroys its charge).
- **Write**: new data written into the cell.
- **Refresh**: every row re-read and rewritten every 2 ms, using RAS (and CAS) cycles.
- A cell must be **pre-charged** before the next access → the full **cycle time** (≈ 100 ns) is about **twice the access time** (≈ 50–70 ns). The CPU inserts **wait states** while waiting.
- A CPU using DRAM must: split the address, set read/write, and refresh every row every 2 ms → done by a dedicated **memory controller**.

### Memory modules
- **DIP** = dual in-line package (single chip). **SIMM** = single in-line memory module. **DIMM** = dual in-line memory module (separate contacts on both sides).
- **DDR SDRAM** (Double Data Rate Synchronous DRAM, e.g. DDR4, DDR5): transfers data on **both the rising and falling clock edges** → twice the data per clock. 8 chips × 8 bits in parallel → **64-bit data bus**. e.g. DDR4-3200 ≈ 3200 MT/s.

### Flash memory
- Like a MOSFET with an extra **floating gate / charge-storage layer** inside the oxide, under the control gate.
- Charge trapped on the floating gate changes the voltage needed to turn the transistor on → stores a 1 or 0 **without power** (**non-volatile**).
- Used in SSDs and USB drives (**NAND flash**). Can store more than one bit per cell by holding different charge levels.
