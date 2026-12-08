# CS424 – Register Allocation: Liveness, Interference Graphs and Graph Colouring

**Covers:** Lecture 9 – Advanced Topics: Register Allocation (ra)

---

## Week 7 — Register Allocation

### The problem

Values must be stored between where they're **defined** and where they're **used**. Two options:
1. **Memory:** store at definition, load at every use (slow)
2. **Registers:** keep the value in a register (fast)

**Registers > memory > disk** in speed, but there are **very few registers**. **Register allocation (RA)** decides which values get registers, and it has a direct impact on performance.

### The idea

- Replace **temporary variables** with a fixed set of **registers**
- A variable is **live** if its value **might still be needed later**
- **Two variables that are live at the same time cannot share a register**
- When a temporary **dies** (no more uses), its register can be **reused**

**Example (slide 4):**
```
(1) a = c + d
(2) e = a + b
(3) f = e - 1
```
If a dies after (2) and e dies after (3), then a, e and f are never live together → all can use **r1**:
```
r1 = c + d
r1 = r1 + b
r1 = r1 - 1
```

---

### Liveness analysis

**Definitions** for a statement n:
- **USE(n)** = variables **read** by n
- **DEF(n)** = variables **written** by n
- **IN(n)** = variables live **just before** n
- **OUT(n)** = variables live **just after** n

**Liveness equations:**

$$
\text{IN}(n) = \text{USE}(n) \cup \big(\text{OUT}(n) - \text{DEF}(n)\big)
$$

$$
\text{OUT}(n) = \bigcup_{s \in \text{Succ}(n)} \text{IN}(s)
$$

> **In plain English:** live before n = what n reads, plus anything live after n that n doesn't overwrite. Live after n = whatever is live at the start of the next statement(s).

**Work backwards** from the last statement (OUT of the last statement = ∅).

#### Worked example (slides 6–9)

```
(1) a = c + d
(2) e = a + b
(3) f = e - a
```

**Statement (3):** USE = {e, a}, DEF = {f}, OUT(3) = ∅ (last statement)
$$\text{IN}(3) = \{e, a\} \cup (\emptyset - \{f\}) = \{a, e\}$$

**Statement (2):** USE = {a, b}, DEF = {e}, OUT(2) = IN(3) = {a, e}
$$\text{IN}(2) = \{a, b\} \cup (\{a, e\} - \{e\}) = \{a, b\} \cup \{a\} = \{a, b\}$$

**Statement (1):** USE = {c, d}, DEF = {a}, OUT(1) = IN(2) = {a, b}
$$\text{IN}(1) = \{c, d\} \cup (\{a, b\} - \{a\}) = \{c, d\} \cup \{b\} = \{b, c, d\}$$

| n | Statement | IN(n) | OUT(n) |
|---|---|---|---|
| 1 | a = c + d | {b, c, d} | {a, b} |
| 2 | e = a + b | {a, b} | {a, e} |
| 3 | f = e − a | {a, e} | ∅ |

**a and e are both live after (2)** → they **can't share a register**:
```
r1 = c + d        (a in r1)
r2 = r1 + b       (e in r2)
r1 = r2 - r1      (f can reuse r1: a is dead after this)
```

**Too many live variables, not enough registers?** **Split the live range** by storing a value to memory (spilling).

---

### Interference graph

- **Nodes** = variables
- **Edge** between two variables if they **interfere**:
  - both live at the start, **or**
  - both in **OUT(n)** for some n, **or**
  - one is **defined** at n while the other is in **OUT(n)**
- **Colour** each node = assign a **register**
- **Adjacent nodes can't have the same colour** (same register)

#### Example (slide 12)

| Instruction | Live variables |
|---|---|
| b = a + 3 | a |
| c = b * b | a, b |
| b = c * 3 | a, c |
| return b − a | a, b |

- a is live with b → edge **a–b**
- a is live with c → edge **a–c**
- b and c are never live together → **no edge**

**Colouring with 2 registers:** a = register 1, b = register 2, c = register 2 ✅

---

### Graph colouring is hard

**Goals:**
1. Find a colouring whenever one exists
2. Find the **optimum** (fewest colours)
3. Detect when the graph is **not k-colourable** (not enough registers)

**In general, k-colouring is NP-complete.** In the worst case you try every possible colouring. Same difficulty class as Sudoku or checking a propositional formula is valid.

#### Reducing 3-colouring to SAT (slide 14)

For each node x with colours c₁, c₂, c₃ (variable $x_{c_i}$ = "x has colour cᵢ"):

1. **At least one colour:**
$$x_{c_1} \lor x_{c_2} \lor x_{c_3}$$

2. **Exactly one colour** (intended: only one of the three is true):
$$(x_{c_1} \lor \lnot x_{c_2} \lor \lnot x_{c_3}) \land (\lnot x_{c_1} \lor x_{c_2} \lor \lnot x_{c_3}) \land (\lnot x_{c_1} \lor \lnot x_{c_2} \lor x_{c_3})$$

3. **For each neighbour y, not the same colour:**
$$\lnot(x_{c_1} \land y_{c_1}) \land \lnot(x_{c_2} \land y_{c_2}) \land \lnot(x_{c_3} \land y_{c_3})$$

Conjoin all of these into $G_\varphi$:

$$G \text{ is 3-colourable} \iff G_\varphi \text{ is satisfiable}$$

> A simpler standard way to force "at most one colour" (beyond the slides): $\lnot x_{c_1} \lor \lnot x_{c_2}$, $\lnot x_{c_1} \lor \lnot x_{c_3}$, $\lnot x_{c_2} \lor \lnot x_{c_3}$ (no two colours at once).

---

### Kempe's algorithm (k colours)

1. **Simplify:** find a node with **at most k − 1 edges**, remove it, and **push it on a stack**. Repeat.
2. **Why it works:** a node with ≤ k − 1 neighbours can **always** be coloured once its neighbours are, since at least one of the k colours is free.
3. **Select:** pop nodes one by one and give each a colour **not used by its neighbours**. Repeat until the stack is empty.

If you get stuck (every node has ≥ k edges), the graph **might not** be k-colourable → a value may need **spilling** to memory.

#### Worked example (slides 16–26), k = 2 registers

Graph edges: **a–b, a–c, b–d, b–e**

```
        a
       / \
      b   c
     / \
    d   e
```

**Simplify (push, each node has ≤ 1 edge at that moment):**

| Step | Remove | Its edges now | Stack (top first) |
|---|---|---|---|
| 1 | c | 1 (a) | c |
| 2 | e | 1 (b) | e c |
| 3 | a | 1 (b) | a e c |
| 4 | b | 1 (d) | b a e c |
| 5 | d | 0 | d b a e c |

**Select (pop and colour):**

| Pop | Neighbours already coloured | Colour |
|---|---|---|
| d | none | register 2 |
| b | d (reg 2) | **register 1** |
| a | b (reg 1) | **register 2** |
| e | b (reg 1) | **register 2** |
| c | a (reg 2) | **register 1** |

**Result:** a, d, e → register 2; b, c → register 1. No neighbours share a register ✅

---

### Using a SAT/SMT solver

Encode the graph as a set of constraints Φ and let a solver find a colouring:

$$f(G) \iff \Phi$$

**Algorithm (slide 28):**
```
Φ ← ∅
for each node n:
    add  φn ≥ 1 ∧ φn ≤ k          (n gets a colour from 1 to k)
    for each neighbour a of n:
        if edge ⟨n,a⟩ not marked yet:
            mark ⟨n,a⟩ and ⟨a,n⟩
            add  φa ≠ φn           (neighbours get different colours)
result = SMTSolve(Φ)
```

$$G \text{ is k-colourable} \iff \Phi \text{ is satisfiable}$$

Here φₙ is an **integer** variable (the register number), which is why **SMT** (integers) is more natural than plain SAT (booleans only).

#### What this looks like in SMT-LIB (beyond the slides)

For the a–b, a–c example with k = 2:
```lisp
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(assert (and (>= a 1) (<= a 2)))
(assert (and (>= b 1) (<= b 2)))
(assert (and (>= c 1) (<= c 2)))
(assert (distinct a b))
(assert (distinct a c))
(check-sat)
(get-model)
```
Result: **sat**, e.g. a = 1, b = 2, c = 2.

---

### Examples from the slides

- **Not 2-colourable (slide 30):** 2 registers aren't enough. A graph is 2-colourable **only if it has no odd-length cycle**; a **triangle** (three nodes all joined) is the simplest one and already needs 3 colours.
- **3-colourable (slide 31):** a bigger graph that works with 3 registers.

**Takeaways:**
1. Register allocation is **difficult**
2. It is the **graph colouring** problem (like Sudoku, complex networks)
3. It is **decidable** (you can always check every colouring, just slowly)
