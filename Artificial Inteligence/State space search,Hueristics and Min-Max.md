# CS404 Weeks 1–3

## Week 1 — State Space Search

**AI** = perceive, reason, learn, act. Lenses: reasoning, learning, decision making, perception.
**NLP** = understand/generate language: meaning, tokenisation/parsing, embeddings, speech.

**Gardner**: 8 independent intelligences. Good at one task ≠ intelligent.
**Turing Test**: judge can't tell machine from human → "intelligent". Tests behaviour, not understanding.
**Chinese Room (Searle)**: rule-following ≠ understanding. Systems reply: the whole system understands.

**History**: 1956 Dartmouth · 60s–70s GPS, expert systems, AI winter · 80s backprop · 1997 Deep Blue · 2010s deep learning, AlphaGo, transformers (2017) · 2020s LLMs
**Ethics**: fairness, transparency, accountability, privacy.

### Problem formulation
- Initial state, goal test, operators (+ state space, transition model, costs)
- Operator: state → successor. Successor function = all states one move away
- State space: nodes = states, edges = moves. Solution = path start → goal

### Puzzles
| Puzzle | State | Goal |
|---|---|---|
| Farmer/Fox/Goose/Beans | items per bank | all across, nothing eaten |
| Missionaries & Cannibals | (M, C, boat), left bank | (3,3,L) → (0,0,R), M never outnumbered |
| Jugs 5 & 3 | (a, b) | (4, \*) |
| 8-puzzle | tile layout | ordered |
| Romania | city | Bucharest, min km |

- Farmer: Goose → back → Fox → **Goose back** → Beans → back → Goose (7 crossings)
- Jugs: (0,0)(5,0)(2,3)(2,0)(0,2)(5,2)(4,3)
- 8-puzzle representation: int / string / list / 2-D array

### Generate & Test
- Generator proposes candidates; tester checks the goal; strategy picks the next
- Systematic (all, no repeats) → complete
- Exponential space → heuristics order candidates
- Partial solution = extendable path; complete solution = reaches the goal
- Recursion: generate successors, recurse on each → search tree. Base cases: goal / dead end / depth limit. Fail → return to caller, try next = backtracking. Call stack = current path

### Blind search
- Tree terms: root, children, leaves, depth. Nodes ≈ b^d. Chess ≈ 10^123 sequences
- DFS: stack/recursion. A(B(D,E),C(F,G)) → A B D E C F G
- BFS: queue, shallowest goal first. → A B C D E F G

| | Complete | Optimal | Time | Space |
|---|---|---|---|---|
| DFS | No | No | b^m | bm |
| BFS | Yes | Yes\* | b^d | b^d |
| Depth-limited | No | No | b^l | bl |
| Iterative deepening | Yes | Yes\* | b^d | bd |
\*equal step costs

---

## Week 2 — Heuristics & A\*

Reachable states: 8-puzzle 9!/2 = 181,440 · 15-puzzle ~10^13 · chess ~10^47

### Heuristics
- h(n) = estimated cost to goal; h(goal) = 0
- Good: cheap, estimates remaining cost, problem-specific
- Straight-line distance (routes) · Hamming = misplaced tiles · Manhattan = Σ row + col distance
- Evaluation function ranks states: greedy uses h, A\* uses g + h

### Greedy best-first
- Expand the smallest h on a global priority queue. Ignores g
- Fast, not optimal, misled by bad h
- Romania: Arad–Sibiu–Fagaras–Bucharest = **450**; optimal via Rimnicu–Pitesti = **418**

### A\*
**f = g + h** (cost so far + estimate to goal)
1. OPEN = {start}, g = 0
2. Pop the lowest f; if it's the goal, stop
3. For each neighbour: g′ = g + c. If new or cheaper → update g, f, parent; (re)insert into OPEN
4. Current → CLOSED. OPEN empty → fail

| Expand | OPEN |
|---|---|
| — | Arad 366 |
| Arad | Sibiu 393 |
| Sibiu | Rimnicu 413, Fagaras 417 |
| Rimnicu | Fagaras 417, Pitesti 417 |
| Fagaras | Pitesti 417, Bucharest 450 |
| Pitesti | Bucharest 418 |
| Bucharest | stop → **418** |

- Complete: finite graph, costs ≥ 0
- Optimal: admissible h, reopen cheaper paths, stop when the goal is popped

### Admissibility
- h(n) ≤ h\*(n): never overestimates
- Proof: an optimal-path node n on OPEN has f(n) ≤ C\* < g(G) for any suboptimal goal G → n is popped first
- Counter-example: h(Pitesti) = 200 → f = 517 > 450 → wrong answer
- Tighter → fewer expansions

### Hamming vs Manhattan
- Both admissible; Manhattan ≥ Hamming → dominates
- Example: Hamming 5, Manhattan 9
- Nodes expanded: BFS 12,000 · Greedy 1,500 · A\*+Hamming 540 · A\*+Manhattan 113

### Designing heuristics
- Relax a rule → exact cost of the easier problem (Manhattan, straight-line)
- Dominance: h₂ ≥ h₁, both admissible → use h₂
- Variants: Weighted A\* (g + w·h, cost ≤ w·C\*) · IDA\* (low memory) · D\* Lite (replanning)

### Rubik's cube heuristics (Jan 2026 Q1b)
| | Strength | Weakness |
|---|---|---|
| i) largest matching group per face | rewards uniformity, cheap | ignores which colour → rewards wrong progress |
| ii) distinct colours per face (min) | cheap, minimum = solved | coarse, plateaus |
| iii) matches the centre square | centres fixed → measures the real goal, fine-grained | one turn moves 20 stickers → local maxima |
**Pick iii.**

---

## Week 3 — Adversarial Search

| Search | Games |
|---|---|
| 1 agent | 2 alternating agents |
| goal test | terminal utilities |
| min path cost | max utility vs opponent |
| A\* | minimax |

Scope: 2-player, zero-sum, deterministic, perfect information.

| Game | b | d | Size |
|---|---|---|---|
| Tic-tac-toe | 9 | 9 | ≤ 9! (solved: draw) |
| Connect Four | 7 | 42 | solved: 1st player wins |
| Chess | 35 | 80 | ~10^120 |
| Go | 250 | 150 | ~10^360 |

- Utility: +1 / 0 / −1 for MAX
- Ply = one move. ▲ MAX takes the max, ▼ MIN takes the min, ■ terminal = utility
- **Label MAX/MIN from the triangles**; levels may not alternate (Jan 2026 node K)

### Minimax
```
MINIMAX(n):
  if TERMINAL(n): return Utility(n)
  if MAX: return max(MINIMAX(child))
  if MIN: return min(MINIMAX(child))
```
- 3 12 8 | 2 4 6 | 14 5 2 → MIN 3, 2, 2 → root 3
- Complete if the tree is finite; optimal vs an optimal opponent; time b^d; space bd

### Depth limit & evaluation
- Stop at depth d; an evaluation function scores the leaves
- Chess material: P 1, N 3, B 3, R 5, Q 9 (+ king safety, mobility, pawn structure)
- Optimal only for the tree searched

### Quiescence search (not in slides)
- Horizon effect: the evaluation is wrong at a noisy cut-off (capture or threat just past the depth)
- Fix: keep searching only captures/checks until quiet, then evaluate

### Alpha-beta
- Same value as minimax, fewer nodes
- α = MAX floor (only rises), β = MIN ceiling (only falls). Root: −∞, +∞
- MAX: α = max(α, v). MIN: β = min(β, v). **Prune when α ≥ β**
- 2-ply shortcut: at a MIN node, a leaf ≤ α → prune its remaining siblings
```
MAX-VALUE(n, α, β):
  if TERMINAL(n): return Utility(n)
  v = −∞
  for c in children:
    v = max(v, MIN-VALUE(c, α, β))
    α = max(α, v)
    if α ≥ β: return v
  return v
```

| Tree | MIN values | Root | Pruned |
|---|---|---|---|
| 3 12 8 \| 2 4 6 \| 14 5 2 | 3, ≤2, 2 | 3 | 4, 6 |
| 5 6 9 \| 7 4 8 \| 2 10 1 | 5, ≤4, ≤2 | 5 | 8, 10, 1 |
| 10 2 1 \| 8 7 4 \| 9 6 5 | 1, 4, 5 | 5 | none |

### Move ordering
- Best moves first → best case b^(d/2) → about 2× the depth
- Worst moves first → b^d
- Ordering: captures, checks, threats, previous cut-off moves; iterative deepening

### Engines
- **Deep Blue** 1997: alpha-beta, custom chips, hand-tuned evaluation, 200M positions/s, 12–14 ply
- **AlphaGo** 2016: MCTS + neural nets, 4–1 vs Lee Sedol
- **AlphaZero**: self-play, learned chess/shogi/Go
- **Stockfish**: alpha-beta + NNUE

### Beyond
- Chance → expectiminimax: V = Σ pᵢVᵢ
- Hidden information → poker (Libratus 2017)
- Huge b → MCTS
