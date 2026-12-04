# SIMD and Floating Point, Performance Limits, Random Numbers and Timing

Covers: 4 Modern Instruction Sets and Floating Point · 5 Modern Instruction Sets and Floating Point (continued: SSE, AVX, performance metrics, tokens) · 6 Random Numbers, Serialising Instructions, Measuring Time

---

## Week 4 — Performance Limits, SSE and AVX

### Moore's Law
- **Moore's Law**: the number of transistors that fit on a given area of silicon **doubles roughly every two years**.
- Model (exponential growth):
$$T(Y) = n\,M_c^{\,Y}$$
  - $T$ = transistors after $Y$ years, $n$ = starting number, $M_c$ = growth factor per year.
- Take logs → straight line: $\ln T(Y) = \ln n + Y\ln M_c$.

**Worked example** — 3 × 10³ transistors at the start, 5.6 × 10⁹ transistors 44 years later:
- $Y=0$: $\ln(3\times10^3) = \ln n$ → $n = 3\times10^3$
- $Y=44$: $\ln(5.6\times10^9) = \ln n + 44\ln M_c$
$$M_c = e^{\frac{\ln(5.6\times10^9) - \ln(3\times10^3)}{44}} = e^{14.44/44} = e^{0.328} = 1.388 \text{ per year}$$
- Doubling time $Y_d$: $2 = 1.388^{Y_d}$ → $Y_d = \dfrac{\ln 2}{\ln 1.388} = \dfrac{0.693}{0.328} = $ **2.11 years** ✓ (matches "doubles every 2 years").
- Same method works for any exponential growth (e.g. an epidemic R value). Lesson: check claims by experiment and analysis.

### Why we can't just keep raising the clock speed
- **Processor–memory gap**: CPU speed grew much faster than DRAM speed, so the CPU spends more and more time waiting for memory → need **caches**.
- **Frequency/power wall**: above ≈ 3.5 GHz power use climbs steeply (dynamic power ∝ C·V²·f); CPUs are limited to ≈ 155 W of cooling. Record overclock ≈ 8.7 GHz needs extreme cooling.
- **Going parallel** (more cores, SIMD) is what keeps performance on the growth curve.

### Five ways to go faster
1. Raise the clock rate.
2. Improve the cooling.
3. Reduce dissipation — lower voltages.
4. **Do things in parallel.**
5. Better algorithms (e.g. quicksort, FFT).

- **Limit of parallelism**: 1 bricklayer builds a wall in 3 days, but 3 bricklayers can't do it in 1 day — the cement must set between courses. **Data dependencies** stop some work running in parallel.

### Measuring performance: FLOPS, MIPS and tokens
- **FLOPS** = floating-point operations per second. One FLOP = one add **or** multiply of single (32-bit) or double (64-bit) numbers, IEEE 754 compliant.
  - Example: GPU 4.6 TFLOP/s vs CPU 336 GFLOP/s → $4.6\times10^{12}/336\times10^9 = 13.7$ — GPU ≈ 14× faster (real-world speeds are lower for both).
- **IPS / MIPS** = instructions per second. **Problem**: on CISC CPUs instructions take different times, so MIPS depends on the **instruction mix**. Quoted figures are often **peak** rates on artificial code (few branches, no cache misses); real workloads are much lower.

**Worked example — estimating peak FLOPS from MIPS** (i7-3770K, 4 cores, 256-bit AVX):
- One 256-bit register holds 256/32 = **8 floats**; 4 cores → 8 × 4 = **32 float operations per instruction cycle**.
- Using the 7-zip benchmark rate of 21 000 MIPS: $32 \times 2.1\times10^{10} = 6.72\times10^{11}$ = **672 GFLOPS** — an over-estimate.
- (Using the peak integer figure of 106 924 MIPS gives $32\times1.069\times10^{11} \approx 3420$ GFLOPS — a far bigger over-estimate.)
- Measured: **153.5 GFLOPS** → $153.5\times10^9 / 106.9\times10^9 \approx 1.43$ FLOPs per instruction.
- Exam answer: *peak FLOPS = (floats per register) × (cores) × (instructions/s); real performance is much lower because of memory waits, branches and dependencies.*

### Tokens (AI workloads)
- **Token** = a unit of data processed by an AI model (piece of a word, image patch, sound chunk). Tokenisation reduces redundant data.
- Total tokens = measure of computation. **Time to first token** = latency.
- **Joules per token** = energy per token, including hardware, memory access and cooling overhead.
- Tokens are **data**, not hardware speed, so they don't convert directly to MIPS/FLOPS.
- Estimate: each parameter needs ≈ 1 multiply + 1 add per token:
$$\text{FLOPs per token (inference)} \approx 2 \times \text{parameters}$$
  - 7 billion parameters → $2 \times 7\times10^9 = 1.4\times10^{10}$ = **14 GFLOPs per token**. Training ≈ **6×** this.

### SIMD — the big idea
- **SIMD = Single Instruction, Multiple Data**: one instruction does the same operation on several numbers packed in one wide register at once (also called **vector processing**).
- Why it's faster: 4 (SSE) or 8 (AVX) floats are added in roughly the time of one, and there's only one instruction to fetch and decode.
- Evolution: **MMX** (64-bit, integers, shares the x87 registers) → **SSE** (128-bit XMM, floats) → SSE2 (integers + doubles, largely replaces MMX) → SSE3/SSSE3/SSE4.1/4.2 → **AVX** (256-bit YMM) → AVX2 (256-bit integers) → **AVX-512** (512-bit ZMM0–ZMM31).
- **MMX and x87 can't be mixed** (same physical registers). **x87 and SSE can** be mixed.

### SSE (Streaming SIMD Extensions)
- 8 × **128-bit XMM** registers (XMM0–7; 16 in x64). Each XMM can hold:
  - 4 × 32-bit floats (SSE1) · 2 × 64-bit doubles · 2 × 64-bit integers · 4 × 32-bit integers · 8 × 16-bit shorts · 16 × 8-bit bytes/chars
- **Packed** (…**ps** / …**pd**) = operate on **all** lanes in parallel. **Scalar** (…**ss** / …**sd**) = operate on the **lowest** lane only, top lanes unchanged.
- Name decoding: `add` + `p`acked/`s`calar + `s`ingle/`d`ouble → `addps` = add packed singles, `addsd` = add scalar double.

| Group | Key instructions |
|---|---|
| Arithmetic | addps/ss, subps/ss, mulps/ss, divps/ss, **rcpps** (1/x), **sqrtps**, **rsqrtps** (1/√x), maxps, minps |
| Integer (SSE on MMX) | pavgb/w (average), psadbw (sum of abs differences), pmaxsw/ub, pminsw/ub, pmulhuw |
| Logic | andps, andnps (AND NOT), orps, xorps |
| Compare | cmpxxps (xx = eq, lt, le, ne, nlt, nle, ord, unord), comiss/ucomiss (→ EFLAGS; ucomiss doesn't throw on quiet NaN) |
| Convert | cvtsi2ss (int→float), cvtss2si (float→int), cvtt… = **truncate** instead of round |
| Load/store | **movaps** (aligned 128), **movups** (unaligned 128), movss (one float), movhps/movlps (64-bit halves), **movntps** (non-temporal: write straight to memory, skip cache) |
| Shuffle | shufps, unpckhps, unpcklps |
| Cache control | prefetchT0/T1/T2/NTA (pull data into cache early), **sfence** (all earlier writes complete first) |
| State | fxsave/fxrstor (save/restore FPU+SSE state), ldmxcsr/stmxcsr (SSE control register) |

- **movaps vs movups**: movaps needs the address **16-byte aligned** (faster, crashes if not aligned); movups works with any address.

**Worked example — SSE add (C++ calling MASM):**
```asm
sse_add PROC C          ; RCX = &inputArray, RDX = &outputArray
  movups xmm0, [rcx]      ; floats 0-3  = 1, 2, 3, 4
  movups xmm1, [rcx+16]   ; floats 4-7  = 0, -1, -3, 20   (16 bytes = 4 floats on)
  addps  xmm1, xmm0       ; xmm1 = xmm1 + xmm0
  movups [rdx], xmm1      ; store
  RET
```
- Output: (1+0, 2−1, 3−3, 4+20) = **1, 1, 0, 24**.
- With `mulps` instead: (1×0, 2×−1, 3×−3, 4×20) = **0, −2, −9, 80**.

### AVX (Advanced Vector Extensions)
- **256-bit YMM** registers: 8 × 32-bit floats or 4 × 64-bit doubles. (Low 128 bits of YMMn = XMMn.)
- **Three-operand** format: `vaddps ymm0, ymm1, ymm2` (dest, src1, src2) — sources are **not overwritten**, unlike SSE's two-operand `addps xmm1, xmm0` (xmm1 is destroyed).
- Instructions = SSE names with a **v** prefix (movups → **vmovups**). Encoded with a **VEX** prefix.
- Each core has its own AVX registers.
- Extra AVX instructions: **vbroadcastss** (copy one value to every lane), vinsertf128/vextractf128 (replace/copy a 128-bit half), vmaskmovps (conditional move), vpermilps (in-lane shuffle), vperm2f128, **vzeroall** (zero all YMM), **vzeroupper** (zero top halves — avoids a slow penalty when switching back to SSE code), vaddsubps, vhaddps (horizontal add — adds neighbouring lanes in the same register).

**Worked example — AVX polynomial y = 2 + x²:**
```asm
.data
A dd 2.0,2.0,2.0,2.0,2.0,2.0,2.0,2.0    ; constant 2 stored 8 times (one per lane)
.code
avx_poly PROC C      ; RCX = &input, RDX = &output, R8 = array length (16)
loop1:
  vmovups ymm0, [rcx+r8*4-32]   ; load last 8 floats (4 bytes each; -32 = back 8 floats)
  vmulps  ymm1, ymm0, ymm0      ; x^2
  vmovups ymm0, [A]             ; eight 2.0s
  vaddps  ymm0, ymm0, ymm1      ; 2 + x^2
  vmovups [rdx+r8*4-32], ymm0   ; store
  sub r8, 8                     ; 8 floats done
  jg loop1                      ; repeat while > 0
  vzeroall
  RET
```
- Input {0,1,2,3,4,5,6,7, 8,9,−1,−2,−3,−4,−5,−6} → output {2, 3, 6, 11, 18, 27, 38, 51, 66, 83, 3, 6, 11, 18, 27, 38}.
- Works from the **end** of the array backwards: first pass R8 = 16 → address rcx + 64 − 32 = element 8; second pass R8 = 8 → element 0.
- **Bytes used by an array**: number of floats × 4 (e.g. `float inputArray[16]` = 64 bytes).

### Floating point: IEEE 754 *(beyond the slides — needed for exam questions)*
- A float is stored like scientific notation in binary:
$$\text{value} = (-1)^{S} \times 1.M \times 2^{E - \text{bias}}$$

| Format | Sign | Exponent | Mantissa | Bias |
|---|---|---|---|---|
| **Single / short real (float)** | 1 | 8 | 23 | **127** |
| Double / long real | 1 | 11 | 52 | 1023 |
| x87 extended | 1 | 15 | 64 (explicit 1) | 16383 |

- The leading 1 of the mantissa is **hidden** (not stored) in float/double.
- Special values: exponent all 0s = zero/denormal; exponent all 1s = infinity (mantissa 0) or NaN.

**Encoding steps (decimal → hex):**
1. Write the number in binary.
2. Normalise to 1.xxx × 2ᵉ.
3. Stored exponent = e + 127.
4. Mantissa = the bits after the point, padded to 23 bits.
5. Pack S | exponent | mantissa, group into hex.

**Worked example 1** — 31.0:
- 31 = 11111₂ = 1.1111 × 2⁴
- Exponent = 4 + 127 = 131 = 1000 0011
- Bits: 0 | 1000 0011 | 1111 0000… → 0100 0001 1111 1000 0000… = **41 F8 00 00** ✓

**Worked example 2** — 8.0:
- 8 = 1.0 × 2³ → exponent 130 = 1000 0010, mantissa all 0
- 0 | 1000 0010 | 000… → 0100 0001 0000 0000… = **41 00 00 00** ✓

**Worked example 3** — decode C0 D0 00 00:
- 1100 0000 1101 0000… → S = 1, exponent = 1000 0001 = 129 → e = 2, mantissa = 101 → 1.101₂ = 1.625
- Value = −1.625 × 4 = **−6.5**

### The x87 FPU *(beyond the slides — appears in exam questions)*
- The original floating-point co-processor, now built into the CPU. 8 × **80-bit** registers used as a **stack**: **ST(0)** is the top, then ST(1)…ST(7).
- **FLD x**: push x (everything else moves down one). **FSTP x**: store ST(0) to x and pop.
- **FADD/FMUL ST(0),ST(i)**: ST(0) = ST(0) op ST(i). **FSQRT**: ST(0) = √ST(0). **FINIT**: reset FPU. **FLDCW**: load control word (rounding mode, exception masks).

**Worked example** — A = 3, B = 9, C = 1, X = 2:

| Instruction | ST(0) | ST(1) | ST(2) | ST(3) |
|---|---|---|---|---|
| FLD X | 2 | | | |
| FMUL ST(0),ST(0) | 4 (X²) | | | |
| FLD A | 3 | 4 | | |
| FMUL ST(0),ST(1) | 12 (AX²) | 4 | | |
| FLD X | 2 | 12 | 4 | |
| FLD B | 9 | 2 | 12 | 4 |
| FMUL ST(0),ST(1) | 18 (BX) | 2 | 12 | 4 |
| FADD ST(0),ST(2) | 30 (BX + AX²) | 2 | 12 | 4 |
| FLD C | 1 | 30 | … | |
| FADD ST(0),ST(1) | 31 | 30 | … | |
| FSTP C | C = **31** | | | |

- Expression: $C = AX^2 + BX + C$ → 3·4 + 9·2 + 1 = **31**, stored as **41 F8 00 00** (see IEEE example 1).
- Second example: `FLD A (32) / FLD X (2) / FMUL / FSQRT / FSTP C` → √(32 × 2) = √64 = **8** = **41 00 00 00**.

---

## Week 5 — SSE and AVX Recap, Tokens

- Week 5 repeats the SSE/AVX material and performance metrics above, adding the **tokens / joules-per-token** section (see Week 4).
- Key distinctions to remember:

| | SSE | AVX | AVX-512 |
|---|---|---|---|
| Register | XMM, 128-bit | YMM, 256-bit | ZMM, 512-bit |
| Floats per register | 4 | 8 | 16 |
| Doubles per register | 2 | 4 | 8 |
| Operands | 2 (dest is also a source) | 3 (separate dest) | 3 |
| Prefix | none | v… | v… |

---

## Week 6 — Random Numbers, CPUID and the Time Stamp Counter

### Random number generators (RNG)
- An RNG produces numbers in [min, max] that look unpredictable:
  - each value **statistically independent** of the previous one,
  - **uniformly distributed** over the range,
  - the sequence is **unpredictable**.
- Uses: gambling, statistical sampling, simulation, games, **cryptography**.

| | **PRNG** (pseudo-random) | **TRNG** (true random) |
|---|---|---|
| Source | An algorithm | A physical process (noise, radioactive decay, dice) |
| Deterministic? | Yes — same **seed** → same sequence | No |
| Speed | Very fast | Slower |
| Repeatable | Yes (useful for testing) | No |
| Weakness | Predictable if the seed/algorithm is known; it eventually repeats | Possible **bias** (more 1s than 0s); lower data rate |
| x64 instruction | **RDRAND** | **RDSEED** |

### PRNG methods
- **Middle-square method**: square the number, take the middle 4 digits as the next number.
  - 6254² = 39 112 516 → **1125**; 1125² = 1 265 625 → **6562**; 6562² = 43 059 844 → **0598**; 0598² = 357 604 → **5760**…
  - Problem: quickly falls into short cycles or zero.
- **Shift register with feedback**: two taps of a shift register XORed and fed back in.
- **Simple XOR stream cipher** using the random stream: each block is XORed with the previous result.
  - M = 1011 0110, key K = 1010: C₁ = K ⊕ 1011 = **0001**; C₂ = C₁ ⊕ 0110 = **0111**.
  - Decrypt: M₁ = K ⊕ C₁ = 1011; M₂ = C₁ ⊕ C₂ = 0110 ✓ (XOR is its own inverse).

### Linear congruential generator (LCG)
$$x_{n+1} = (a\,x_n + c) \bmod m$$
- Example: a = 4·4321 + 1 = **17 285**, c = **5423**, m = **256** (8-bit; should really be 2¹⁶ = 65 536), seed = 128.

**Worked example — first values:**
- x₁ = (17 285 × 128 + 5423) mod 256 = 2 217 903 mod 256 = **175**
- x₂ = (17 285 × 175 + 5423) mod 256 = **26**
- Sequence: 128, 175, 26, 177, 36, 227, …

**Hull–Dobell theorem** — the LCG has the **full period m** (visits every value before repeating) when:
1. c and m are **relatively prime** (only common divisor is 1).
2. Every prime q that divides m also divides a − 1.
3. If 4 divides m, then 4 divides a − 1.
- Check: m = 256 = 2⁸; c = 5423 is odd ✓; a − 1 = 17 284 is divisible by 2 ✓ and by 4 ✓ → period = 256 ✓.

**How good is it?** (5000-sample test)

| Test | C/C++ rand() % 256 | LCG-8 |
|---|---|---|
| Mean (ideal 127.5) | 128.16 | 127.62 |
| Standard deviation (ideal ≈ 73.9) | 74.27 | 73.88 |
| Sequence 1,2,3 appears | Yes (at 916 978, …) | **Never** in 10 M tries |
| Repeats after | 16 777 216 (2²⁴) | **256** |

- Lesson: good mean/SD and a flat histogram **don't** prove randomness — the LCG-8 repeats every 256 values and can never produce certain patterns. Test for **patterns and repetition**, not just the distribution.

### True RNG and whitening
- **Entropy source**: randomness from a physical system — time between radioactive decays, amplified electrical noise thresholded by a comparator.
- **Von Neumann whitening (removes bias)**: read bits in pairs:
  - 00 or 11 → discard; **01 → 0**; **10 → 1**.
  - Example: 11 00 10 01 11 01 → X X **1 0** X **0** → output **1 0 0**.
  - Good: removes 0/1 bias. Bad: throws away at least half the bits (lower data rate).

### Intel's digital RNG (RDRAND / RDSEED)
- **Entropy source**: **thermal (Johnson–Nyquist) noise** in silicon, sampled at 3 GHz:
$$V_{rms} = \sqrt{4kTR\,\Delta f}$$
  - k = Boltzmann's constant 1.38 × 10⁻²³ J/K, T = temperature (K), R = resistance (Ω), Δf = bandwidth (Hz).
- **How the hardware makes a random bit**: an **RS-NOR latch** with Set and Reset tied together. Forcing both high then releasing puts it in a **metastable** state; thermal noise decides whether it falls to 0 or 1. A negative-feedback circuit nudges it back towards balance (toward 0 after a 1, and vice versa) so it doesn't drift.
- **Pipeline**: entropy source → **conditioner** (AES-based, cleans the bits) → two outputs:
  - **RDSEED** — from the **ENRNG** (enhanced non-deterministic RNG): seed-quality true random numbers.
  - **RDRAND** — from a **DRBG** (deterministic random bit generator) **re-seeded** from the conditioner: pseudo-random but very fast and frequently reseeded.
- Both set **CF = 1** if a valid number was returned; CF = 0 → not ready, retry.
- `rdrand rax` / `rdseed rax` return a 64-bit value in RAX.
- Exam answer: *RDSEED = true random seeds (slower); RDRAND = cryptographic-quality PRNG reseeded from the hardware entropy source (faster).*

### CPUID
- **CPUID** lets software ask the CPU what it supports (vendor, brand, cores, instruction sets).
- Put a "leaf" number in EAX (and sub-leaf in ECX), run `cpuid`; answers come back in EAX, EBX, ECX, EDX.
  - **RDSEED**: leaf 7, sub-leaf 0 → **EBX bit 18** (`test ebx,40000h`).
  - **RDRAND**: leaf 1 → **ECX bit 30**. AVX2: leaf 7 → EBX bit 5.
- Always **check before using** an instruction — an unsupported instruction causes an **invalid-opcode** exception.
- CPUID is a **serialising instruction**.

### Serialisation
- **Serialising instruction**: empties the store buffer and the out-of-order pipeline — every earlier instruction completes **before** any later one starts.
- Why it matters for timing: modern CPUs run instructions **out of order**, so without serialisation the timer could be read before the code you're measuring has finished.

### Time Stamp Counter (RDTSC / RDTSCP)
- A **64-bit counter incremented every clock cycle** since the CPU was powered on.
- `rdtsc` puts the low 32 bits in **EAX** and the high 32 bits in **EDX**. Combine:
```asm
rdtsc
shl rdx, 32     ; move high half up to bits 63-32
or  rax, rdx    ; RAX = full 64-bit count
ret
```
- **RDTSC**: not serialising. **RDTSCP**: waits for all earlier instructions to finish first (serialising) → more accurate end-point.
- Convert cycles to time: $t = \dfrac{\text{cycles}}{f_{clock}}$.
- **Clock cycle as a unit of time**: one tick of the CPU oscillator, $1/f$ (at 3.5 GHz = 0.286 ns).

**Cautions — why TSC time may differ from real time:**
1. The CPU **changes its clock speed** (turbo boost / throttling when hot) — but the TSC may tick at a fixed rate.
2. **Out-of-order execution** — instructions may run before/after the timer read.
3. The OS may **switch your thread to another core** (each core has its own counter) or interrupt it.
4. The counter can wrap: $2^{64} / 3.5\times10^9 \approx 5.3\times10^9$ s ≈ **167 years** (not a practical problem).

**Good testing practice:**
- Run in **Release** mode (Debug adds checking code).
- **Turn optimisation off** for the test code, or the compiler may delete a calculation whose result is unused.
- Set **affinity** to one core so the thread stays on one counter: `start /affinity 1 program.exe` (mask in binary: 1 = core 0, 2 = core 1, 7 = 1+2+4 = cores 0–2).
- Repeat many times and average; discard the first (cold-cache) run.

**Worked example — cycles per AVX add (3.5 GHz, 10 000 loop iterations):**
- 1 × `_mm256_add_ps` per loop: average **30 139** cycles → 3.01 cycles per loop → 3.01/3.5 GHz = **0.86 ns**
- 2 × `_mm256_add_ps` per loop: average **60 257** cycles
- Cost of one extra add: (60 257 − 30 139)/10 000 = **3.01 clocks per instruction**
- Peak throughput: each add does 8 float adds; 12 threads:
$$\frac{3.5\times10^9}{3} \times 8 \times 12 = 1.12\times10^{11} = \textbf{112 GFLOPS}$$

**Worked example — time for one line of code (exam style):**
- Loop of 4 000 000 iterations; with `E = m*(c*c)` → 115 000 000 cycles; without → 78 000 000 cycles; CPU 3.6 GHz.
- Extra cycles per iteration = (115 − 78) × 10⁶ / 4 × 10⁶ = **9.25 cycles**
- Time = 9.25 / 3.6 × 10⁹ = **2.57 ns**
- Exam answer: *time the loop with and without the line; the difference divided by the number of iterations is the cost of the line.*
