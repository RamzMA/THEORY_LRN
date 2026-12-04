# Threads and Race Conditions, Cache and Flynn's Taxonomy, GPU CUDA Programming

Covers: 7 Threads, Affinity, Race Conditions, Self-Modifying Code · 8 Measuring Cache Performance under Load, Flynn's Taxonomy · 9 Introduction to GPU Programming (NVIDIA CUDA)

---

## Week 7 — Threads, Affinity, Race Conditions, Self-Modifying Code

### Definitions
- **Core**: a single, independent CPU (hardware) with its own full set of registers (RAX…, RIP, XMM/YMM) and its own L1 (and usually L2) cache.
- **Thread**: a sequence of instructions (software) — a **software abstraction of a core**. You can have far more threads than cores.
- **Process**: a running program; it contains one or more threads sharing the same memory.
- **Logical processor**: what the OS sees as a CPU. With hyperthreading, 1 physical core = 2 logical processors.
- **Affinity**: which cores a process/thread is allowed to run on. Set by a bit mask: `start /affinity 2 name.exe` → bit 1 → second core only. Mask 7 = 1 + 2 + 4 → first three cores.
- **Time slicing**: the OS swaps threads on and off cores; on each switch it **saves the thread's registers** and loads the next thread's (context switch).

### Hyperthreading
- One physical core holds **two copies of the register set** (two logical processors) but shares one set of execution units and the L1 cache.
- **Why it helps**: a pipelined core often stalls (waiting for memory, or two instructions needing the same resource). While one thread is stalled, the other thread's instructions use the idle units → **fewer idle slots**.
- Pipelining alone can give up to ×3 speed (fetch, decode, execute all busy); hyperthreading fills the gaps left in the pipeline.
- **Not** 2× faster: both threads still share the same execution units, so the gain is typically much smaller (often 10–30 %), and zero if both threads need the same unit.

### Affinity experiment (four threads)

| Test | Where the 4 threads run | Expected speed |
|---|---|---|
| A | One logical processor | Slowest (≈ 4× one thread) — pure time-slicing |
| B | One physical core, 2 logical processors (hyperthreading) | Slightly better than A |
| C | 2 threads on one core, 2 on another | ≈ half of A |
| D | Each thread on its own physical core | Fastest (≈ 1× one thread) |
| E | OS decides | ≈ D (OS spreads them out) |
| F | 2 physical cores / 4 logical processors | Between C and D |

- Lesson: **physical cores give real speed-up; hyperthreads give a little.**

### Cache sharing between cores
- **L1**: private to each core. **L2**: per core (on most designs). **L3**: shared by all cores.
- Multithreaded programming aim: split the problem across threads running **simultaneously on separate cores**.

### Race conditions
- **Race condition**: the result depends on the timing of two threads accessing a **shared** resource (usually a memory location), and at least one is writing.
- **Why it happens**: `inc dword ptr [rcx]` is **not atomic** — internally it's **read → modify → write** (3 steps, maybe ~20 pipeline stages).

**Worked example** — shared value starts at 0, two threads each add 1:

| Step | Thread 1 | Thread 2 | Memory |
|---|---|---|---|
| 1 | read → temp1 = 0 | | 0 |
| 2 | | read → temp2 = 0 | 0 |
| 3 | temp1 = 1 | | 0 |
| 4 | | temp2 = 1 | 0 |
| 5 | write 1 | | 1 |
| 6 | | write 1 | **1** (wanted 2) |

- Nothing crashes but one update is **lost**. Two threads each doing `count++` 10 000 000 times usually finish well **below** 20 000 000, and the result changes every run.

### Fixes: atomic operations and mutex

| | **Atomic** | **Mutex** (mutual exclusion lock) |
|---|---|---|
| How | Hardware does read-modify-write as one indivisible step (x86 **LOCK prefix F0**, `std::atomic<long>`) | Only the thread holding the lock may run the **critical section**; others wait (`mutex.lock()` … `mutex.unlock()`) |
| Protects | A **single** simple operation (inc, add, exchange, compare-and-swap) | **Any** block of code, many variables |
| Speed | Fast (but still slower than a plain inc — locks the cache line) | Slower — lock/unlock overhead, threads may sleep |
| Use when | Counters, flags | Updating several related values together, complex structures |

- Machine code difference:
  - No lock: `FF 01` = `inc dword ptr [rcx]`
  - Locked: `F0 FF 01` = `lock inc dword ptr [rcx]` — **F0 is the LOCK prefix** (only valid on read-modify-write memory instructions).
- Exam answer: *a race condition is when unsynchronised threads read-modify-write shared data and updates are lost; fix it with an atomic instruction (LOCK prefix) or a mutex around the critical section.*

### Creating a thread from assembly (Windows)
- `CreateThread` is called with the x64 convention: **RCX** = security attributes (0), **RDX** = stack size (0 = same as caller), **R8** = address of the function to run, **R9** = parameter passed to it (&count); extra parameters (creation flags = 0 → start immediately, thread id) go **on the stack**.
- Caller must reserve **32 bytes of shadow space** (`sub rsp,20h`) for the 4 register arguments.
- Save/restore RBP and RSP (`push rbp / mov rbp,rsp … mov rsp,rbp / pop rbp`) to keep the stack balanced.
- Main thread then calls the same worker and uses `WaitForSingleObject(handle, INFINITE)` — like `join`, waits for the other thread to finish.

### Self-modifying code
- A program that **overwrites its own machine code** while running.
- Example: `addfive` normally does `add eax,5`. The line
  `mov dword ptr Label1, 9005E883h`
  writes the bytes **83 E8 05 90** (little-endian) over it → `sub eax,5 / nop`. So `addfive(100)` returns **95**, not 105.
  - Decode: 83 /5 with ModR/M E8 = 11 **101** 000 → SUB EAX, imm8 05. (ADD would be 83 C0 05 → /0.)
- Needs the code segment to be **writable** (normally code pages are read + execute only).
- Uses:
  1. **Obfuscation** — makes it hard to find and patch (e.g. NOP out) a password check.
  2. **Compression** — unpack code only when needed, saving memory.
  3. **Encryption** — decrypt code just before it runs; hides it from scanners (also used by viruses).
  4. Programs that change themselves in an evolutionary way.
- Downsides: hard to debug, breaks with write-protected code pages, and the CPU must flush its pipeline/instruction cache when code changes (slow).

---

## Week 8 — Cache Performance and Flynn's Taxonomy

### SRAM vs DRAM

| | **SRAM** (static) | **DRAM** (dynamic) |
|---|---|---|
| Cell | Flip-flop, **6 transistors** | 1 transistor + 1 capacitor |
| Speed | Fast | Slower |
| Density / cost | Low density, expensive | High density, cheap |
| Refresh | Not needed | Needed (charge leaks) |
| Use | **Cache** | **Main memory** |

- Slide estimate per mm²: SRAM cell 200 nm × 500 nm → ≈ 10 M cells ≈ 2 MB; DRAM cell → ≈ 46 M cells ≈ 6 MB → **DRAM gives ≈ 3× the memory for the same silicon**.

### Memory latency (i7-5930K example)

| Level | Size | Organisation | Latency |
|---|---|---|---|
| L1 | 6 × 32 KB | 8-way set associative | **3** cycles |
| L2 | 6 × 256 KB | 8-way | **10** cycles |
| L3 | 15 MB, shared | 20-way | **40** cycles |
| Main memory | 32 GB DDR4-2666, 21.3 GB/s | | **300** cycles |
| SSD | 250 GB, 560 MB/s | | 1 500 cycles |
| Hard disk | 3.6 TB, 150 MB/s | | 10 000 000 cycles |

### Why caches work — locality of reference
- **Temporal locality**: an item used now will probably be used again soon (loop variables, loop code).
- **Spatial locality**: items **near** a used item will probably be used soon (next array element, next instruction).
- Programs and data aren't scattered randomly → keep the frequently used parts in small fast SRAM, the rest in big slow DRAM.

### Cache misses
- **Miss**: the requested data isn't in the cache → fetch from the next level.
- **Compulsory (cold-start)**: the first access to any block must come from DRAM.
- **Capacity**: the program's working set is bigger than the cache → blocks are thrown out and reloaded (**thrashing**).
- **Conflict** *(beyond slides)*: in direct-mapped / low-associativity caches, two addresses that map to the **same slot** keep evicting each other, even if the cache has free space elsewhere.

### Effective access time
$$EAT = (1 - p)\,t_{cache} + p\,t_{DRAM}$$
- p = miss rate.
- **Worked example**: cache 10 ns, DRAM 100 ns, miss rate 5 %:
  $EAT = 0.95 \times 10 + 0.05 \times 100 = 9.5 + 5 = $ **14.5 ns** (vs 100 ns with no cache).

### Cache organisation

| Type | Where can a memory block go? | Pros | Cons |
|---|---|---|---|
| **Direct mapped** | **Exactly one** slot (address mod number of slots) | Simple, fast lookup | **Thrashing** when two hot addresses share a slot |
| **2-way / n-way set associative** | Any of **n** slots in its set | Far less thrashing | More comparators; needs a replacement rule (LRU) |
| **Fully associative** | **Anywhere** | No conflict misses | Must search the whole directory → slow/expensive |

- **Cache directory** stores for each slot: **tag** (which memory page the block came from) + **valid bit**. Set associative adds **LRU** (least recently used) bit(s) to choose which way to replace.

**Worked example — thrashing in a 32 KB direct-mapped cache:**
- Address 0 and address 32 768 (= 32 KB) map to the **same** block (block 0 of page 0 and block 0 of page 1).
- A loop reading both alternately misses **every time**: each read throws out the other → constant DRAM traffic.
- With a **2-way** cache, both can live in the same set at once → hits after the first pass.

**Worked example — address split for the slide's 2-way cache** (32-bit addresses, 32 KB split into two 16 KB ways, 32-byte lines):
- Offset: 32-byte line → **5 bits**
- Index: 16 KB / 32 B = **512 blocks** → **9 bits**
- Tag: 32 − 9 − 5 = **18 bits** → 2¹⁸ = **262 144 pages** (pages 0 … 262 143) ✓
- Each set stores **two 18-bit tags, two valid bits, one LRU bit**.

### Matrix multiplication and the cache
```c
for (i = 0; i < AR; i++)
  for (j = 0; j < BC; j++)
    for (k = 0; k < BR; k++)
      C[BC*i + j] += A[AC*i + k] * B[BC*k + j];
```
- C[AR×BC] = A[AR×AC] · B[BR×BC], needs **BR = AC**.
- Memory used = (AR·AC + BR·BC + AR·BC) × 4 bytes (floats).
- **Observed effect**: time per operation is low while all three matrices fit in L1/L2/L3 and **jumps** each time the total memory passes a cache size (32 KB, 256 KB, 15 MB).
- Inner loop reads B **down a column** (stride BC) → poor spatial locality. Swapping the j and k loops (i-k-j order) reads B along rows → much faster *(beyond slides)*.

### Flynn's taxonomy
- Classifies parallel computers by the number of **instruction streams** (instructions fetched per machine cycle) and **data streams** (data available to them).

| | Single data | Multiple data |
|---|---|---|
| **Single instruction** | **SISD** — one core, one instruction on one piece of data. Only parallelism = pipelining. *Arduino, Z80, x64 with affinity set to one core* | **SIMD** — one instruction works on many data items at once (**vector processing**). *MMX, SSE, AVX* |
| **Multiple instruction** | **MISD** — several processors work on the **same** data; rarely used. *Fault-tolerant systems (spacecraft, aircraft control) running redundant computers and comparing results* | **MIMD** — many instruction streams on many data streams. *Multicore x64 (multicore = MI, AVX = MD), clusters* |

- **SIMT** (Single Instruction, Multiple Threads): sub-category of SIMD where each lane is a **thread** with its own registers — **NVIDIA CUDA GPUs**.
- Exam answer: *Flynn's taxonomy classifies architectures by instruction streams × data streams: SISD (Arduino), SIMD (SSE/AVX), MISD (fault-tolerant redundant systems), MIMD (multicore CPU).*

---

## Week 9 — GPU Programming with CUDA

### CPU vs GPU

| | **CPU** | **GPU** |
|---|---|---|
| Designed for | A few threads, each **very fast** | Thousands of threads in **parallel** |
| Silicon spent on | Caches, out-of-order execution, branch prediction, hyperthreading | **Arithmetic units** (little cache and flow control) |
| Good at | Branchy, sequential, latency-sensitive code | Same operation on huge data sets (graphics, ML, matrix maths) |
| Example peak | i7-5930K ≈ 336 GFLOPS | GTX980 ≈ 4.6 TFLOPS |

### CUDA terms
- **Host** = the **CPU** and its memory (RAM). **Device** = the **GPU** and its memory. *(One slide says "Device = CPU" — that's a typo.)*
- **Kernel**: a function marked `__global__` that is **called by the host and runs on the device**, once per thread. It returns `void`; results are written to device memory through pointers.
- **Thread**: one instance of the kernel, working on its own data element.
- **Block**: a group of threads that runs on **one streaming multiprocessor (SM)**; threads in a block can share `__shared__` memory and synchronise with `__syncthreads()`.
- **Grid**: all the blocks of one kernel launch. **A kernel is a grid of thread blocks.**
- **Warp**: a group of **32 threads** that an SM executes together, one instruction at a time, in **lock step**.
- **Divergence**: if threads in a warp take different branches (`if`), the warp runs each path one after the other with some threads idle → slow. Programmers avoid it.
- **SIMT**: you write code for **one thread**; the hardware runs it across many threads.

### Kernel launch
```cpp
addKernel<<<blocks, threadsPerBlock>>>(dev_c, dev_a, dev_b);
```
- 1st number = **number of blocks**, 2nd = **threads per block** (typically a multiple of 32).
- Total threads = blocks × threads per block.
- CUDA C is **not standard C++** — `<<< >>>`, `__global__`, `__shared__` are extensions compiled by **nvcc**.

### Built-in index variables
- `threadIdx.x` — thread index **within its block**
- `blockIdx.x` — block index **within the grid**
- `blockDim.x` — number of threads **per block**
$$\text{globalID} = \text{threadIdx.x} + \text{blockDim.x} \times \text{blockIdx.x}$$
- **Worked example**: `<<<4,3>>>`, thread 2 of block 3 → 2 + 3 × 3 = **11** (the last of 12 threads, IDs 0–11).

### Memory flow (every CUDA program)
1. `cudaSetDevice(0)` — choose GPU 0.
2. `cudaMalloc((void**)&dev_a, n*sizeof(int))` — allocate **device** memory.
3. `cudaMemcpy(dev_a, a, n*sizeof(int), cudaMemcpyHostToDevice)` — copy input host → GPU.
4. Launch the kernel `<<<…>>>`.
5. `cudaDeviceSynchronize()` — wait for all threads to finish.
6. `cudaMemcpy(c, dev_c, n*sizeof(int), cudaMemcpyDeviceToHost)` — copy results back.
7. `cudaFree(dev_a)` — release device memory; `cudaDeviceReset()` at the end (helps debugging).

- **Why `(void**)&dev`?** `cudaMalloc` must **change the pointer itself** (store the new device address in it), so it needs the **address of the pointer** — a pointer to a pointer. Same idea as:
```cpp
void myMalloc(void** ptr, int size) { *ptr = malloc(size); }
int* p = NULL;
myMalloc((void**)&p, 1);   // p now points to new memory
p[0] = 1;                  // p[0] and *p are the same thing
```

### Three ways to add 5 numbers
| Method | How |
|---|---|
| Plain C++ | `for` loop, one add at a time |
| AVX | `_mm256_set_ps(...)` packs 8 floats; one `_mm256_add_ps` adds all of them |
| CUDA | `addKernel<<<1,5>>>`: 5 threads, each does `c[i] = a[i] + b[i]` with `i = threadIdx.x` |

- a = {1,2,3,4,5}, b = {10,20,30,40,50} → c = **{11, 22, 33, 44, 55}**.
- `<<<1,5>>>` → 1 block on 1 SM, 5 threads.

### GPU architecture examples
- 8-series GPU: 128 thread processors = 16 multiprocessors × 8.
- 10-series GPU: 240 thread processors = 30 multiprocessors × 8; adds a double-precision ALU.

### Worked example — 4 dot products of 3D vectors
```cpp
__global__ void dot_Kernel(int *c, const int *a, const int *b)
{
    __shared__ int temp[4];                       // shared by threads in this block
    int i = threadIdx.x + blockIdx.x * blockDim.x; // global index
    temp[threadIdx.x] = a[i] * b[i];              // each thread: one product
    __syncthreads();                              // wait until all 3 products are written
    if (threadIdx.x == 1) {                       // only ONE thread adds up (could be 0 or 2)
        int sum = 0;
        for (int k = 0; k < 4; k++) sum += temp[k];
        atomicAdd(&c[blockIdx.x], sum);           // result for this block
    }
}
// launch: dot_Kernel<<<4,3>>>(dev_c, dev_a, dev_b);
```
- a = {{1,2,3},{1,1,1},{0,1,2},{1,1,1}}, b = {{1,2,3},{1,1,1},{2,1,0},{0,1,1}}
- `<<<4,3>>>` → **4 blocks** (one per vector pair, on 4 SMs) × **3 threads** (one per x, y, z) = **12 threads**.
- Results:
  - c[0] = 1·1 + 2·2 + 3·3 = **14**
  - c[1] = 1 + 1 + 1 = **3**
  - c[2] = 0·2 + 1·1 + 2·0 = **1**
  - c[3] = 1·0 + 1·1 + 1·1 = **2**
- **`__syncthreads()`** is essential: without it, the summing thread might read temp[] before the other threads have written their products.
- **Bug to spot**: the loop sums temp[0..3] but only 3 threads write temp[0..2] — temp[3] is never written. Shared memory isn't guaranteed to start at 0, so the answers are only right if temp[3] happens to be 0. Fix: loop `k < blockDim.x`.
- Memory sizes: a[4][3] of int = 12 × 4 = **48 bytes**; temp[3] = 3 × 4 = **12 bytes** per block.

### The dot product
$$\mathbf{u}\cdot\mathbf{v} = u_x v_x + u_y v_y + u_z v_z = |\mathbf{u}||\mathbf{v}|\cos A$$
- Nearly everything in graphics, machine vision, robotics and neural networks reduces to dot products — which is why GPUs (many multiply-adds in parallel) dominate those fields.
