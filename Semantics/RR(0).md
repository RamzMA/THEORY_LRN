# CS424 – LR Parsing (Shift-Reduce)

*Slides: 4 – LR, pages 1–21*

---

## 1. Bottom-up parsing (slides 2–4)

- **LL (top-down):** start at S, expand rules until you reach the input.
- **LR (bottom-up):** start at the **input** and squash it back up to **S**.

### Example (slide 3)

```
S → aABe
A → Abc | b
B → d
```

Input `abbcde`, going backwards to S:

| String | Replace | Using |
|---|---|---|
| a**b**bcde | first `b` → A | A → b |
| a**Abc**de | `Abc` → A | A → Abc |
| aA**d**e | `d` → B | B → d |
| **aABe** | whole thing → S | S → aABe |
| S | done ✓ | |

### Reduction (slide 4)

**Reduction** = replacing a rule's **right-hand side** with its **left-hand side** (running a rule backwards).

Bottom-up parsing = doing reductions until you reach S.

---

## 2. Handles (slides 5–9)

The **handle** is the *right* piece to reduce next.

> In `abbcde` there are two `b`s. Reducing the **first** one works. Reducing the second gives `abAcde`, which gets stuck.

**Handle pruning** = repeatedly finding the handle and reducing it, until only S is left. This is a rightmost derivation done in reverse.

**Two problems an LR parser must solve (slide 11):**
1. **Where** is the handle?
2. **Which rule** should be used to reduce it?

The parsing table solves both.

---

## 3. LR vs LL on recursion (slide 10)

- **LL** can't handle **left recursion**, because it loops forever.
- **LR** handles **both left and right recursion**. No need to rewrite the grammar.

---

## 4. The four operations (slide 12)

The parser has a **stack** (what it's read so far) and the **input** (what's left; `$` = end).

| Action | What it does | In plain English |
|---|---|---|
| **Shift** | Move the next input token onto the stack | "Read the next word" |
| **Reduce** | Top of stack matches a rule's right side, so replace it with the left side | "That chunk is complete, so name it" |
| **Accept** | Stack is just the start symbol and the input is `$` | "Done, it's valid" |
| **Error** | Nothing valid fits | "Not valid code" |

**Rhythm:** shift tokens on until the top of the stack matches a rule, reduce, repeat.

> **Reduce only ever looks at the top of the stack.**

---

## 5. Shift-reduce example (slide 13)

```
E → E + E | E * E | ( E ) | id
```
Input: `id + id * id`

| Stack | Input | Action |
|---|---|---|
| $ | id + id * id $ | shift |
| $ id | + id * id $ | reduce E → id |
| $ E | + id * id $ | shift |
| $ E + | id * id $ | shift |
| $ E + id | * id $ | reduce E → id |
| $ E + E | * id $ | **shift** ⚠️ |
| $ E + E * | id $ | shift |
| $ E + E * id | $ | reduce E → id |
| $ E + E * E | $ | reduce E → E * E |
| $ E + E | $ | reduce E → E + E |
| $ E | $ | accept ✓ |

### ⚠️ Why shift and not reduce at `$ E + E`?

`E + E` matches E → E + E, but the next input is `*`, and **multiplication goes first**.

- **Reduce now:** you get (id + id) * id, which is wrong.
- **Shift and wait:** you get id + (id * id), which is right.

This choice is a **shift/reduce conflict**. The **LR parsing table** makes the decision automatically.

---

## 6. The LR parsing table (slides 14–16)

> **IMPORTANT: in this deck the table is given (pre-made). You only USE it.**
> Building the table yourself (items, closure, goto) is the **next deck**.

### Numbered rules (slide 15)

```
(1) E → E + T
(2) E → T
(3) T → T * F
(4) T → F
(5) F → ( E )
(6) F → id
```

### The table (slide 16)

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

- **Left half = action** (terminals + `$`): what to do on this input.
- **Right half = goto** (E, T, F): where to go after a reduce.
- **Rows = states.** A state is a "sticky note" saying what situation the parser is in.

### What the entries mean

| Entry | Meaning |
|---|---|
| **s5** | **Shift**, then go to **state 5**. The 5 is a **state number** (a row), NOT a rule |
| **r6** | **Reduce** by **rule 6** (F → id). The 6 is a **rule number** |
| **acc** | **Accept** |
| **blank** | **Error** |
| **goto number** | After reducing to that non-terminal, go to this state |

> **s5 ≠ rule 5.** State numbers and rule numbers are separate numbering systems.

---

## 7. How to run the parser

The stack alternates **state, symbol, state, symbol, …, state**. **The top is always the current state.**

At every step:
- **Row** = the number on **top** of the stack
- **Column** = the **next input**
- Read the box and do it.

### The two moves

**Shift (sN):**
1. Push the input token.
2. Push N.

**Reduce (rN):**
1. **Remove** the rule's right-hand side from the stack, **each symbol with its state number**.
2. Look at the **number now on top**. That's the **row**.
3. The rule's **left-hand side** is the **column** (in the goto half).
4. Push the left-hand side, then the number in that box.

> **Underneath number = which row.**
> **Symbol you just made = which column.**
> **Number in the box = new state to push.**

> **Only shift uses up input.** Reduces keep looking at the same input token.

### Why push the state number?

1. **It tells the parser where it is.** The next lookup uses that row.
2. **It's a breadcrumb.** After a reduce, the uncovered number tells the parser where it was before reading that piece.

---

## 8. Smallest example: input `id $`

| Stack | Input | Box | Action |
|---|---|---|---|
| 0 | id $ | [0, id] = s5 | Shift id, push 5 |
| 0 id 5 | $ | [5, $] = r6 | F → id. Remove `id 5` → top is 0. goto[0, F] = 3 |
| 0 F 3 | $ | [3, $] = r4 | T → F. Remove `F 3` → top is 0. goto[0, T] = 2 |
| 0 T 2 | $ | [2, $] = r2 | E → T. Remove `T 2` → top is 0. goto[0, E] = 1 |
| 0 E 1 | $ | [1, $] = acc | Accept ✓ |

`id` was built up: **id → F → T → E**

---

## 9. Full example (slide 17): input `id * id + id $`

| Stack | Input | Box | Action |
|---|---|---|---|
| 0 | id * id + id $ | [0, id] = s5 | Shift, push 5 |
| 0 id 5 | * id + id $ | [5, *] = r6 | F → id. Top 0. goto[0, F] = 3 |
| 0 F 3 | * id + id $ | [3, *] = r4 | T → F. Top 0. goto[0, T] = 2 |
| 0 T 2 | * id + id $ | [2, *] = **s7** | Shift *, push 7 |
| 0 T 2 * 7 | id + id $ | [7, id] = s5 | Shift, push 5 |
| 0 T 2 * 7 id 5 | + id $ | [5, +] = r6 | F → id. Top **7**. goto[7, F] = **10** |
| 0 T 2 * 7 F 10 | + id $ | [10, +] = r3 | T → T * F. Remove **3 symbols**. Top 0. goto[0, T] = 2 |
| 0 T 2 | + id $ | [2, +] = **r2** | E → T. Top 0. goto[0, E] = 1 |
| 0 E 1 | + id $ | [1, +] = s6 | Shift, push 6 |
| 0 E 1 + 6 | id $ | [6, id] = s5 | Shift, push 5 |
| 0 E 1 + 6 id 5 | $ | [5, $] = r6 | F → id. Top 6. goto[6, F] = 3 |
| 0 E 1 + 6 F 3 | $ | [3, $] = r4 | T → F. Top 6. goto[6, T] = 9 |
| 0 E 1 + 6 T 9 | $ | [9, $] = r1 | E → E + T. Remove **3 symbols**. Top 0. goto[0, E] = 1 |
| 0 E 1 | $ | [1, $] = acc | Accept ✓ |

### How the table handles precedence

Look at **state 2** (just built a T):
- **[2, \*] = s7:** see `*`, so **shift** and keep building the multiplication.
- **[2, +] = r2:** see `+`, so **reduce**; the T is finished.

Same T on the stack, different next input, different action. The table settles the shift/reduce choice from slide 13 automatically.

### Common mistakes

- Thinking **s5** means rule 5. It means **state** 5.
- Using the **underneath number** as the answer. It's the **row** to look in.
- Removing only **one** symbol for rules like T → T * F or E → E + T. Remove **all 3**, plus their state numbers.

---

## 10. Preview: what a state actually is (next deck)

A state is a **bookmark**, shown with a dot **•** in a rule:

| Item | Meaning |
|---|---|
| T → •T * F | Haven't started this rule |
| T → T •* F | Seen T, expecting `*` |
| T → T * •F | Seen T *, expecting F |
| T → T * F• | Complete, so **reduce** |

Examples:
- **State 5** = { F → id• }. Just seen id, so always reduce by r6.
- **State 7** = { T → T * •F, F → •(E), F → •id }. Seen T *, need an F.
- **State 10** = { T → T * F• }. Complete, so reduce by r3.

**Goto** = move the dot past a symbol. **Closure** = when the dot is before a non-terminal, add its rules with the dot at the start.
This is how the table gets built (next deck).

---

## 11. Operator-precedence parsing (slides 18–21)

A simpler shift-reduce method for **operator expressions**. The table is **pre-made** again.

### The relations

| Symbol | Meaning |
|---|---|
| **a ⋖ b** | **b** goes first (b has higher precedence) |
| **a ⋗ b** | **a** goes first (a has higher precedence) |
| **a ≐ b** | Same precedence |

### The table (slide 19)

**Row = left symbol, column = right symbol.**

| | id | + | * | $ |
|---|---|---|---|---|
| **id** | | ⋗ | ⋗ | ⋗ |
| **+** | ⋖ | ⋗ | ⋖ | ⋗ |
| **\*** | ⋖ | ⋗ | ⋗ | ⋗ |
| **$** | ⋖ | ⋖ | ⋖ | |

- **Row +, column \*: ⋖.** `*` beats `+`.
- **Row \*, column +: ⋗.** `*` beats `+`.
- **Row +, column +: ⋗.** The left `+` goes first (left to right).
- **id row: all ⋗.** id always reduces first.
- **$ row: all ⋖.** $ always yields.

### Step 1: put in the relations between each pair

`$ id + id * id $` becomes:
```
$ ⋖ id ⋗ + ⋖ id ⋗ * ⋖ id ⋗ $
```

### Step 2: find the handle (slide 20)

1. Scan from the left to the **first ⋗**.
2. Scan back to the nearest **⋖**.
3. The **handle** is everything between them.

> **⋖ = open bracket, ⋗ = close bracket.**

Each `id` sits in ⋖ … ⋗, so reduce each one to E: `E + E * E`.

### Step 3: remove the E's and repeat (slide 21)

```
$ ⋖ + ⋖ * ⋗ $
```
The handle is around the `*`, so reduce **E * E** first. Then `$ ⋖ + ⋗ $` gives E + E.

**The table made `*` happen before `+`.** Precedence is built in.

### LR table vs operator-precedence

| | LR table | Operator-precedence |
|---|---|---|
| Table holds | States, shift/reduce, goto | ⋖ ⋗ ≐ between operators |
| Decides reduce by | Looking up [state, input] | Reducing what's between ⋖ … ⋗ |
| Power | Many grammars | Only operator expressions |

---

## Quick summary

1. **Bottom-up** = reduce the input back to S.
2. **Four actions:** shift, reduce, accept, error.
3. **The hard part** is knowing *when* to reduce. The table decides.
4. **Using the table:** row = top state, column = next input. sN = shift + push N. rN = reduce, then goto.
5. **Reduce:** remove the right side (with states), row = uncovered number, column = left side, push.
6. **Operator-precedence:** insert ⋖ ⋗, then reduce what's between them.
