# CS424 – SLR Parsing: LR(0) Items, Closure, Goto and the SLR Table

**Covers:** Lecture 5 – LR Parsing (SLR), slides 1–21

---

## Week 4 — SLR Parsing

### LR(k): what the letters mean

- **L** = scan the input **left to right**
- **R** = build a **rightmost derivation in reverse** (bottom-up)
- **k** = number of **lookahead** symbols. If k is left out, **k = 1**

**Why LR is good:**
- Works for almost every programming-language construct you can write a CFG for
- Most general **non-backtracking** shift-reduce method
- Handles **more grammars than LL** (predictive) parsers
- Finds a syntax error **as early as possible** in a left-to-right scan

**Main drawback:** far too much work to build the table by hand (except in exams).

### LR(k) vs LL(k)

| | LL(k) | LR(k) |
|---|---|---|
| When it picks a rule | After seeing only the **first k symbols** of what the rule's right side makes | After seeing **all** of what the right side makes, plus k symbols of lookahead |
| Left recursion | ❌ Can't handle it | ✅ Fine |
| Power | Weaker | **Stronger**: LR grammars describe more languages |

> **Exam answer:** LR waits until it has seen the whole right-hand side before deciding; LL must decide from the first k symbols. So LR has more information and accepts more grammars.

### The grammar used throughout

$$
\begin{aligned}
(0)\ & E' \to E \\
(1)\ & E \to E + T \\
(2)\ & E \to T \\
(3)\ & T \to T * F \\
(4)\ & T \to F \\
(5)\ & F \to (E) \\
(6)\ & F \to \textbf{id}
\end{aligned}
$$

**Rule (0) is the augmented rule.** It gives the parser one clear "finished" point: when $E' \to E\cdot$ is complete and the input is `$`, **accept**.

### The idea behind building the table

- The table from the last deck is built with two functions: **closure** and **goto**.
- **Closure** works out every rule that could be in use at this point.
- **Goto** works out which state you move to after seeing a symbol. It's like building a **DFA transition table**.
- **Same idea as LL:** work out everything that could happen *before* parsing starts, so parsing is deterministic (fast). The trade-off is **space** for the table.

---

### LR(0) items

An **item** is a rule with a **dot** • showing how far through it you are.

| Item | Meaning |
|---|---|
| $T \to \cdot T * F$ | Haven't started this rule |
| $T \to T \cdot * F$ | Seen a T, expecting `*` |
| $T \to T * \cdot F$ | Seen T *, expecting an F |
| $T \to T * F \cdot$ | Complete, so **reduce** |

**A state** = a set of items = a **bookmark** for "where am I and what can come next". There can be several items in one state because the parser may be part-way through several rules at once.

---

### Closure

**Rules (slide 7):**
1. Every item in I goes into closure(I).
2. If $A \to \alpha \cdot B \beta$ is in closure(I) and $B \to \gamma$ is a rule, add $B \to \cdot \gamma$. **Repeat until nothing new is added.**

> **In plain English:** if the dot is right before a **non-terminal**, you're about to read one, so add **all of its rules** with the dot at the start. Dot before a **terminal** or at the **end** → add nothing.

#### Worked example: closure({ E′ → ·E }) = I₀

| Step | Item checked | After the dot | Add |
|---|---|---|---|
| Start | $E' \to \cdot E$ | E | $E \to \cdot E + T$, $E \to \cdot T$ |
| 1 | $E \to \cdot E + T$ | E | already added |
| 2 | $E \to \cdot T$ | T | $T \to \cdot T * F$, $T \to \cdot F$ |
| 3 | $T \to \cdot T * F$ | T | already added |
| 4 | $T \to \cdot F$ | F | $F \to \cdot (E)$, $F \to \cdot \textbf{id}$ |
| 5 | $F \to \cdot (E)$, $F \to \cdot \textbf{id}$ | `(`, id (terminals) | nothing → **stop** |

$$
I_0 = \{\, E' \to \cdot E,\ E \to \cdot E + T,\ E \to \cdot T,\ T \to \cdot T * F,\ T \to \cdot F,\ F \to \cdot(E),\ F \to \cdot\textbf{id} \,\}
$$

**The chain:** E needs E's rules → T needs T's rules → F needs F's rules → terminals → stop.

---

### Goto

$$
\text{goto}(I, X) = \text{closure}\big(\{\, A \to \alpha X \cdot \beta \mid A \to \alpha \cdot X \beta \in I \,\}\big)
$$

**Three steps:**
1. **Pick** the items in I with **X right after the dot**
2. **Move the dot** past X
3. Take the **closure**

X can be a **terminal or a non-terminal**.

#### Worked example (slide 11): goto(I, +) where I = { E′ → E· , E → E · + T }

| Item | After the dot | Use? |
|---|---|---|
| $E' \to E \cdot$ | nothing | ❌ |
| $E \to E \cdot + T$ | **+** | ✅ |

Move the dot → $E \to E + \cdot T$. Dot is before T → closure adds T's rules, then F's rules:

$$
\{\, E \to E + \cdot T,\ T \to \cdot T * F,\ T \to \cdot F,\ F \to \cdot(E),\ F \to \cdot\textbf{id} \,\} = I_6
$$

---

### Building all the states (slides 12–17)

**Method:**
1. $I_0$ = closure({ E′ → ·E })
2. For each state, take **every symbol right after a dot** and do goto on it
3. **New set → new number. Same set as an existing state → reuse that number**
4. Repeat until no new states appear

#### The 12 states

| State | Items | Made by |
|---|---|---|
| **I₀** | E′ → ·E, E → ·E + T, E → ·T, T → ·T * F, T → ·F, F → ·(E), F → ·id | closure(E′ → ·E) |
| **I₁** | E′ → E·, E → E · + T | goto(I₀, E) |
| **I₂** | E → T·, T → T · * F | goto(I₀, T) |
| **I₃** | T → F· | goto(I₀, F) |
| **I₄** | F → (·E), E → ·E + T, E → ·T, T → ·T * F, T → ·F, F → ·(E), F → ·id | goto(I₀, `(`) |
| **I₅** | F → id· | goto(I₀, id) |
| **I₆** | E → E + ·T, T → ·T * F, T → ·F, F → ·(E), F → ·id | goto(I₁, +) |
| **I₇** | T → T * ·F, F → ·(E), F → ·id | goto(I₂, *) |
| **I₈** | F → (E·), E → E · + T | goto(I₄, E) |
| **I₉** | E → E + T·, T → T · * F | goto(I₆, T) |
| **I₁₀** | T → T * F· | goto(I₇, F) |
| **I₁₁** | F → (E)· | goto(I₈, `)`) |

**Gotos that reuse an old state:**
- goto(I₄, T) = I₂, goto(I₄, F) = I₃, goto(I₄, `(`) = I₄, goto(I₄, id) = I₅
- goto(I₆, F) = I₃, goto(I₆, `(`) = I₄, goto(I₆, id) = I₅
- goto(I₇, `(`) = I₄, goto(I₇, id) = I₅
- goto(I₈, +) = I₆
- goto(I₉, *) = I₇

**No gotos from** I₃, I₅, I₁₀, I₁₁ (every dot at the end → these are **reduce** states).

#### All gotos in one table (the DFA)

| From | E | T | F | ( | id | + | * | ) |
|---|---|---|---|---|---|---|---|---|
| I₀ | 1 | 2 | 3 | 4 | 5 | | | |
| I₁ | | | | | | 6 | | |
| I₂ | | | | | | | 7 | |
| I₄ | 8 | 2 | 3 | 4 | 5 | | | |
| I₆ | | 9 | 3 | 4 | 5 | | | |
| I₇ | | | 10 | 4 | 5 | | | |
| I₈ | | | | | | 6 | | 11 |
| I₉ | | | | | | | 7 | |

> **Why I₄ is big:** after moving the dot you get F → (·E). The dot is before E, so closure adds the same chain as I₀.

> **Why I₈ ≠ I₂-style reuse:** two sets are the same state **only if every item matches**. I₂ = {E → T·, T → T·*F} and I₈ = {F → (E·), E → E·+T} are different.

---

### SLR parsing table construction (slide 18)

**SLR = Simple LR.** It uses LR(0) items plus **FOLLOW** sets.

For each state $I_i$ (row i):

| Rule | If the state has… | Fill in |
|---|---|---|
| **(a) Shift** | $A \to \alpha \cdot a \beta$, a is a **terminal**, goto($I_i$, a) = $I_j$ | action[i, a] = **sj** |
| **(b) Reduce** | $A \to \alpha \cdot$ (dot at end), A ≠ S′ | action[i, x] = **reduce A → α** for every x in **FOLLOW(A)** |
| **(c) Accept** | $S' \to S \cdot$ | action[i, $] = **acc** |
| **(3) Goto** | goto($I_i$, A) = $I_j$, A a **non-terminal** | goto[i, A] = **j** |
| **(4) Error** | anything not filled | blank = **error** |

**Start state** = the one containing $S' \to \cdot S$ (I₀).

#### FOLLOW sets needed

| | FOLLOW | Why |
|---|---|---|
| E | { +, ), $ } | E′ → E gives $; E → E + T gives +; F → (E) gives ) |
| T | { +, *, ), $ } | T → T * F gives *; E → T gives FOLLOW(E) |
| F | { +, *, ), $ } | T → F gives FOLLOW(T) |

#### Filling the rows (slides 19–21)

**Row 0** (I₀): dot before `(` → s4, dot before id → s5. Dot before E, T, F → goto 1, 2, 3. No complete items → no reduces.

**Row 1** (I₁):
- $E' \to E\cdot$ → **acc** under $
- $E \to E \cdot + T$ → **s6** under +

**Row 2** (I₂):
- $T \to T \cdot * F$ → **s7** under *
- $E \to T \cdot$ → **r2** under FOLLOW(E) = { +, ), $ }

> **Why only FOLLOW(E)?** Reducing T to E only makes sense if the next input can come **after an E**. If the next input is `*`, the T isn't finished (it's part of T * F), so shift instead. That's precedence, worked out from FOLLOW.

**The rest:**

| State | Key item | Entry |
|---|---|---|
| 3 | T → F· | r4 under +, *, ), $ |
| 4 | F → (·E) + closure | s4 on `(`, s5 on id; goto E=8, T=2, F=3 |
| 5 | F → id· | r6 under +, *, ), $ |
| 6 | E → E + ·T + closure | s4 on `(`, s5 on id; goto T=9, F=3 |
| 7 | T → T * ·F + closure | s4 on `(`, s5 on id; goto F=10 |
| 8 | F → (E·), E → E·+T | s11 on `)`, s6 on + |
| 9 | E → E + T·, T → T·*F | r1 under +, ), $; s7 on * |
| 10 | T → T * F· | r3 under +, *, ), $ |
| 11 | F → (E)· | r5 under +, *, ), $ |

#### The finished table

| State | id | + | * | ( | ) | $ | | E | T | F |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | s5 | | | s4 | | | | 1 | 2 | 3 |
| 1 | | s6 | | | | acc | | | | |
| 2 | | r2 | s7 | | r2 | r2 | | | | |
| 3 | | r4 | r4 | | r4 | r4 | | | | |
| 4 | s5 | | | s4 | | | | 8 | 2 | 3 |
| 5 | | r6 | r6 | | r6 | r6 | | | | |
| 6 | s5 | | | s4 | | | | | 9 | 3 |
| 7 | s5 | | | s4 | | | | | | 10 |
| 8 | | s6 | | | s11 | | | | | |
| 9 | | r1 | s7 | | r1 | r1 | | | | |
| 10 | | r3 | r3 | | r3 | r3 | | | | |
| 11 | | r5 | r5 | | r5 | r5 | | | | |

#### Quick rules for a row

| Item looks like | Entry |
|---|---|
| ·terminal | **s(goto number)** under that terminal |
| ·NonTerminal | **goto number** under that non-terminal |
| A → …· | **r(rule number)** under every terminal in **FOLLOW(A)** |
| S′ → S· | **acc** under $ |

---

### Conflicts: when a grammar is not SLR

If **one box gets two entries**, the grammar is **not SLR** (same idea as two rules in one LL(1) box).

| Conflict | Cause |
|---|---|
| **Shift/reduce** | One item wants to shift on x, another complete item has x in its FOLLOW |
| **Reduce/reduce** | Two complete items in the same state share a terminal in their FOLLOW sets |

#### Classic example (beyond the slides)

```
(1) S → L = R    (2) S → R    (3) L → * R    (4) L → id    (5) R → L
```

State I₂ = { S → L · = R , R → L · }
- S → L · = R → **shift** on `=`
- R → L · → **reduce** under FOLLOW(R) = { =, $ }

Both want **[2, =]** → **shift/reduce conflict** → **not SLR**.

**Why:** FOLLOW(R) contains `=` because of `*id = id` (the R inside `* R` comes before `=`). SLR mixes every place R can appear. At the start of a statement, an R can never be followed by `=`, but SLR can't tell. The grammar is **not ambiguous**; SLR is just too weak. **LR(1)** fixes it by giving each item its own lookahead.

---

### Exam checklist: computing all states

1. **Augment** the grammar (E′ → E) if not given
2. **I₀** = closure of E′ → ·E, and show the chain (E → T → F)
3. For each state, list **every symbol after a dot** and do goto on each
4. **Write which goto made each state** ("I₆ = goto(I₁, +)") — this is "show details of your computation"
5. **Check for repeats** before giving a new number
6. Stop when no new states appear. **This grammar gives 12 states (I₀–I₁₁)**
7. If only the **first 4 states** are asked for: I₀, I₁, I₂, I₃
