# Local Search and Evolutionary Computation, Neural Networks and Deep Learning, Retrieval Agents and RL

Covers: Week 4 — L1 Local Search, L2 Evolutionary Computation · Week 5 — L1 Neural Networks: Concept to Structure, L2 Deep Learning & Modern Architectures · Week 6 — L1 Modern AI Ecosystem, L2 Revision (extra points only)

---

## Week 4 — Local Search & Evolutionary Computation

### Path-finding vs optimisation
| | Path-finding (Weeks 1–3) | Optimisation (local search) |
|---|---|---|
| Answer | the **sequence of moves** | only the **final state** |
| Examples | maze, route planning | N-Queens, TSP, timetabling, knapsack |
| Memory | stores frontier/paths | stores **only the current state** |

- **State space**: every possible configuration.
- **Objective function f(s)**: one number scoring how good a state is. We **maximise** (value) or **minimise** (cost).
- **Landscape**: picture each state as a point; height = objective value. Goal = the highest (or lowest) point.
- **Neighbour**: a state one small move away (e.g. move one queen within its column).

### Hill climbing
1. Start at a (random) state.
2. Look at all neighbours.
3. Move to the **best** neighbour if it is **better** than the current state.
4. Repeat until no neighbour is better → stop.

- Greedy, fast, tiny memory.
- Only ever moves uphill → stops at the **first peak** it reaches.
- Variants (beyond slides):
  - **Stochastic hill climbing**: pick a random uphill neighbour, not the best.
  - **First-choice**: take the first better neighbour found (good when there are thousands of neighbours).
  - **Sideways moves**: allow equal-score moves (with a limit) to cross plateaus.

#### Worked example — 8-Queens (minimise)
- One queen per column; a move = slide one queen up/down its column → $8 \times 7 = 56$ neighbours.
- **h = number of attacking pairs** (same row or same diagonal). Goal: h = 0.
- Start h = 17:
  - Same row: 2 pairs.
  - One diagonal holds 5 queens → $\binom{5}{2} = \frac{5\times4}{2} = 10$ pairs.
  - 5 more diagonal pairs.
  - $2 + 10 + 5 = 17$.
- Step 1: column-3 queen was in 6 of the 17 pairs; moving it to row 8 attacks nobody → $17 - 6 = 11$.
- A move only changes the pairs involving the queen moved (7 possible pairs).
- Full run: **17 → 11 → 6 → 3 → 2 → 1 → 0** (6 moves).

#### Worked example — Knapsack (maximise), limit 13 kg
| Item | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| kg | 3 | 3 | 2 | 4 | 3 | 1 |
| £ | 12 | 9 | 15 | 19 | 24 | 8 |

- Move = add, remove or swap one item, staying ≤ 13 kg.

| Step | Move | Bag | kg | £ |
|---|---|---|---|---|
| Start | random | A+B+D | 10 | 40 |
| 1 | add E | A+B+D+E | 13 | 64 |
| 2 | swap B → C | A+C+D+E | 12 | 70 |
| 3 | add F | A+C+D+E+F | 13 | **78** |

- Check it's optimal: all items = 16 kg, £87. Must drop ≥ 3 kg; cheapest 3 kg to drop is B (£9) → £78. ✓

### Why hill climbing gets stuck
| Trap | What it is | Why it stops |
|---|---|---|
| **Local maximum** | peak lower than the global best | every neighbour is worse |
| **Plateau** | flat region, all neighbours equal | no direction to move |
| **Ridge** | narrow slope going up diagonally | single moves all go down; progress needs a sequence of sideways moves |

- Shared cause: decisions use **only local information**. Fix = allow **exploration**.
- **Stuck example**: board [1, 6, 2, 5, 7, 4, 8, 3] has h = 1 (columns 4 & 7 share a diagonal). All 56 neighbours have h ≥ 2 → hill climbing stops one step from the goal.

### Random-restart hill climbing
- Run hill climbing many times from random starts; keep the best result.
- If each climb has success probability $p$, then $k$ independent restarts succeed with probability $1 - (1-p)^k$.
  - e.g. $p = 0.14$, $k = 10$: $1 - 0.86^{10} = 1 - 0.221 = 0.779$ (78%).
- Expected number of climbs to succeed $= 1/p$ (e.g. $1/0.14 \approx 7$).

### Simulated annealing
- Pick a **random** neighbour $s'$ (not the best).
- Minimising cost $E$: $\Delta E = E(s') - E(s)$.
  - $\Delta E \le 0$ (better or equal) → always move.
  - $\Delta E > 0$ (worse) → move with probability

$$P = e^{-\Delta E / T}$$

- Maximising $f$: $\Delta f = f(s') - f(s)$, accept worse with $P = e^{\Delta f / T}$.
- **Temperature T**: starts high, lowered a little every step (e.g. $T \leftarrow 0.95\,T$).
  - **Hot** → accepts many bad moves → explores.
  - **Cool** → accepts almost none → behaves like hill climbing, settles.
- Worked probabilities:

| | T = 10 | T = 1 |
|---|---|---|
| ΔE = 1 | $e^{-0.1} = 0.905$ (90%) | $e^{-1} = 0.368$ (37%) |
| ΔE = 5 | $e^{-0.5} = 0.607$ (61%) | $e^{-5} = 0.0067$ (0.7%) |

- Why it works: early randomness lets it jump out of local optima; slow cooling makes it end up in a deep basin. Cool too fast → it's just hill climbing.
- **Exam answer**: simulated annealing is hill climbing that sometimes accepts worse moves with probability $e^{-\Delta E/T}$; T falls over time so it explores early and settles late.

### Tabu search
1. List the neighbours of the current state.
2. Cross out any on the **tabu list** (recently visited).
3. Move to the **best remaining** neighbour, **even if worse**.
4. Add the state you left to the tabu list (keeps only the last few).
5. Remember the best state ever seen; return it at the end.

- Example: states A–F with scores A 1, B 5, C 2, D 4, E 8, F 6. Start at B (local max).

| Step | At | Tabu | Allowed | Move to |
|---|---|---|---|---|
| 1 | B (5) | — | A (1), C (2) | C (2) — worse |
| 2 | C (2) | B | D (4); B tabu | D (4) |
| 3 | D (4) | B, C | E (8) | E (8) — new best |

- Without the tabu list: C → B (5 beats 4) → C → B … loops forever.

### Escape strategies compared
| Strategy | How it escapes local optima | Key setting |
|---|---|---|
| Hill climbing | can't — stops at the first peak | — |
| Random restart | starts again elsewhere, keeps best | number of restarts |
| Simulated annealing | accepts worse moves, mostly early | temperature schedule |
| Tabu search | takes best allowed move even if worse; memory blocks going back | tabu list length |

- Restart = luck · annealing = randomness · tabu = memory.

---

### Evolution → algorithm
- **Variation**: individuals differ; differences are inherited.
- **Natural selection**: fitter individuals leave more offspring → their traits spread.
- No individual is redesigned; the **population** improves.

| Biology | Genetic algorithm | Example |
|---|---|---|
| Gene | one variable | a single 0/1 |
| Chromosome | one encoded candidate solution | 10110 |
| Fitness | objective score | number of 1s |
| Population | set of candidate solutions | 100 bit-strings |

### Genetic algorithm (GA) loop
1. **Population**: create random candidate solutions.
2. **Evaluate fitness** of each.
3. **Selection**: choose parents (fitter → more likely).
4. **Crossover**: combine parents into children.
5. **Mutation**: small random changes.
6. Replace the population; repeat each **generation**.

### Encoding
- **Binary**: each gene 0/1 — on/off choices (knapsack: item in or out).
- **Permutation**: genes form an order — TSP city order.
- Encoding must suit the problem; operators must keep children **valid**.

### Fitness function
- The GA's compass: optimises **exactly what you measure** → design carefully.
- Can include scaling and **penalties** for breaking constraints (e.g. overweight knapsack).
- Minimising cost: compare costs directly, or use $\text{fitness} = \frac{1}{1 + \text{cost}}$ (cost ≥ 0).
  - cost 0 → 1, cost 1 → 0.5, cost 9 → 0.1.

### Selection
| Method | How | Note |
|---|---|---|
| **Roulette wheel** | slice size ∝ fitness | fitter picked more often; luck still matters |
| **Tournament** | pick $k$ at random, keep the best | simple; bigger $k$ = more pressure |
| **Elitism** | copy the top few straight into the next generation | best solution never lost |

- Roulette worked example: fitnesses 4, 5, 4, 3 (sum 16) → $P = 4/16, 5/16, 4/16, 3/16 = 0.25, 0.3125, 0.25, 0.1875$.
- **Selection pressure** vs **diversity**: too much pressure → population becomes copies of one solution (premature convergence); too little → slow.

### Crossover
- **Single-point**: cut both parents at the same point, swap tails.

```
Parent A  1 1 0 1 | 0 0 1 0
Parent B  0 1 1 0 | 1 1 0 1
Child 1   1 1 0 1 | 1 1 0 1
Child 2   0 1 1 0 | 0 0 1 0
```

- Permutations: single-point would duplicate cities → use permutation-safe operators (e.g. order crossover) or repair.

### Mutation
- After crossover, each gene flips with a small probability (0 → 1 or 1 → 0).
- Purpose: **restores lost variety**; can reach values crossover can't.
- Rate: too low → stuck early; too high → random search. Common: $1/\text{chromosome length}$ (≈ 1 flip per child).
- Permutations: **swap two genes** instead of flipping.

| | Crossover | Mutation |
|---|---|---|
| Parents | 2 | 1 |
| Role | **exploit**: combine good parts | **explore**: add new variation |
| Size of change | large | small |

### Worked example — OneMax (fitness = number of 1s, optimum 8)
- Gen 0: `11010010` (4), `01101101` (5), `10010110` (4), `00101001` (3). Best = 5.
- Select 2 fittest: A = `01101101` (5), B = `11010010` (4).
- Crossover after bit 4, child = B head + A tail: `1101` + `1101` = `11011101` → f = 6.
- Mutate bit 3 (0 → 1): `11111101` → f = **7**.

### Your turn (slide) — answer
- Gen 0: `10010011` (4), `11110001` (5), `00100100` (2), `01010111` (5). Best = 5.
- A = `11110001` (higher in list), B = `01010111`.
- Child = A head + B tail: `1111` + `0111` = `11110111` → f = 7.
- Mutate bit 5 (the only 0): `11111111` → f = **8** ✓ optimum reached.

### Swarm intelligence
- Many simple agents + local rules + shared signals → good solutions. No leader.

#### Ant Colony Optimisation (ACO)
- Ants lay **pheromone**; others prefer stronger trails.
- Short route → faster round trip → more pheromone → more ants → positive feedback.
- **Evaporation** fades unused (long) trails → stops early bad choices locking in.
- Algorithm: each virtual ant builds a tour; next step chosen with probability ∝ pheromone × closeness:

$$P(i \to j) = \frac{\tau_{ij}^{\alpha}\, \eta_{ij}^{\beta}}{\sum_k \tau_{ik}^{\alpha}\, \eta_{ik}^{\beta}}, \quad \eta_{ij} = \frac{1}{d_{ij}}$$

- Update: $\tau \leftarrow (1-\rho)\tau + \Delta\tau$ (ρ = evaporation rate; good tours add more Δτ).
- Worked: two edges, $\tau = 1, 2$; $d = 2, 5$; $\alpha = \beta = 1$ → scores $1 \times 0.5 = 0.5$, $2 \times 0.2 = 0.4$ → $P = 0.5/0.9 = 0.556$, $0.4/0.9 = 0.444$.
- Best for: routing, TSP, scheduling (graph problems).

#### Particle Swarm Optimisation (PSO)
- Each **particle** = one candidate solution (a vector of numbers) with a position and velocity.
- Remembers its own best position (**pbest**); swarm shares the best ever (**gbest**).
- New move = keep going + pull to pbest + pull to gbest:

$$v \leftarrow w\,v + c_1 r_1 (\text{pbest} - x) + c_2 r_2 (\text{gbest} - x), \qquad x \leftarrow x + v$$

- Worked (1-D): $x = 2, v = 1, \text{pbest} = 3, \text{gbest} = 5, w = 0.5, c_1 = c_2 = 1, r_1 = 0.5, r_2 = 0.2$
  - $v = 0.5(1) + 0.5(3-2) + 0.2(5-2) = 0.5 + 0.5 + 0.6 = 1.6$
  - $x = 2 + 1.6 = 3.6$
- Best for: tuning continuous numbers (model settings, weights).

| | GA | ACO | PSO |
|---|---|---|---|
| Agent | chromosome | ant | particle |
| Shares info by | crossover | pheromone | gbest |
| Suits | discrete / binary / permutation | paths, graphs | continuous numbers |

### Applications
- **Timetabling**: clash-free class and room timetables respecting preferences.
- **Scheduling**: job order on machines, delivery schedules.
- **Resource allocation**: staff, budget, bandwidth.
- Good when exact methods are too slow — gives "good enough, fast".

---

## Week 5 — Neural AI & Deep Learning

### Symbolic vs neural AI
| | Symbolic AI | Neural AI |
|---|---|---|
| Knowledge | explicit rules/logic (hand-written or induced) | numerical weights learned from data |
| Reasoning | search, logical inference | pattern recognition, prediction |
| Representation | explicit states and symbols | internal learned features |
| Strength | transparent, explainable | noisy, high-dimensional data (images, audio) |
| Weakness | brittle with messy real-world input | black box, data-hungry |

- Both involve human design (neural: people choose the architecture and objective).
- Neural networks are **loosely** brain-inspired **mathematical models**, not brain simulations.

### The artificial neuron
$$y = f(\mathbf{w}\cdot\mathbf{x} + b) = f\Big(\sum_i w_i x_i + b\Big)$$

- **Input x**: one number per feature.
- **Weight w**: sign = direction (excite/inhibit), size = strength.
- **Bias b**: shifts the total; lets the neuron fire even when all inputs are 0.
- **Step 1**: weighted sum $z = \mathbf{w}\cdot\mathbf{x} + b$.
- **Step 2**: activation $y = f(z)$.

#### Worked example — weighted sum + ReLU
- $x = (2, 1, 3)$, $w = (0.5, -1, 2)$, $b = 1$
- $z = 2(0.5) + 1(-1) + 3(2) + 1 = 1 - 1 + 6 + 1 = 7$
- $\text{ReLU}(7) = \max(0, 7) = 7$; if $z = -2$, $\text{ReLU}(-2) = 0$.

#### Worked example — "go for a run?" (run if y > 0)
- Inputs: free time 2 (w = 1.0), tiredness 3 (w = −1.0), nice weather 1 (w = 2.0), b = 1.
- $z = 2 - 3 + 2 + 1 = 2$ → $y = 2$ → **run**.
- Tiredness 5: $z = 2 - 5 + 2 + 1 = 0$ → $y = 0$ → **rest**.
- Tiredness 8: $z = 2 - 8 + 2 + 1 = -3$ → $y = 0$ → **rest**.

### Activation functions (beyond slides)
| Function | Formula | Range | Use |
|---|---|---|---|
| **Step** | 1 if $z>0$ else 0 | {0, 1} | classic perceptron |
| **Sigmoid** | $\frac{1}{1+e^{-z}}$ | (0, 1) | probability output (binary) |
| **Tanh** | $\frac{e^z - e^{-z}}{e^z + e^{-z}}$ | (−1, 1) | zero-centred hidden layers, RNNs |
| **ReLU** | $\max(0, z)$ | [0, ∞) | default for hidden layers: cheap, doesn't saturate for $z>0$ |
| **Softmax** | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ | (0, 1), sums to 1 | multi-class output |

- Worked: $\sigma(0) = 0.5$, $\sigma(2) = 1/(1+0.135) = 0.881$, $\tanh(1) = 0.762$.
- Softmax of $(2, 1, 0)$: $e^2 = 7.389$, $e^1 = 2.718$, $e^0 = 1$, sum $= 11.107$ → $(0.665, 0.245, 0.090)$.
- **Why non-linearity is needed**: two linear layers collapse into one:

$$W_2(W_1 x + b_1) + b_2 = (W_2 W_1)x + (W_2 b_1 + b_2)$$

  so without activations, any depth = a single straight-line model.
- Output layer depends on the task: regression → no activation; binary → sigmoid; multi-class → softmax.

### Layers and the forward pass
- **Input layer** → **hidden layer(s)** → **output layer**.
- Outputs of one layer become inputs to the next.
- **Forward pass**: one sweep from input to output computing every neuron.
- Training (gradient descent + backprop) adjusts weights — see Week 7.

### Neural networks as AI components
| Role | Input → output | Example |
|---|---|---|
| **Perception** | raw signal → meaning | photo → object category |
| **Representation** | data → learned features | features used by other modules |
| **Evaluation** | state → score | game position → value (replaces hand-made evaluation function) |
| **Decision support** | situation → risk/ranking | medical scan → risk estimate |
| Learned surrogate | candidate solution → quality estimate | speeds up optimisation |

### What makes deep learning "deep"
| Shallow | Deep |
|---|---|
| 1–few hidden layers | many hidden layers |
| can model complex functions but may need huge width | composes simple transformations; more efficient for some functions |

- Layers build **increasingly abstract features**: pixels → edges → shapes/parts → objects.

### Architecture families
| Family | Data | How it works | Key idea |
|---|---|---|---|
| **CNN** | images, grids | small filter slides over input → feature map | local patterns, same filter everywhere (weight sharing) |
| **RNN** | sequences (text, speech, time series) | one step at a time, hidden state carries memory | order and context |
| **Transformer** | text, images, more | self-attention; all known positions processed in parallel | long-range context, scales to large models |

#### CNN detail (beyond slides)
- **Convolution**: multiply filter by the image patch element-wise and sum.
- Worked: patch $\begin{bmatrix}3&1&0\\4&2&1\\5&1&0\end{bmatrix}$, vertical-edge filter $\begin{bmatrix}1&0&-1\\1&0&-1\\1&0&-1\end{bmatrix}$
  - row 1: $3 - 0 = 3$; row 2: $4 - 1 = 3$; row 3: $5 - 0 = 5$ → output **11** (strong edge).
- Output size: $\frac{n - f + 2p}{s} + 1$ (n input, f filter, p padding, s stride). e.g. $n=28, f=5, p=0, s=1$ → $24$.
- **Pooling** (e.g. max of each 2×2) shrinks the map and gives small shift tolerance.
- Why CNN over a plain network: far fewer weights (filter reused everywhere) and it uses spatial structure.

#### RNN detail (beyond slides)
$$h_t = \tanh(W_h h_{t-1} + W_x x_t + b)$$
- Same weights every step; $h_t$ summarises everything so far.
- Problem: **vanishing gradients** → forgets long-range context; LSTM/GRU add gates to fix this.
- Sequential → can't parallelise over time steps (slow to train).

#### Transformer detail (beyond slides)
- **Self-attention**: every token scores how relevant every other token is, then takes a weighted mix:

$$\text{Attention}(Q,K,V) = \text{softmax}\!\Big(\frac{QK^T}{\sqrt{d_k}}\Big)V$$

- Training: all positions in parallel (fast on GPUs). Generation: still one token at a time (autoregressive).
- **Exam answer**: CNNs use sliding filters for local spatial features; RNNs process sequences step by step with a hidden memory; Transformers use self-attention to relate all positions in parallel.

### PyTorch
- Python deep learning framework; **dynamic computation graph** (built as code runs → easy to debug).
- Setup: Python interpreter + packages; isolated **virtual environment** (or Anaconda); IDE optional.

| Block | Meaning |
|---|---|
| **Tensor** | multi-dimensional array of numbers; the data flowing through the network |
| **Module** (`nn.Module`) | reusable component: layer, block or whole model |
| **Model** | modules combined into one network |
| **Forward pass** | input tensor → model → output tensor |
| **autograd** | computes gradients automatically for training |

```python
model = nn.Sequential(
    nn.Linear(4, 3),   # 4 → 3 features
    nn.ReLU(),
    nn.Linear(3, 2))   # 3 → 2 outputs
x = torch.randn(1, 4)  # one sample, 4 numbers
y = model(x)           # forward pass
```
- Shapes: (1, 4) → Linear → (1, 3) → ReLU → (1, 3) → Linear → (1, 2).
- Parameters (beyond slides): Linear(4,3) = $4\times3 + 3 = 15$; Linear(3,2) = $3\times2+2 = 8$; total **23**.

### Dataset & DataLoader
- **Dataset** (map-style): subclass, implement `__getitem__(index)` → one sample, `__len__()` → count.
- **DataLoader**: wraps a Dataset, serves **mini-batches**. Args: `batch_size`, `shuffle`, `num_workers`, `drop_last`.
- **Epoch** = every sample once · **iteration** = one batch.
- $80 \text{ samples} \div 8 = 10$ iterations per epoch. (With 85 samples and batch 8: 11 iterations, or 10 with `drop_last=True`.)

### GPUs
| CPU | GPU |
|---|---|
| few powerful general-purpose cores | thousands of small cores |
| good at varied sequential work | many identical operations on large arrays in parallel |

- Deep learning = huge numbers of matrix operations → GPU is much faster.
```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)    # Module: moves in place
x = x.to(device)    # Tensor: returns a copy → must reassign
```
- Multi-GPU: `nn.DataParallel(model, device_ids=[0,1])` splits each batch across GPUs and gathers outputs (**data parallelism**); `DistributedDataParallel` is recommended for real training.

### Limitations of neural AI
- **Data-hungry** · **expensive** to train/run · **hard to interpret** (black box) · **brittle** (small input changes flip outputs) · **distribution shift** (fails on data unlike training data) · needs **human oversight**.

---

## Week 6 — Modern AI Ecosystem (IR, Agents, RL)

### Information retrieval (IR)
- Match a **query** against a **corpus** of documents and return a **ranked** list, most relevant first.
- Pipeline: **crawl → index → match → rank**.
- **Relevance** ≠ exact keyword match.
- Ranking signals: term overlap (TF-IDF), link signals (PageRank), freshness, location/context, user interactions.
- Documents and query → tokenise & clean → **term vectors** → compare.

### TF-IDF
$$w_{t,d} = \text{tf}_{t,d} \times \log\frac{N}{\text{df}_t}$$

- **TF**: how often term t appears in document d (more → more about that topic).
- **IDF**: N = number of documents, df = documents containing t. Rare word → high IDF; word in every document ("the") → $\log 1 = 0$.
- High weight = frequent **here**, rare **elsewhere**.
- Worked (log base 10, beyond slides): N = 1000.
  - "aardvark": tf = 3, df = 10 → $3 \times \log_{10} 100 = 3 \times 2 = 6$.
  - "the": tf = 20, df = 1000 → $20 \times 0 = 0$.

### Vector space model & cosine similarity
- Every document and the query = a vector, one dimension per term.
- Similar content → vectors point in a similar **direction**.

$$\cos\theta = \frac{\mathbf{A}\cdot\mathbf{B}}{\|\mathbf{A}\|\,\|\mathbf{B}\|}, \qquad \|\mathbf{A}\| = \sqrt{\textstyle\sum a_i^2}$$

- Compares **direction, not length** → a long document isn't favoured just for having more words.
- With non-negative TF-IDF weights, range is 0 (unrelated) to 1 (same direction).
- Ranking tip: $\|q\|$ is the same for every document → only $q\cdot d$ and $\|d\|$ change the order.

#### Worked example 1 — query "dog training"
| term | A | B | C | q |
|---|---|---|---|---|
| dog | 0.8 | 0.0 | 0.4 | 0.7 |
| cat | 0.0 | 0.9 | 0.4 | 0.0 |
| training | 0.6 | 0.1 | 0.2 | 0.6 |

- $\|q\| = \sqrt{0.49 + 0.36} = 0.922$

| | A | B | C |
|---|---|---|---|
| $q \cdot d$ | $0.56 + 0.36 = 0.92$ | $0 + 0.06 = 0.06$ | $0.28 + 0.12 = 0.40$ |
| $\|d\|$ | $\sqrt{0.64+0.36} = 1.000$ | $\sqrt{0.81+0.01} = 0.906$ | $\sqrt{0.16+0.16+0.04} = 0.600$ |
| cos | $0.92/0.922 = 1.00$ | $0.06/0.835 = 0.07$ | $0.40/0.553 = 0.72$ |

- Rank: **A > C > B**.

#### Worked example 2 — query "python code"
| term | A | B | C | q |
|---|---|---|---|---|
| python | 0.8 | 0.3 | 0.6 | 0.6 |
| snake | 0.6 | 0.0 | 0.8 | 0.0 |
| code | 0.0 | 0.4 | 0.8 | 0.8 |

- $\|q\| = \sqrt{0.36+0.64} = 1.000$

| | A | B | C |
|---|---|---|---|
| $q \cdot d$ | 0.48 | $0.18 + 0.32 = 0.50$ | $0.36 + 0.64 = 1.00$ |
| $\|d\|$ | 1.000 | $\sqrt{0.09+0.16} = 0.500$ | $\sqrt{0.36+0.64+0.64} = 1.281$ |
| cos | 0.48 | **1.00** | 0.78 |

- Rank: **B > C > A**. C has the biggest dot product but its long vector (it's also about snakes) lowers its cosine.
- **Exam answer**: cosine similarity ranks documents by the angle between the query and document TF-IDF vectors, so it rewards matching direction (topic) rather than document length.

### AI agents
- An **agent** perceives its environment and acts towards a goal with little step-by-step human help.
- Modern agents often use an **LLM as the reasoning "brain"**.
- Loop: **observe → reason → act → see result → repeat** until the goal or a stop condition.

| Capability | What it does |
|---|---|
| **Planning** | **decompose** goal into sub-tasks → **sequence** them (dependencies) → **adapt**/re-plan when a step fails or new info arrives |
| **Tool use** | call search, code execution, databases, calculators, APIs; read the result back in. Grounds answers in fresh/external data |
| **Short-term memory** | current conversation in the **context window**; limited → long history truncated or summarised |
| **Long-term memory** | stored outside the model (database / **vector store**), retrieved when relevant (= IR), persists across sessions |

### Reinforcement learning (RL)
- Agent takes **action** → environment returns **next state + reward** → repeat.
- Learns by **trial and error**; no labelled correct answers.

| Term | Meaning |
|---|---|
| **State** | the environment's situation |
| **Observation** | what the agent can see (may be incomplete) |
| **Action** | a choice that affects the next state |
| **Reward** | a single number; high = good |
| **Policy π** | strategy: state → action (or action probabilities) |
| **Goal** | policy maximising **expected cumulative reward** |

- **Exploration vs exploitation**: try new actions to learn vs use the best known action. e.g. **ε-greedy**: random action with probability ε (say 0.1), else best known.
- **Discounted return** (beyond slides): later rewards count less, $0 \le \gamma \le 1$:

$$G = r_1 + \gamma r_2 + \gamma^2 r_3 + \dots$$

  - Rewards 1, 0, 10 with $\gamma = 0.9$: $G = 1 + 0 + 0.81 \times 10 = 9.1$.
- **Q-learning update** (beyond slides): $Q(s,a) \leftarrow Q(s,a) + \alpha\,[\,r + \gamma \max_{a'} Q(s',a') - Q(s,a)\,]$
  - $Q = 2, \alpha = 0.5, r = 1, \gamma = 0.9, \max Q(s') = 4$: target $= 1 + 3.6 = 4.6$; $Q = 2 + 0.5(4.6 - 2) = 3.3$.

| | Supervised learning | Reinforcement learning |
|---|---|---|
| Feedback | correct label for every example | reward, often delayed |
| Data | fixed dataset | generated by the agent's own actions |
| Goal | predict labels | maximise long-run reward |

#### RL in action
- **Robotics**: reward = finish task without falling/dropping; learns walking, grasping, balancing; trains in **simulation** then transfers to real robots; copes with noisy sensors.
- **AlphaGo**: reward = win; trained on expert games + **self-play** RL; neural networks estimate policy/value and guide tree search.

### World models — JEPA
- **Joint-Embedding Predictive Architecture**: predicts the **representation** of hidden/future parts, **not the raw pixels**.
- **Self-supervised**: no human labels (hide part of the input, predict it).
- Not an RL algorithm itself; action-conditioned versions predict how representations change after actions → supports **planning**.

### Big picture
- Modern AI = **retrieval** (find facts) + **agents** (reason and act) + **RL** (learn from reward) + **world models** (predict).

---

### Extra search points (revision deck)
- Problem definition has 4 parts: **initial state**, **actions + transition model Result(s, a)**, **goal test**, **path cost**.

| | Tree search | Graph search |
|---|---|---|
| Repeated states | can revisit → loops, repeated work | records reached states, skips repeats |
| Memory | lower | stores explored set |

- **Frontier** = generated but not yet expanded; **explored set** = already expanded.

| Strategy | Complete | Optimal | Time | Space |
|---|---|---|---|---|
| BFS | yes | yes* | $O(b^d)$ | $O(b^d)$ |
| DFS | not in general | no | $O(b^m)$ | $O(bm)$ |
| **Uniform-cost** | yes | yes | $O(b^{1+\lfloor C^*/\varepsilon \rfloor})$ | same |
| **Greedy best-first** | not in general | no | $O(b^m)$ | $O(b^m)$ |
| A* (admissible h) | yes | yes | depends on h | depends on h |

- *BFS optimal only when all step costs are equal. $C^*$ = optimal cost, $\varepsilon$ = smallest step cost.
- **Uniform-cost search** (beyond slides): always expand the lowest **g(n)** (path cost so far) = Dijkstra; = A* with $h = 0$. Optimal for any positive step costs.
- **Strict hill climbing** accepts only improving moves.
