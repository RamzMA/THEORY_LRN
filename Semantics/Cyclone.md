# CS424 – Cyclone: Graph Semantics, Path Conditions, Assertions and Verification

**Covers:** Lecture 10 – Cyclone Part 1 (L1), Lecture 11 – Live Coding 1 (L2), Lecture 12 – Cyclone Part 2 (L3), Lecture 13 – Live Coding 2 (L4)

---

## Week 8 — Cyclone Part 1: Graph and Trace Semantics

### What Cyclone is

- A **verifier** where you describe a system as a **graph** (nodes = states, edges = transitions), then ask it to **find a path** that satisfies some conditions
- Aimed at people **without** a heavy formal-methods background: simple graph notation, readable expressions, light conditions
- Run it at **cyclone.cs.nuim.ie** (the playground)

**Pipeline:** `.cyclone` file → **parser** → **semantic analysis / type checking** → **intermediate representation** → **condition generator** → **SMT solver** (Z3) → **trace generator** (shows the path and variable values).

> Cyclone turns your graph and goal into **logic formulas** and asks an SMT solver whether they can be satisfied.

---

### Nodes

| Modifier | Meaning |
|---|---|
| **abstract** | Pure node, **no code** |
| **normal** | Node **with code** (statements) |
| **start** | **Entry** node of the graph |
| **final** | A node where a path may **end** |

**Rules:**
- **Exactly one start** node
- **Any number of final** nodes
- **abstract** and **normal** can't be used together

**Multiple entry points?** Make one **dummy start** node with edges to each real entry:
```
abstract start node S {}
edge { S -> A }
edge { S -> B }
edge { S -> C }
```

### Edges (`edge` and `trans` mean the same thing)

| Syntax | Meaning |
|---|---|
| `A -> B` | One transition A to B |
| `A -> B, C, D` | A to B, A to C, A to D |
| `A <-> B` | A to B **and** B to A |
| `A <-> B, C, D` | A to each, and each back to A |
| `A -> *` | A to **every** node, **including A** |
| `A -> +` | A to every node **except A** |
| `A -> * [B, C, D]` | A to every node incl. A, **except** B, C, D |
| `A -> + [B, C, D]` | A to every node except A, B, C, D |
| `A -> B where cond;` | **Guarded** edge: only taken when `cond` is true (checked on the store **after** A's body) |

**Equivalences:** `A -> B,C,D` = A→B ∧ A→C ∧ A→D. `A <-> B,C` = A→B ∧ A→C ∧ B→A ∧ C→A. `A -> * [A]` = `A -> +`.

---

### Graph semantics (operational, step by step)

| Concept | Formula | Plain English |
|---|---|---|
| **Graph** | $G = (N, E, s, F)$, $E \subseteq N \times N$, $s \in N$, $F \subseteq N$ | Nodes, edges, **one** start s, final nodes F |
| **Initial configuration** | $\text{Init}^k_G = \{(s, 0)\}$ | Start at s with **0** edges taken |
| **One step** | $\dfrac{(q, q') \in E \quad 0 \le i < k}{(q, i) \to^k_G (q', i+1)}$ | Any outgoing edge can be taken; each edge = **one transition**; stop at i = k |
| **Paths of exactly k** | $\text{Traces}_k(G) = \{(q_0..q_k) \mid q_0 = s, (q_i, q_{i+1}) \in E\}$ | **k edges, k + 1 node visits**, nodes can repeat |
| **Final paths** | $\text{FinalPaths}_k(G) = \{\pi \in \text{Traces}_k \mid q_k \in F\}$ | Path must **end** on a final node. A final node can be passed through earlier |
| **Paths 1 to k** | $\text{Traces}_{1:k}(G) = \bigcup_{j=1}^{k} \text{Traces}_j(G)$ | Used by `upto`; length 0 excluded |

**Transition semantics:** a step follows an edge **and runs the target node's body**:

$$\frac{(q, q') \in E \quad \text{guard}(q, q', \sigma) \quad \langle B(q'), \sigma \rangle \Downarrow \sigma'}{\langle q, \sigma \rangle \to_G \langle q', \sigma' \rangle}$$

- σ = the **store** (current variable values)
- The edge's **guard** (`where`) must hold; no guard = always enabled
- **B(q′)** = the body of the target node, run to get the new store σ′

**Program model:** configuration = ⟨q, σ⟩ = (current node, variable values).

---

### Path conditions (the `condition` part of `check`)

| Operator | Syntax | Meaning |
|---|---|---|
| **Include** | `A -> B` | Path must contain the edge A→B. Invalid path → "no path found" |
| **Exclude** | `!A` or `!(A -> B)` | Path must **not** contain that node/sub-path. **Brackets** needed for a path |
| **Any one** | `A -> _ -> B` | Exactly **one node (any)** between A and B, A and B included |
| **Any one, with exclusions** | `A -> _ [B, C] -> D` | Any node **except** B, C |
| **Occurrence** | `A^{i:j}` or `(path)^{i:j}` | Must occur **between i and j times** (inclusive). `^{i}` = exactly i |
| **Place-left** | `>>i (path)` | Path starts at **index i from the left** (leftmost = 0). Default 0 |
| **Place-right** | `<<i (path)` | Path at **index i from the right** (rightmost = 0). Default 0 |

**Formal meaning of the main ones:**
- **Match one position:** $\text{Match}(p, q) \iff p = q \lor p = \_$
- **Visit A:** some $q_i = A$ anywhere in the path
- **A → B:** some $i$ with $q_i = A$ and $q_{i+1} = B$ (must be a **direct edge**: A→C→B does **not** match)
- **A → _ → B:** some $i$ with $q_i = A$, $q_{i+2} = B$. The middle node can be anything, even A or B

**Index range for place operators:** 0 to n − |path|. Out of range → error ("index is out of bound").

#### Examples (graph S0, S1 with `S0 -> *` and `S1 -> *`, `check for 3`)

| Condition | Path found |
|---|---|
| `(S0 -> S0)` | S0 → S0 → S0 → S1 |
| `( !(S0 -> S0) )` | S0 → S1 → S0 → S1 |
| `(S0 -> _ -> S1)` | S0 → S0 → S0 → S1 |
| `(S0^{2})` | S0 → S0 → S1 → S1 |
| `( >>1(S0 -> S1) )` | S0 → **S0 → S1** → S1 (starts at index 1) |
| `( >>3(S0 -> S1) )` | Error: index out of bound, safe range 0–2 |

#### Occurrence pitfalls

| Expression | Legal? |
|---|---|
| `S0 -> S1^{2} -> S2` | ❌ occurrence in the middle of a path |
| `S0^{2}` | ✅ |
| `(S0)^{1}` | ✅ |
| `(S0 -> S1 -> S2)^{2}` | ✅ |

- **Whole path 3 times:** `(S0 -> S1 -> S0)^{3}`
- **"Between 1 and 3" of a tail:** write the options out with `||`

#### Combining conditions

- `&&`, `||`, `!`, `^` (xor) work on path conditions
- Commas inside `condition(…)` mean **and**
- `let` stores a condition for reuse:
```
let branch1 = S1 -> S3 -> S5;
let task1 = branch1 && branch3;
enumerate for 8 condition (task1 ^ task2) reach (S0)
```

---

### Reach statement

`reach (A, B, …)`: the path must **end on one of these nodes**.

| Situation | Allowed endpoints |
|---|---|
| Final nodes defined **and** reach used | **Union** of both sets |
| Only final nodes | The final nodes |
| Only reach | The reach nodes |
| **Neither** | **Semantic error** |

---

### Checking modes

Cyclone does **bounded** verification, so every check needs a **path length**.

| Mode | Command | Meaning |
|---|---|---|
| **Standard** | `check for k` | Paths of **exactly** length k |
| **Combo** | `check for 3,6,7` | One check over all the listed lengths; **one** solution if any length works |
| **Separation** | `check each 2,9,10` | Each length checked **separately**; can give several solutions |
| **Range** | `check upto k` | All lengths **1 to k**; one solution. **Slow** for big k |
| **Enumeration** | `enumerate for k` | **All** solutions of length k |

> **Practical tip:** `check for k` **stops at the first path** and reports "Found 1 paths" even if others exist. "1 path" only proves uniqueness if the **graph itself** has only one possible path.

---

### Trace semantics: eligible traces

A **trace** τ = ⟨q₀, σ₀⟩ … ⟨qₙ, σₙ⟩ (nodes and the store **after** each node's body).
Goal Q = (Φ, 𝒜, R_eff) = (path condition, assertions, allowed endpoints).

$$
\text{Eligible}_Q(\tau) \iff \tau \models_{path} \Phi \ \land\ \forall a \in \mathcal{A}: \tau \models_{goal} a \ \land\ q_n \in R_{\text{eff}}
$$

A trace is **eligible** (Cyclone reports it) only if **all three** hold:
1. It satisfies the **path condition** (none given = no restriction)
2. **Every** assertion holds on it (none = automatically true)
3. It **ends** on an allowed node (reach set, else final nodes)

- **Invariant violation** on an eligible trace = a **counterexample**
- No eligible trace within the bound → "**No path found**"

#### Worked example (slide 36)

```
graph Example {
    int x;
    start normal node A { x = 1; }
    final normal node B { x = -1; }
    final normal node C { x = 0; }
    edge { A -> B }
    edge { A -> C }
    goal { assert x == 0; check for 1 }
}
```

| Trace | Final node | Final x | x == 0? | Eligible? |
|---|---|---|---|---|
| A → B | B (final) | −1 | No | **No** |
| A → C | C (final) | 0 | Yes | **Yes** |

Eligible trace: τ = ⟨A, {x ↦ 1}⟩ → ⟨C, {x ↦ 0}⟩.

---

## Week 9 — Cyclone Part 2: Verifying Programs and Building Models

### Data types

| Type | Example | Notes |
|---|---|---|
| **int** | `int x = 10;` | Like Java int |
| **real** | `real r = 1.20394;` | Like float |
| **bool** | `bool b = true;` | |
| **enum** | `enum {Mon, Tue, Wed} day;` then `day = #Tue;` | Values written with **#** |
| **record** | `record Point { real x = 0; real y = 0; };` then `Point.x = 1.0;` | Fields: **only primitive and enum** types |
| **bv** (bit vector) | `bv[4] m = 0b1111;` `bv[16] h = 0xffff;` | **Fixed size**; binary, decimal or hex |

**Constants:** `const real PI = 3.1415926;` (primitive types **only**, no const records).

### Functions

```
function name : return_type (arg:type, ...) {
    ...
    return expression;
}
```

**Rules:**
- Declared in the **variable section**, **before** the nodes
- Name must be **unique**; must **return** a value
- **No recursion** (so a recursive function like M(n) must be modelled with a stack counter)
- Can't be used in a **where** clause
- Only over **int, bool, real**

```
function add : int (x:int, y:int) { return x + y; }
function increment : int (x:int) { return add(x, 1); }
```

**`one(...)`**: true if **exactly one** condition in the list is true. Can be nested: `one(x > 0, one(y > 0, y > x))`.

### Variables

All variables are **graph scope**: visible in every node and edge, usable in `where` clauses, invariants and asserts.

> **Tested tip:** a `where` on a **variable declaration** (e.g. `int n where n <= 100;`) constrains the variable in **every** state, not just at the start. Use `assert initial(n) <= 100;` to restrict only the start value.

### Statement semantics (how a node body runs)

Running statements **uses no transitions**; only edges count towards k.

| Statement | Rule | Meaning |
|---|---|---|
| **Empty** | $\langle \text{skip}, \sigma \rangle \Downarrow \sigma$ | Store unchanged. Abstract nodes act like skip |
| **Assignment** | $\dfrac{[\![e]\!]_\sigma = v \quad C(x)(v)}{\langle x := e, \sigma \rangle \Downarrow \sigma[x \mapsto v]}$ | Evaluate e, check x's constraint, update x |
| **Sequence** | $\dfrac{\langle S_1, \sigma \rangle \Downarrow \sigma_1 \quad \langle S_2, \sigma_1 \rangle \Downarrow \sigma_2}{\langle S_1; S_2, \sigma \rangle \Downarrow \sigma_2}$ | Run S₁, pass its store to S₂ |

- **Statements run in order** (sequential). Example: x = 2, run `x = x + 1; y = x;` → **x = 3, y = 3**
- If an assignment breaks a variable's constraint, there's **no** valid run (a later statement can't fix it)

**Graph initialisation:** global declarations give σ_init, then the **start node's body runs at transition 0**. σ_init is kept for `initial(x)`.

### Initial state vs start state

| | Meaning |
|---|---|
| **Initial state** | Variable values **before** the start node runs (from the declarations) |
| **Start state** | The **entry node** of the graph |
| **Final state** | Where you want computation to **stop** |

- `int counter = 0;` + start node `counter++` → counter is **1** after the start node, but **0** in the initial state
- **No initial value** (`int counter;`) → Cyclone **picks** a value that satisfies the goal
- **`initial(x)`** = x's value in the initial state. Plain `x` in an assert = its value in the **final** state

```
goal {
    assert initial(counter) < 0;   // start value was negative
    assert counter >= 2;           // end value is at least 2
    check for 3
}
```

### Assertions: the four forms

Assertions go **only in the goal**. All assertions must hold on the **same trace** (they're combined with **and**). Each is checked on the store **after** a node's body.

| Form | Formula | Meaning | CTL |
|---|---|---|---|
| `assert b;` | $[\![b]\!]_{\sigma_n} = \text{true}$ | True in the **last** state | |
| `assert always b;` | $\forall i: [\![b]\!]_{\sigma_i} = \text{true}$ | True in **every** state (incl. start and end) | **EG** |
| `assert some b;` | $\exists i: [\![b]\!]_{\sigma_i} = \text{true}$ | True in **at least one** state | **EF** |
| `assert b in (S);` | | True **every time** the path is in node S | |

#### One trace, three outcomes (slide 26)

Trace: ⟨A, {x ↦ 1}⟩ → ⟨B, {x ↦ −1}⟩ → ⟨C, {x ↦ 0}⟩

| Assertion | Satisfied? | Why |
|---|---|---|
| `assert x == 0;` | Yes | Final x is 0 |
| `assert always x >= 0;` | **No** | At B, x = −1 |
| `assert some x < 0;` | Yes | At B, x = −1 |

All three in one goal → the trace is **excluded** (the `always` fails).

---

### The two proof styles (most important idea)

| Style | You assert | You want | What it proves |
|---|---|---|---|
| **Witness** | The property you want | **Path found** | It **can** happen (an example). Proves it **always** happens only if there's **one possible path** |
| **Counterexample** | The **opposite** of the property | **No path found** | It **never** fails, within the bound |

> **Exam answer:** "To prove property P holds for all inputs, assert ¬P and run the check. If Cyclone reports *No path found*, no trace within the bound violates P, so P holds up to that bound."

**Padding trick:** `check for k` needs paths of **exactly** k. Add a do-nothing self-loop on the end node (`edge { Done -> Done }`) so runs that finish early can wait there. Then one `check for k` covers every run of length ≤ k. (`check upto k` also works but is much slower.)

**Syntax limits (tested):** **one graph per file** and **one goal per graph**.

---

### Worked models from the lectures

#### Counter (L3 slide 13)

```
graph Example {
    int counter = 0;
    normal start final node S { counter++; }
    edge { S -> S }
    goal { assert (counter >= 3); check for 3 }
}
```
Path: S → S → S → S, **counter = 4** (the start node also runs once, at transition 0).
`normal` is needed because the node has code.

#### Payment refund (L3 slide 28)

```
graph PaymentRefund {
    int balance;
    int amount;
    start normal node Start { balance = 100; amount = 0; }
    normal node SmallPayment { amount = 40;  balance = balance - amount; }
    normal node LargePayment { amount = 150; balance = balance - amount; }
    final normal node Refund { balance = balance + amount; }
    edge { Start -> SmallPayment }
    edge { Start -> LargePayment }
    edge { SmallPayment -> Refund }
    edge { LargePayment -> Refund }
    goal { assert balance == 100; check for 2 }
}
```
- Small: 100 − 40 = 60 → refund → **100** ✓
- Large: 100 − 150 = −50 → refund → **100** ✓
Both paths end at 100. Note the large payment lets the balance go **negative**; a counterexample goal like `assert some balance < 0` would find it.

#### Gate controller (L3 slides 29–31)

```
graph GateController {
    enum {Open, Close} gate;
    enum {Green, Red} light;
    abstract start node Start {}
    normal node LowerGate { gate = #Close; light = #Red; }
    normal node RaiseGate { gate = #Open;  light = #Green; }
    edge { Start -> + }
    edge { LowerGate -> RaiseGate }
    edge { RaiseGate -> LowerGate }
    goal {
        assert some (gate == #Open && light == #Red);
        check for 1,2,3,4 reach (LowerGate, RaiseGate)
    }
}
```
- **Start → +** = Start can go to either gate node
- Asks: is there a path of length 1–4 where the gate is **open while the light is red** (unsafe)?

**Tested result: Cyclone finds a path, Start → RaiseGate.** Why? `gate` and `light` have **no initial values**, so Cyclone is free to pick gate = Open, light = Red for the **start state**, and `some` checks the start state too.

**Fix:** give initial values, e.g. `enum {Open, Close} gate = #Close;` and `enum {Green, Red} light = #Red;`. Then the result is **No path found** = the controller is safe (within 4 steps).

> **Lesson:** an uninitialised variable can be **any** value in the initial state. With `some` or `always`, that start state counts, so always initialise variables unless you mean "any starting value".

---

## Week 9 — Live Coding

### L2 problems

**De-icing taxiways:** find a route that de-ices **every taxiway exactly once**, following its direction.
- Model: **nodes = junctions**, **edges = taxiways**
- Condition: each edge used once → `(A -> B)^{1}` for every edge, path length = number of taxiways (an **Euler path**)

**Package installation:** 6 packages T1–T6, each installed **once**; **T3 immediately after T4**; **T5 before T2**; any first package.
- Model: one node per package, a dummy start to all of them, edges between all packages
- Conditions: each `Ti^{1}`, `(T4 -> T3)`, T5 before T2, `check for 6` (start + 6 installs), and `enumerate` to list **every** valid order

**Typing constraints:** `f(x) { const y = x; return y + 1; }`, with α = type(x), β = type(y), γ = type(y + 1).
- Constraints: α = β (assignment), β = int, γ = int (+ takes and returns ints)
- Unify → **α = β = γ = int** (see type inference notes)

### L4 problems

#### Order matters (x = 2, y = 3)

| Statement | x | y |
|---|---|---|
| start | 2 | 3 |
| x = x + y | 5 | 3 |
| y = x − y | 5 | 2 |
| y = x + y | 5 | 7 |
| x = y − x | 2 | 7 |
| x = x + y | 9 | 7 |
| y = x − y | 9 | 2 |
| x = x − y | **7** | **2** |

**Final: x = 7, y = 2.** Cyclone runs statements **in order**, so it gives the same answer (tested):
```
graph OrderMatters {
    int x = 2;
    int y = 3;
    abstract start node S {}
    normal final node Run {
        x = x + y; y = x - y; y = x + y; x = y - x;
        x = x + y; y = x - y; x = x - y;
    }
    edge { S -> Run }
    goal { assert x == 7 && y == 2; check for 1 }
}
```

#### Computing a square

$$n^2 = 1 + 3 + 5 + \dots + (2n - 1)$$

e.g. 3² = 1 + 3 + 5 = **9**, 5² = 1 + 3 + 5 + 7 + 9 = **25**.

**Model** (tested): add the i-th odd number on each loop.
```
graph Square {
    int n;
    int i = 0;
    int sum = 0;
    abstract start node S {}
    normal node Add { i++; sum = sum + 2*i - 1; }
    abstract final node Done {}
    edge { S -> Add where n >= 1; }
    edge { Add -> Add where i < n; }
    edge { Add -> Done where i == n; }
    edge { Done -> Done }
    goal {
        assert initial(n) >= 1 && initial(n) <= 10;
        assert sum != n * n;      // counterexample
        check for 12
    }
}
```
**No path found** → the formula holds for n = 1 to 10.

#### The 1089 trick

1. Pick a 3-digit number whose **first and last digits differ by at least 2**
2. Reverse it
3. Subtract the smaller from the larger
4. Reverse that result (**keep leading zeros**)
5. Add the last two numbers → **always 1089**

Examples: 543 → 543 − 345 = 198 → 198 + 891 = **1089**. 192 → 291 − 192 = 099 → 099 + 990 = **1089**.

**Model** (lecturer's spec): split n into digits n1, n2, n3; use a non-recursive `reverse` function with `/` and `%`; counterexample goal:
```
assert initial(n1) >= 0 && initial(n1) <= 9;   (same for n2, n3)
assert initial(n) == 100*n1 + 10*n2 + n3;
assert (initial(n1) - initial(n3)) >= 2 || (initial(n3) - initial(n1)) >= 2;
assert (r != 1089);
check for 1
```
**No path found** → always 1089.

---

### Exam practice: the turnstile (past-paper question)

**Story:** arms start **locked**. A **coin** unlocks them. A **push** lets one person through and locks them again. Pushing while locked does nothing.
**Property:** a customer can **never pass without inserting a coin**.

**Variables:**
- `arms`: enum {Locked, Unlocked}, the turnstile's state
- `coins`: number of coins inserted
- `passes`: number of people who have pushed through

```
option-trace=true;
graph Turnstile {
    enum {Locked, Unlocked} arms;
    int coins  = 0;
    int passes = 0;

    normal start node Start { arms = #Locked; }

    normal node Coin        { coins++;  arms = #Unlocked; }  // coin: unlock
    normal node PushThrough { passes++; arms = #Locked; }    // push when unlocked: pass, lock
    abstract node PushLocked {}                              // push when locked: nothing happens

    edge { Start -> Coin }
    edge { Start -> PushLocked }
    edge { Coin -> Coin }            // extra coins: stays unlocked
    edge { Coin -> PushThrough }     // can only pass after a coin
    edge { PushThrough -> Coin }
    edge { PushThrough -> PushLocked }
    edge { PushLocked -> Coin }
    edge { PushLocked -> PushLocked }

    goal {
        // counterexample: at some point more people passed than coins inserted
        assert some (passes > coins);
        check for 10 reach (Coin, PushThrough, PushLocked)
    }
}
```

**Result (tested): No path found** → no run of 10 steps lets anyone pass without paying.
**Sanity check (tested):** adding a wrong edge `Start -> PushThrough` makes Cyclone **find** a counterexample path (Start → PushThrough …), so the goal really catches the bug.

**What to write in the exam:**
1. Define every variable and what it means
2. One node per state/event, with edges matching the state diagram
3. The property as a **counterexample**: `assert some (passes > coins)`, and explain "No path found = property holds within the bound"

---

## Appendix — SMT-LIB (on the exam, not yet in these slides)

**Past papers** ask you to encode formulas in SMT-LIB 2. Cyclone uses an SMT solver underneath, so this is the same idea written directly.

| Need | SMT-LIB |
|---|---|
| Variable | `(declare-const x Int)` / `(declare-const a Bool)` |
| Function | `(declare-fun P (Int Bool) Bool)` (argument types, then return type) |
| Constraint | `(assert ...)` |
| Operators | Prefix: `(+ x y)`, `(>= x y)`, `(and ...)`, `(or ...)`, `(not a)`, `(=> p q)`, `(= x y)`, `(distinct x y)` |
| Quantifiers | `(forall ((x Int) (y Bool)) ...)`, `(exists ((x Int)) ...)` |
| Run | `(check-sat)` then `(get-model)` |

**Past-paper answers** (checked with Z3, all parse and are sat):

$x + y \ge z + y$ where $x \ge y \land y \ge z$:
```lisp
(declare-const x Int)
(declare-const y Int)
(declare-const z Int)
(assert (>= (+ x y) (+ z y)))
(assert (and (>= x y) (>= y z)))
(check-sat)
```

$(\lnot a \lor \lnot b \lor c) \land (a \lor \lnot c)$:
```lisp
(declare-const a Bool)
(declare-const b Bool)
(declare-const c Bool)
(assert (and (or (not a) (not b) c) (or a (not c))))
(check-sat)
```

$\forall x{:}Int, y{:}Bool.\ P(x, y) \to (Q(y) \land Z(y))$:
```lisp
(declare-fun P (Int Bool) Bool)
(declare-fun Q (Bool) Bool)
(declare-fun Z (Bool) Bool)
(assert (forall ((x Int) (y Bool)) (=> (P x y) (and (Q y) (Z y)))))
(check-sat)
```

$\exists x{:}Int, y{:}Int.\ T(x, U(x, y)) \ne V(y)$:
```lisp
(declare-fun T (Int Int) Int)
(declare-fun U (Int Int) Int)
(declare-fun V (Int) Int)
(assert (exists ((x Int) (y Int)) (not (= (T x (U x y)) (V y)))))
(check-sat)
```

> **Watch out:** everything is **prefix** (operator first), `→` is `=>`, `≠` is `(not (= ...))` or `distinct`, and **declare functions before** using them.
