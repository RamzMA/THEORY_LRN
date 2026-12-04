# Arduino Interfacing and ADCs, Hardware Protection, Interrupts

Covers: 10 Arduino Microcontroller Interfacing · 11 Hardware Protection Mechanisms · 12 Interrupts — Event-Driven Software

---

## Week 10 — Microcontroller Interfacing, DACs and ADCs

### CPU pins and buses
- A CPU (e.g. Z80) has pins for **power**, **address bus**, **data bus**, **control/synchronisation** (read/write, memory or I/O request, clock) and **interrupts**.
- The 8086 **multiplexes** address and data on the same pins → needs a 4-clock memory cycle (slower than separate buses, but fewer pins).

### Address decoding
- Every device shares the address and data buses, and each has its own address. When **its** address is on the address bus, the device connects to the data bus.
- An **address decoder** = an AND gate fed by the address lines (inverted where the bit should be 0). Its output goes high only for one address.
- **Worked example**: port 0x378 = **0000 0011 0111 1000** → A3, A4, A5, A6, A8, A9 must be 1, all other lines 0 → AND output high only for 0x378.

### Bus contention and tri-state outputs
- **Contention**: two outputs connected together driving different values (one high, one low). At best → garbage data; at worst (CMOS) → a large current flows and damages the chips.
- **Address bus** = one-way (CPU drives, everyone listens) → no problem. **Data bus** = two-way → needs a way for devices to "let go" of the bus.

| Solution | How | Pros | Cons |
|---|---|---|---|
| **Current-sinking (open-collector/drain)** | Outputs can only pull **low**; a resistor pulls the line high. Outputs are effectively **wired-together** | Contention can't cause damage (resistor limits current) | **Slow** (no active pull-high), **wastes power** |
| **Tri-state** | Extra control line → 3 states: **high, low, disconnected** (high impedance) | Fast, no contention when only one device is enabled | Needs control logic |

- Exam answer: *tri-state buffers let only the addressed device drive the data bus; all others are in a high-impedance (disconnected) state, preventing contention.*

### Input and output ports
- **Input port**: address decoder output AND I/O request AND read → enables **8 tri-state buffers** → device's data goes onto the data bus.
  - `IN AL,DX` / `IN AL,port` — read a byte/word/dword from a port into the accumulator.
- **Output port**: address decoder output AND I/O request AND write → clocks **8 D-type flip-flops** → the CPU's data is **latched** and held on the outputs.
  - `OUT DX,AL` / `OUT port,AL` — write the accumulator to a port.

### ATmega328 (Arduino Uno's microcontroller)
- **Microcontroller** = CPU + memory + I/O on one chip → no external address/data buses; the pins are used for digital and analogue I/O.
- Each 8-bit port (B, C, D) has three registers:
  - **DDR** (data direction register): **0 = input, 1 = output** (`pinMode`).
  - **PORT**: value to output (1 = high, 0 = low) (`digitalWrite`).
  - **PIN**: value read from the input pins (`digitalRead`).
- Spec *(beyond slides)*: **8-bit** AVR CPU, **16 MHz**, **32 KB flash** (program), 2 KB SRAM, 1 KB EEPROM, 14 digital I/O (6 PWM), **6 analogue inputs** (A0–A5, 10-bit ADC). A0–A5 can also be used as **digital** pins.

### ADC, DAC and DSP
- **ADC (analogue-to-digital converter)**: turns a continuous voltage (e.g. 0–5 V from a potentiometer) into a number.
- **DAC (digital-to-analogue converter)**: turns a number into a voltage (e.g. bulb brightness, motor speed).
- **DSP (digital signal processing)**: ADC → microprocessor calculation (filter, frequency shift…) → DAC → amplifier. E.g. guitar effects on a sound card.

### PWM *(beyond slides — exam asks it)*
- **Pulse-width modulation**: a digital pin switches fully on/off very fast; the **duty cycle** (% of time high) sets the **average** voltage.
$$V_{avg} = \text{duty cycle} \times V_{high}$$
- Arduino `analogWrite(pin, 0–255)`: 0 = always off, 255 = always on, 128 ≈ 50 % ≈ 2.5 V average. Used for motor speed and LED brightness — it's a "fake DAC" (the motor/eye averages the pulses).

### DACs

| | **Binary-weighted resistor DAC** | **R-2R ladder DAC** |
|---|---|---|
| Resistors | One per bit, each double the last (100, 200, 400, 800 Ω) | Only **two values**: R and 2R |
| How | Each bit switches a current i, i/2, i/4, i/8 into an op-amp that sums them | Ladder halves the current at each node |
| Problem | 12-bit needs a 2048 : 1 range of resistances, all accurate to better than 1 part in 4096 — very hard to make | Harder to analyse |
| Use | Simple, some video generators | **Almost all DACs** |

- **DAC errors**: ideal error is ±½ LSB. Common faults: **non-monotonic** (output goes *down* when the code goes up) and **non-linear**.

### ADC types

| Type | How it works | Cycles for n bits | Use |
|---|---|---|---|
| **Up/down counter (tracking)** | Counter drives a DAC; comparator says "count up" or "count down" until DAC output = input | Up to **2ⁿ** (16-bit: up to 65 535) | Slow, rarely used |
| **Successive approximation (SAR)** | Binary search: set MSB = 1; if DAC > input clear it, else keep it; repeat down to LSB | **n** (12-bit: 12, 16-bit: 16) | Common — audio rates, **Arduino** |
| **Flash (parallel)** | Input fed to **2ⁿ − 1 comparators** at once (equally spaced reference voltages); priority encoder gives the code | **1** | Fastest — video frame grabbers; hard beyond 8 bits (255 comparators) |

**Worked example — SAR, 3-bit, 0–8 V range, input 5.3 V:**
- Try 100 (4 V): 4 < 5.3 → keep 1
- Try 110 (6 V): 6 > 5.3 → clear → 100
- Try 101 (5 V): 5 < 5.3 → keep → **101** (= 5) in 3 cycles

### Op-amps in feedback
- **Unity-gain buffer**: Vout = Vin (output fed straight back to −input).
- **Non-inverting amplifier**: $G = 1 + \dfrac{R_f}{R_{in}}$ → 9 kΩ and 1 kΩ: G = 1 + 9 = **×10**.
- **Inverting amplifier**: $G = -\dfrac{R_f}{R_{in}}$ → 1 kΩ / 1 kΩ: **×−1** (needs 10 kΩ / 1 kΩ for ×−10).
- Feedback: part of the output is fed back to the inverting input; the op-amp adjusts its output until the two inputs are equal (closed-loop control).

### Unipolar vs bipolar inputs
- **Unipolar**: one sign only (e.g. 0 to +5 V) — temperature, light intensity.
- **Bipolar**: positive and negative (e.g. −5 to +5 V) — audio.
- Choosing the right one uses the ADC's **full dynamic range**. If unsure, use bipolar.

### Conversion time and maximum input frequency
- Conversion time = clock cycles ÷ clock rate.
  - Arduino (slide): 13 cycles at 16 MHz → 13/16 000 000 = **0.8 µs**.
  - AD574: 14 cycles at 4 MHz → 14/4 000 000 = **3.5 µs**.
- **Without a sample-and-hold**, the input must not change by more than **1 LSB** while the conversion runs, or the result is wrong.
- For a full-scale triangle/saw wave the signal rises through all 2ⁿ codes in half a period:
$$f_{max} = \frac{1}{2 \times 2^n \times t_{conv}}$$
- **Worked example (AD574, 12-bit)**: 3.5 µs × 4096 = 14.3 ms per half period → $f = 1/(2 \times 0.0143) \approx$ **35 Hz**. *(The slide writes the conversion time as 35 µs and quotes ≈ 30 Hz; using 3.5 µs the answer is ≈ 35 Hz.)*
- **Worked example (10-bit ADC, 1 MHz clock, 13 cycles)**: 13 µs → $f = 1/(2 \times 1024 \times 13\times10^{-6}) =$ **37.6 Hz**.
- Real signals (sine waves) change fastest at zero crossing → the true limit is lower still.

### Sample-and-hold amplifier
- A switch + capacitor in front of the ADC. **Switch closed**: output tracks the input. **Switch open**: the capacitor **holds** the last value steady while the ADC converts.
- Removes the 1-LSB limit above → allows much higher input frequencies (up to the Nyquist limit). The held value slowly **droops** as the capacitor leaks.

### Nyquist sampling and aliasing
- **Nyquist/Shannon**: to reconstruct a signal perfectly, sample at **at least twice** its highest frequency component.
$$f_s \geq 2 f_{max}$$
- **Aliasing**: sampling too slowly makes a high frequency look like a false lower frequency.
- **Anti-aliasing filter**: a **low-pass filter before the ADC** removes frequencies above $f_s/2$.
  - Simple RC filter cut-off: $f_c = \dfrac{1}{2\pi RC}$ *(slide shows 1/2RC)*.
  - A single RC stage rolls off at **6 dB/octave** — amplitude **halves** for each doubling of frequency above cut-off *(slide says 3 dB; halving the amplitude is 6 dB)*.
  - **Never** try to remove aliasing with a digital filter after the ADC — once aliased, the false frequency is indistinguishable from a real one. Too late.

### Calibration
- **From the datasheet (absolute)** — straight line through two known points:
$$y - y_1 = \frac{y_2 - y_1}{x_2 - x_1}(x - x_1)$$
  - 12-bit bipolar −5 V to +5 V, codes 0–4095:
$$V = \frac{10}{4095}\,x - 5$$
  - **Worked example**: code 2048 → 10 × 2048/4095 − 5 = **0.0012 V ≈ 0 V** ✓; code 4095 → +5 V; code 0 → −5 V.
- **By experiment** — measure two known voltages V₁, V₂, record codes C₁, C₂:
$$V_{measured} = \frac{V_2 - V_1}{C_2 - C_1}(C_{input} - C_1) + V_1$$
  - Better: many points + **least squares** to fit slope and intercept.
  - Light sensor example: cover the detector (dark reading) and expose to the brightest light expected → removes dark current / background light.
- **Arduino `map()`**: `map(x, 0, 1023, 0, 255)` = x × 255/1023 using **integer** maths (drops the fraction).
  - Slider at 50 % on a 10-bit ADC → code ≈ **511–512**.
  - ADC 300 → map to 0–255 → 300 × 255/1023 = 74.8 → **74**.

### Noise
- **Noise** = any unwanted signal. Two types:
  - **Inherent**: part of the system, always present, can only be minimised.
  - **Interference**: from outside (pickup), can be removed.

| Inherent noise | Cause | Notes |
|---|---|---|
| **Shot noise** | Current = individual electrons arriving randomly (**Poisson** statistics) | Relative noise $=\sqrt{N}/N = 1/\sqrt{N}$ → avoid very small currents |
| **Johnson (thermal) noise** | Random thermal vibration of electrons in a resistor | $V_{rms} = \sqrt{4kTR\Delta f}$ — rises with temperature, resistance, bandwidth |
| **Flicker (1/f) noise** | Slow fluctuations, grows at low frequency, not well understood | Problem in DC amplifiers; shot noise dominates above ≈ 100 Hz. Metal-film resistors (0.1 µV/V) beat carbon (0.2 µV/V) |

- **Shot noise worked example**: N = 100 → √100 = 10 → **10 %**; N = 1000 → 33 → **3.3 %**; N = 10 000 → 100 → **1 %**.
- **Interference**: EM induction / RF pickup (fix: **shielding** — metal box, earthed), **ground loops**.
- Any deviation of the system from its predicted response can also be treated as noise.

### Averaging to reduce noise
$$\sigma_{N} = \frac{\sigma_1}{\sqrt{N}} \quad\Rightarrow\quad N = \left(\frac{\sigma_1}{\sigma_{target}}\right)^2$$
- Averaging N samples reduces random error by √N (100 samples → error ÷ 10).
- **Worked example**: σ = 16, want σ = 1 → N = 16² = **256** samples. σ = 15 → **225**.
- You **can** average below 1 LSB — if there is some noise, it "dithers" the reading across neighbouring codes, and the average lands between them. (With no noise at all, every reading is identical and averaging can't help.)

### Driving a load (relay/motor)
- An Arduino/TTL pin can only supply a few mA → use a transistor to switch a bigger current.
- **Worked example**: 5 V through a 4.7 kΩ base resistor → I_B ≈ 5/4700 ≈ **1 mA**; TIP122 (Darlington) gain ≈ 10 000 → could pass ≈ 10 A, so a **5 A** maximum load is easily reached.
- The **diode (1N4001) across the relay coil** *(beyond slides)*: when the transistor switches off, the coil produces a big reverse voltage spike (back-EMF); the flyback diode short-circuits it and protects the transistor.
- Separate supplies for logic (+5 V Vcc 1) and load (+5 V Vcc 2) stop motor noise affecting the logic.

---

## Week 11 — Hardware Protection Mechanisms

### Boot sequence
1. **Power on** — CPU starts running.
2. **Firmware** wakes up — **BIOS** (Basic Input/Output System) or **UEFI** (Unified Extensible Firmware Interface). Firmware = software stored on the motherboard.
3. **POST** (Power-On Self-Test) — checks essential hardware: memory, keyboard, display.
4. **Boot device search** — finds a bootable disk/USB.
5. **Bootloader** — firmware hands control to the bootloader on the disk.
6. **Operating system** — bootloader loads the **kernel** into RAM.
7. **Device drivers, then applications** — desktop starts.
- "Booting" comes from "pulling yourself up by your bootstraps" — each stage loads a bigger one.

### Bootloaders
- **GRUB** (Linux), **Windows Boot Manager**, **systemd-boot** (UEFI), **Syslinux** (USB drives), legacy **MBR** boot code.
- **Legacy MBR boot**: BIOS loads the **first 512 bytes of sector 0** to address **0x7C00** and runs it in 16-bit real mode. The last two bytes must be the **boot signature 55 AA** (`dw 0xAA55` stored little-endian).
```asm
bits 16
org 0x7c00
boot:  mov si, hello
       mov ah, 0x0e        ; BIOS teletype output
.loop: lodsb               ; al = [si], si++
       or al, al           ; end of string (0)?
       jz halt
       int 0x10            ; BIOS video interrupt prints AL
       jmp .loop
halt:  cli
       hlt
hello: db "Hello world", 0
times 510 - ($-$$) db 0    ; pad to 510 bytes
dw 0xaa55                  ; boot signature
```
- Build/run: `nasm -f bin boot.asm -o boot.bin` then `qemu-system-x86_64 -fda boot.bin`. **QEMU** = open-source machine emulator/virtualiser — safe for studying bootloaders.
- Tools that write a bootloader to a disk/USB *(beyond slides)*: GRUB-install, Rufus, `dd`.

### Secure Boot (UEFI) and digital signatures
- **Secure Boot** checks the bootloader is genuine **before running it**, using a **digital signature**. Stops "bootkits" (malware that loads before the OS).
- **Signing (manufacturer)**: hash the firmware/bootloader code → encrypt the hash with the **manufacturer's private key** = digital signature.
- **Checking (PC)**: decrypt the signature with the **public key** → original hash. Hash the code on the PC. **Compare** — run only if they match.
- Keys are stored in **NVRAM**; the signature database includes Windows and Linux bootloader keys. You can disable Secure Boot or use legacy boot.
- **TPM (Trusted Platform Module)**: chip that stores keys, hashes firmware, has a unique private **endorsement key** the owner can't read, and enforces a trusted boot sequence.
- **Side-channel attack**: infer secrets by measuring **power use or execution time**, not by breaking the maths.

### Disk partitioning: MBR vs GPT

| | **MBR** (Master Boot Record) | **GPT** (GUID Partition Table) |
|---|---|---|
| Firmware | BIOS (legacy) | UEFI |
| Max disk | **2 TB** | Far larger |
| Partitions | **4 primary** | Up to **128** (Windows) |
| Reliability | One partition table | **Multiple copies** + **CRC** error checking |
| ID | — | 128-bit **GUID** (globally unique) |

- **Partition** = logical division of a disk, each with its own file system (NTFS, FAT32, ext4).

### Attacks on a PC (types of malware)
- **Virus**: replicating code hidden inside other code.
- **Worm**: spreads itself, usually by email (phishing).
- **Trojan**: pretends to be something it isn't.
- **Spyware**: monitors the user (keylogging, passwords).
- **Ransomware**: encrypts/blackmails — a form of denial of service.
- Network attacks: Wi-Fi eavesdropping, **man-in-the-middle** (fake hotspot), snooping; USB malware.

### Why hardware protection is needed
Without it (early PCs):
1. A crashing program usually needed a **full restart**.
2. Any program could **read another program's data**.
3. One program could **hog the CPU forever**.

| Bad code | Problem | Protection that stops it |
|---|---|---|
| `pop rbx` then `ret` | **Stack corrupted** — ret jumps to garbage → crash | Memory protection (only that process dies) |
| `mov rax,[MSWord+rcx]` | **Reads memory belonging to another application** | Memory protection (page tables) |
| `bk: jmp bk` | **Infinite loop** — never gives the CPU back | Timer interrupt |

### Protection #1 — Kernel mode and user mode (rings)
- x86 has 4 **rings**; **Windows and Linux use only 2**: **ring 0 = kernel** (privileged, supervisor/monitor mode) and **ring 3 = user**. One mode bit is enough.
- **Kernel mode** can run **privileged instructions** and access all memory and hardware.
- **User mode** can only reach hardware by asking the kernel.

| Privileged instruction | Does |
|---|---|
| HLT | Halt until the next interrupt |
| CLI / STI | Clear / set the interrupt flag |
| IN / OUT | Read/write I/O devices |
| LGDT / LIDT | Load global descriptor / interrupt descriptor table |
| MOV CR0 / CR3 | Change control registers (e.g. CR3 = page table) |

- **Not** privileged: ordinary instructions like `mov rax,10`, `mov rax,rbx`, `add`.
- User → kernel only through a controlled entry: **interrupt, trap, fault or `syscall`**. Kernel → user: `iret` / `sysret`. User code **cannot** switch itself into kernel mode directly.
- A privileged instruction in user mode → **#GP (general protection fault)** → the OS terminates the process.

### System calls
- **System call** = how a program asks the OS to do something it isn't allowed to do itself (I/O, files, memory). The kernel **checks the parameters**, does the job, returns control to the instruction after the call.

| Old way (DOS) | New way (x64 Linux) |
|---|---|
| `mov ah,02h / mov dl,'A' / int 21h` | `mov rax,1 / mov rdi,1 / mov rsi,msg / mov rdx,len / syscall` |
| Software interrupt; CPU looks up the handler in the vector table at **4 × 21h = 84h** | Dedicated fast instruction |
| Return with `iret` | Return with `sysret` |

- **What `syscall` does**:
  1. **RCX** ← RIP (return address = next instruction)
  2. **R11** ← RFLAGS (saves carry, zero etc.)
  3. Switch ring 3 → ring 0
  4. Jump to the kernel's syscall entry point (it's a **jump**, not a call — nothing pushed on the stack)
- **`sysret`**: RIP ← RCX, RFLAGS ← R11, back to ring 3. RCX and R11 are therefore **clobbered** (destroyed) by any syscall.
- Linux syscall numbers (in RAX): **0 read, 1 write, 2 open, 3 close, 60 exit**, 57 fork, 59 execve… Arguments in RDI, RSI, RDX (then R10, R8, R9).

**Worked example — Linux "hello":**
```asm
mov rax, 1      ; syscall 1 = write
mov rdi, 1      ; file descriptor 1 = stdout
mov rsi, msg    ; buffer address
mov rdx, len    ; length (len equ $ - msg)
syscall
mov rax, 60     ; syscall 60 = exit
xor rdi, rdi    ; exit code 0
syscall
```
- Build: `nasm -f elf64 hello.asm`, `ld hello.o -o hello`.
- Legacy: `sysenter/sysexit`. Modern: `syscall/sysret`.

### Protection #2 — Memory protection (page tables)
- Each **page table entry** has protection bits:
  - **P (Present)**: is there real RAM at this address?
  - **R/W**: writable or read-only?
  - **U/S (User/Supervisor)**: can user mode access it? (0 = kernel only)
  - **NX (Execute Disable)**: can it be run as code? (stops code being executed from data/stack)
- Example: user code (CPL = 3) does `mov rax,[kernel_address]` where U/S = 0 → CPU raises **#PF (page fault)** → kernel handles it (usually kills the process).
- **Each process has its own page table**; **CR3** holds the physical address of the current one. The same virtual address maps to different physical pages:
  - Process A: CR3 = 0x12345000, 1000h → physical page X
  - Process B: CR3 = 0x98765000, 1000h → physical page Y
- **Context switch A → B**: save registers → load B's CR3 → restore B's registers → resume. Changing CR3 is **privileged**, so a program can't switch to another's memory.

| Memory region | U/S |
|---|---|
| Kernel memory, kernel code | 0 (supervisor only) |
| Shared libraries, heap, stack, program code | 1 (user) |

| Fault | Cause |
|---|---|
| **#PF** page fault | Access to a page that isn't present or isn't allowed |
| **#GP** general protection fault | Privileged instruction in user mode, or other protection violation |

- Older/simpler systems: **base and limit registers** — every access checked against [Base, Base + Limit]; outside → interrupt to the kernel.
- **Spectre / Meltdown** *(slide mentions; brief)*: attacks that use **speculative execution + cache timing** to leak data across these protection boundaries.

### Protection #3 — The timer interrupt
- A hardware timer interrupts the CPU at regular intervals (**18.2 times a second** on the original PC ≈ every 55 ms).
- Each interrupt hands control back to the **kernel**, which can:
  - do a **context switch** to another process (each gets a **time slice**) → multitasking,
  - kill a program that has run too long (e.g. stuck in `jmp bk`).
- A separate **real-time clock** keeps date/time.
- An OS is essentially `while(1){}` responding to **events** (timer, keyboard, mouse, disk) by running service routines.

### Summary
1. **Kernel/user mode** — privileged instructions only in the kernel → user code can't misuse hardware.
2. **Memory protection** — traps access outside the process's own memory → can't read/corrupt other processes or the kernel.
3. **Timer interrupt** — returns control to the kernel regularly → no program can hold the CPU forever.
- Exam answer: *the three hardware protections are dual-mode operation (privileged instructions), memory protection via page tables (#PF), and the timer interrupt (kernel regains control).*

---

## Week 12 — Interrupts and Event-Driven Software

### Polling vs interrupts

| | **Polling** (time-slice) | **Interrupts** (pre-emptive) |
|---|---|---|
| How | CPU asks each device in turn "do you need anything?" (round robin, e.g. every 20 ms) | Device signals the CPU on an interrupt line when it needs attention |
| Efficiency | Wastes time checking idle devices | Device only gets attention when needed |
| Scalability | Poor — slower with more devices | Good |
| Response | Must wait for its turn | Fast; **priority** — high-priority work interrupts low-priority work |
| Used by | Simple microcontroller loops | The PC |

- **Polling is less efficient than interrupts** for managing hardware events.

### What happens on an interrupt
1. Current instruction **finishes**.
2. CPU **pushes the return address** (and flags) on the stack, suspends the main program.
3. Looks up the **interrupt service routine (ISR)** address in the vector table.
4. Runs the ISR (which must save any registers it uses).
5. ISR restores registers, `iret` pops the return address → main program continues as if nothing happened.
- ISRs can be **nested**: a higher-priority interrupt can interrupt a lower one. **Lower IRQ number = higher priority.** The ISR runs in **kernel mode**.

### Three types of interrupt

| Type | Source | Example |
|---|---|---|
| **Hardware** | External signal on the CPU's **INTR** or **NMI** pin | Timer (IRQ0), keyboard, **network card received a packet** |
| **Exception** | Internal error detected by the CPU | **Divide by zero**, invalid opcode, page fault, overflow |
| **Software** | The program executes an `INT n` instruction (a call into BIOS/OS) | **`int 0x21`** to print a character, `int 0x10` video |

- **NMI** = non-maskable interrupt — can't be switched off with CLI (critical failures: RAM parity error, FPU error).
- **Maskable** interrupts (INTR) can be disabled with **CLI** and re-enabled with **STI**.

### Legacy 8259 PIC
- **Programmable Interrupt Controller**. Two 8259s cascaded: **master** (IRQ 0–7) + **slave** (IRQ 8–15), slave connected through IRQ2 → **15 usable lines**.
- CPU signals: **INT** (interrupt request to CPU), **INTA** (interrupt acknowledge).
- Interrupts are disabled while one is being serviced; the controller lets a **higher-priority** one interrupt anyway. Aim: **no lost interrupts**.
- ISR must send **EOI (end of interrupt)** to the PIC at the end: `mov dx,20h / mov al,20h / out dx,al`.

### Interrupt vector table (real mode)
- In RAM at **0000:0000 to 0000:03FF** — the **first 1024 bytes**.
- **256 vectors × 4 bytes** each (2 bytes IP + 2 bytes CS).
$$\text{vector address} = 4 \times \text{interrupt number}$$

| Interrupt | Number | Vector address |
|---|---|---|
| Divide by zero | 00h | 0 |
| Single step | 01h | 4 |
| NMI | 02h | 8 |
| Breakpoint | 03h | 12 |
| Overflow | 04h | 16 |
| Invalid opcode | 06h | 24 |
| **Timer tick (IRQ0)** | **08h** | **4 × 8 = 32 = 20h** |
| **Keyboard (IRQ1)** | **09h** | **4 × 9 = 36 = 24h** |
| COM1 (IRQ4) | 0Ch | 48 |
| BIOS video | 10h | 64 |
| BIOS keystroke | 16h | 88 |
| DOS services (print char) | 21h | 4 × 33 = **132 = 84h** |
| Mouse | 33h | 204 |

- Hardware IRQ n → interrupt number n + 8 (IRQ0–7 → INT 08h–0Fh).

### Segmented addressing (8086)
- 20-bit address bus → 2²⁰ = 1 MB, but registers are only 16-bit (64 KB).
- **Physical address = segment × 16 + offset** (shift the segment left one hex digit):
$$\text{CS:IP} \rightarrow \text{CS} \times 10\text{h} + \text{IP}$$
- **Worked example**: CS = 5000h, IP = FFE0h → 50000 + FFE0 = **5FFE0h**.
- **Worked example**: CS = 348Ah, offset FFFFh → 348A0 + FFFF = **4489Fh** (top of a 64 KB segment starting at 348A0h).
- **Worked example**: CS = FF00h, IP = 0123h → FF000 + 0123 = **FF123h**.
- Segments: **CS** code, **DS** data, **SS** stack, **ES** extra. Each is a 64 KB window starting on a 16-byte boundary (last hex digit 0).
- Modern PCs use a **flat** memory model; **paging** has replaced segmentation.

### Hooking the timer (TSR example)
- **TSR = Terminate and Stay Resident**: program exits but leaves its code in memory (DOS `int 21h` with AH = 31h, DX = bytes to keep).
- Steps:
  1. Read and **save the old timer vector** from 0000:0020 (IP) and 0000:0022 (CS).
  2. **Write the new ISR's address** (OFFSET isr and CS) into the vector table.
  3. Go TSR.
  4. The ISR: **push all registers** (interrupts don't save general registers — the ISR is entered from a "random" point in other code), do its job, send EOI, pop registers, then **jump far to the old ISR** so the system's own timer handling still runs.
- The far jump is written as raw bytes `db 0EAh / vtabip dw 0 / vtabcs dw 0` and the saved vector is stored straight into those bytes — an example of **self-modifying code**.
- Variables are kept in the **code segment** because DS may be different when the ISR runs.
- An ISR **can't call `int 21h`** (DOS isn't re-entrant) → it writes **directly to video memory** instead.

### Direct writes to video memory (text mode)
- Text screen = **80 columns × 25 rows**, base **B800:0000** (physical **B8000h**).
- **2 bytes per character**: **character (ASCII) byte first (even address), attribute byte second (odd address)**. *(One slide says the reverse.)* 80 × 25 × 2 = **4000 bytes**; each row = 160 bytes.
$$\text{offset} = 2 \times (\text{row} \times 80 + \text{column})$$
- **Worked example**: row 10, column 40 → 2 × (10 × 80 + 40) = 2 × 840 = 1680 = **690h** → address B8000 + 690 = **B8690h**.
- **Attribute byte**: bit 7 Flash | bits 6–4 background RGB | bit 3 Intensity | bits 2–0 foreground RGB. e.g. 12 = 0000 1100 → bright red on black.

### APIC (modern interrupt controller)
- **Local APIC (LAPIC)**: one per CPU core — receives the interrupts for that core; also has its own timer.
- **I/O APIC**: receives interrupts from devices and **routes** them to one or more Local APICs (spreads work across cores).
- Uses the **IDT (Interrupt Descriptor Table)** instead of the real-mode vector table — can be anywhere in memory; **IDTR** holds its base. **16 bytes per entry** (ISR address split into low/mid/high parts, code-segment selector for **ring 0**, stack table index, type/attributes).
$$\text{entry address} = \text{IDTR.base} + \text{vector} \times 16$$

**APIC sequence of events (e.g. timer):**
1. User program running; timer interrupt arrives.
2. Current instruction completes; CPU saves state, switches to **ring 0**.
3. I/O APIC sends the vector (e.g. 0x08); CPU reads the IDT entry at IDTR.base + 0x08 × 16 and rebuilds the ISR address.
4. Switches to the kernel stack if needed; pushes RIP, CS, RFLAGS (+ RSP, SS).
5. Loads RIP = ISR; ISR runs.
6. ISR sends **EOI** to the APIC.
7. `iretq` pops the saved state → back to ring 3 → user program resumes.
- Linux: `cat /proc/interrupts` shows counts (LOC = local APIC timer, NMI, TLB shootdowns…); `rtcwake -m no -s 2` forces a real-time-clock interrupt in 2 s.

### Keypress to program — sequence of events
1. Key press ("A").
2. **Keyboard controller creates a scan code** (make 0x1E on press, break 0x9E on release), stores it in its buffer (port 0x60).
3. **Keyboard controller causes a hardware interrupt.**
4. **APIC/PIC signals the CPU**, which switches to ring 0, finds the IDT entry and **runs the keyboard ISR**.
5. **Keyboard driver** converts the scan code to a character; the **Windows driver creates messages** (WM_KEYDOWN, WM_CHAR 'a').
6. **The console host parses the messages** and puts the character in the **stdin buffer**.
7. The application's `getchar()` returns 'a'.
