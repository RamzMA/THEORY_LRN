# CS424 – Eliminating Left Recursion

*Slide: LL Review, page 4/40 – "An Example"*

## The grammar

```
S → Aa | b
A → Ac | Sd | ε
```

## Step 1: Make the hidden recursion visible

We can't use the left-recursion rule on S directly. The rule only works on the form:

```
A → Aα₁ | Aα₂ | ... | β₁ | β₂ | ...
```

S doesn't start with S, so it has no **immediate** left recursion. The recursion is **indirect**:

```
A → Sd → Aad      (A ends up starting with A)
```

**Fix:** substitute S's options (`Aa` and `b`) into `Sd`.

- Only `Sd` changes, because it is the only option that contains an S.
- `Ac` stays as it is: it has an **A**, not an S.
- `ε` stays as it is: it has no S.

```
Sd  →  (Aa)d | (b)d  =  Aad | bd
```

So:

```
A → Ac | Aad | bd | ε
```

## Step 2: Label the parts

Now A is in the correct format, so we can pick out the α's and β's:

| Option | Starts with A? | Part |
|---|---|---|
| A**c**   | Yes | α₁ = `c`  |
| A**ad**  | Yes | α₂ = `ad` |
| **bd**   | No  | β₁ = `bd` |
| **ε**    | No  | β₂ = `ε`  |

> **α** = what comes *after* the A in a recursive option (the repeating bits)
> **β** = the options that *don't* start with A (how the string begins)

## Step 3: Build A using `A → βA′`

Each β is followed by A′:

```
A → bdA′ | εA′
```

`εA′` is just `A′` (ε is empty and cancels), so:

```
A → bdA′ | A′
```

## Step 4: Build A′ using `A′ → αA′ | ε`

Each α is followed by A′, then add `| ε` so it can stop:

```
A′ → cA′ | adA′ | ε
```

## Final grammar (no left recursion)

```
S  → Aa | b
A  → bdA′ | A′
A′ → cA′ | adA′ | ε
```

## Quick rules to remember

1. **Indirect recursion first:** substitute only where the non-terminal actually appears. Leave every other option exactly as it is.
2. **α's** = delete the leading A from each recursive option. What's left goes into `A′ → αA′`.
3. **β's** = the non-recursive options. They go into `A → βA′`.
4. **Always add `| ε` to A′** so the repetition can stop.
5. **Why:** A′ always comes *after* a real symbol (`c`, `a`, `b`), so nothing starts with itself. Left recursion becomes right recursion, which an LL parser can handle.

---

# CS424 – Left Factoring

## Why we need it

If two options for the same non-terminal **start with the same thing**, an LL parser can't tell which one to pick just by looking at the next symbol. Left factoring pulls the shared start out, so the choice is put off until the options actually differ.

## The form

Starting form, where two options share a common prefix α:

```
A → αβ₁ | αβ₂
```

Change it to:

```
A  → αA′
A′ → β₁ | β₂
```

> **α** = the common part at the *start* of the options
> **β** = whatever is left *after* α in each option (can be ε)

## Example

```
S → iEtS | iEtSeS | a
E → b
```

### Step 1: Find the common α

The first two options both start with `iEtS`, so **α = `iEtS`**.

| Option | Starts with α? | What's left after α (β) |
|---|---|---|
| **iEtS**       | Yes | β₁ = `ε` (nothing left) |
| **iEtS**eS     | Yes | β₂ = `eS` |
| a              | No  | not factored, stays as it is |

### Step 2: Build `A → αA′`

```
S → iEtSS′ | a
```

(`a` doesn't share the prefix, so it stays as its own option.)

### Step 3: Build `A′ → β₁ | β₂`

```
S′ → eS | ε
```

### Final grammar

```
S  → iEtSS′ | a
S′ → eS | ε
E  → b
```

## Quick rules to remember

1. **Find the longest common start** shared by two or more options. That's α.
2. **A → αA′**, and keep any options that *don't* share α exactly as they are.
3. **A′ → β₁ | β₂ | ...**, the leftovers after removing α.
4. **If an option is only α**, its leftover is **ε**. Don't forget it.
5. **Not the same as left recursion:** left factoring is about options sharing a *common start*. Left recursion is about a non-terminal *starting with itself*. Both fixes make the grammar work for LL parsing.

---

# CS424 – FIRST and FOLLOW

## Why we need them

An LL parser picks which rule to use by looking at **only the next input symbol**. FIRST and FOLLOW tell it which rule matches which symbol. They're used to fill in the LL(1) parsing table.

---

## FIRST

**FIRST(X)** = the terminals that can appear at the **very start** of anything X produces.

### Rules

1. **X is a terminal** → FIRST(X) = { X }
2. **X → ε** → add **ε**
3. **X → Y₁Y₂Y₃…** → go left to right:
   - Add FIRST(Y₁) (without ε)
   - **If Y₁ can be ε** → also add FIRST(Y₂). If Y₂ can be ε → add FIRST(Y₃), and so on.
   - **Stop** as soon as you hit something that **can't** vanish (e.g. a terminal)
   - If **every** Y can be ε → add **ε** to FIRST(X)
4. **Several options (`|`)** → do FIRST for each option separately, then combine them.
5. **An option starting with a non-terminal** (e.g. B → C) → take **all** of that non-terminal's FIRST.

> **Tip:** work out the non-terminals that others depend on first (usually the bottom rules).

---

## FOLLOW

**FOLLOW(A)** = the terminals that can appear **straight after** A.

Needed because of ε: when A → ε, the parser checks whether the next symbol is something that can come after A.

### Rules

1. **Start symbol** → add **$** (end of input)
2. **B → … A β** → add **FIRST(β)** without ε
3. **A is at the end** (B → … A), **or everything after A can vanish** → add **FOLLOW(B)**, the FOLLOW of the rule's **left-hand side**

> **FOLLOW never contains ε.** Use $ instead.

### How to find FOLLOW(A)

1. Find **every** place A appears on a **right-hand side**. Check every option of every rule.
2. For each one, ask: *what comes right after A here?*
   - **A terminal** → add it, then stop
   - **A non-terminal** → add its FIRST (no ε). If it can vanish, keep looking right.
   - **Nothing, or everything after can vanish** → add FOLLOW of that rule's left-hand side
3. **Order matters:** work out FOLLOW of the start symbol first, then the non-terminals others depend on.

---

## Worked example

```
S → A C B | C b b | B a
A → d a | B C
B → g | ε
C → h | ε
```

### FIRST

| | Working | FIRST |
|---|---|---|
| **B** | g, ε | **{ g, ε }** |
| **C** | h, ε | **{ h, ε }** |
| **A** | A → **d**a → d<br>A → **B**C → g; B can vanish → h; C can vanish → ε | **{ d, g, h, ε }** |
| **S** | see below | **{ a, b, d, g, h, ε }** |

**FIRST(S), one option at a time:**
- **A C B** → d, g, h (from A); A vanishes → h; C vanishes → g; all vanish → ε
- **C b b** → h; C vanishes → **b** (terminal, stop)
- **B a** → g; B vanishes → **a** (terminal, stop)

### FOLLOW

| | Working | FOLLOW |
|---|---|---|
| **S** | Start symbol → $ | **{ $ }** |
| **A** | S → **A** C B: C → h; C vanishes → g; B vanishes → FOLLOW(S) = $ | **{ h, g, $ }** |
| **B** | S → A C **B** (end) → FOLLOW(S) = $<br>S → **B** a → a<br>A → **B** C → h; C vanishes → FOLLOW(A) = { h, g, $ } | **{ $, a, h, g }** |
| **C** | S → A **C** B → g; B vanishes → FOLLOW(S) = $<br>S → **C** b b → b<br>A → B **C** (end) → FOLLOW(A) = { h, g, $ } | **{ g, $, b, h }** |

---

## Common mistakes (from practice)

1. **Stopping too early.** If something can be ε, **look past it** to the next symbol. Keep going until you hit something that can't vanish.
2. **No ε in FIRST(S) when it ends in a terminal.** S → A B **c** can never produce nothing, so there's no ε.
3. **Forgetting B → C.** If an option *starts* with a non-terminal, its FIRST goes into yours.
4. **Missing $ in FOLLOW.** When everything to the right can vanish, add FOLLOW of the left-hand side. That's how $ spreads down from S.
5. **Only checking one rule.** A non-terminal may appear in several rules or options. Check **all** of them for FOLLOW.

---

## How the parser uses them

On non-terminal A with next input symbol **x**:
- **x ∈ FIRST(right-hand side of a rule)** → use that rule
- **A can be ε and x ∈ FOLLOW(A)** → use A → ε (A vanishes)

> **In short:** FIRST = *what a rule can start with*. FOLLOW = *what can come after A*, which tells the parser when A can disappear.

---

# CS424 – Predictive Parsing Table (LL(1) Table)

*Slides: LL Review, pages 23–32*

## The 3-step process

1. **Eliminate left recursion** (and left factor if needed)
2. **Compute FIRST and FOLLOW** for every non-terminal
3. **Fill in the table M**: rows = non-terminals, columns = terminals + `$`

## The algorithm

For **each production A → α**:

1. **For each terminal `a` in FIRST(α)** → put `A → α` in **M[A, a]**
2. **If ε is in FIRST(α)** → put `A → α` in **M[A, b]** for every `b` in **FOLLOW(A)** (this includes `$` if `$` is in FOLLOW(A))

**Empty boxes = error.**

> **Why rule 2?** If A can vanish, the parser won't see anything from A. The next symbol will be whatever comes *after* A, which is FOLLOW(A). So that's where the ε rule goes.

> **Note:** FIRST(α) means FIRST of the **whole right-hand side** of that one rule, not FIRST(A).

---

## Worked example

Original grammar (left recursive):
```
E → E + T | T
T → T * F | F
F → ( E ) | id
```

### Step 1: Remove left recursion
```
E  → T E′
E′ → + T E′ | ε
T  → F T′
T′ → * F T′ | ε
F  → ( E ) | id
```

### Step 2: FIRST and FOLLOW

| | FIRST | FOLLOW |
|---|---|---|
| E  | ( , id | ) , $ |
| E′ | + , ε | ) , $ |
| T  | ( , id | + , ) , $ |
| T′ | * , ε | + , ) , $ |
| F  | ( , id | * , + , ) , $ |

### Step 3: Fill the table, one rule at a time

| Rule | FIRST(right side) | Goes in |
|---|---|---|
| E → T E′ | { ( , id } | M[E, (], M[E, id] |
| E′ → + T E′ | { + } | M[E′, +] |
| E′ → ε | { ε } → use FOLLOW(E′) = { ), $ } | M[E′, )], M[E′, $] |
| T → F T′ | { ( , id } | M[T, (], M[T, id] |
| T′ → * F T′ | { * } | M[T′, *] |
| T′ → ε | { ε } → use FOLLOW(T′) = { +, ), $ } | M[T′, +], M[T′, )], M[T′, $] |
| F → ( E ) | { ( } | M[F, (] |
| F → id | { id } | M[F, id] |

### The finished table M

| | id | + | * | ( | ) | $ |
|---|---|---|---|---|---|---|
| **E**  | E → TE′ | | | E → TE′ | | |
| **E′** | | E′ → +TE′ | | | E′ → ε | E′ → ε |
| **T**  | T → FT′ | | | T → FT′ | | |
| **T′** | | T′ → ε | T′ → *FT′ | | T′ → ε | T′ → ε |
| **F**  | F → id | | | F → (E) | | |

Every box has **at most one** rule, so this grammar is **LL(1)**. ✅

---

## When it goes wrong: conflicts

If **two rules land in the same box**, the parser can't decide which one to use, so the grammar is **not LL(1)**.

### Example: dangling else (page 27–29)

```
S  → iEtSS′ | a
S′ → eS | ε
E  → b
```

| | FIRST | FOLLOW |
|---|---|---|
| S  | i , a | e , $ |
| S′ | e , ε | e , $ |
| E  | b | t |

| | a | b | e | i | t | $ |
|---|---|---|---|---|---|---|
| **S**  | S → a | | | S → iEtSS′ | | |
| **S′** | | | **S′ → eS<br>S′ → ε** ⚠️ | | | S′ → ε |
| **E**  | | E → b | | | | |

**M[S′, e] has two rules:**
- `S′ → eS` goes there because `e` ∈ FIRST(eS)
- `S′ → ε` goes there because `e` ∈ FOLLOW(S′)

The grammar is **ambiguous**, so it's **not LL(1)**. The usual fix is to **choose S′ → eS**, which means "else belongs to the nearest if".

---

## LL(1) conditions (page 30)

**LL(1)** = scan **L**eft to right, **L**eftmost derivation, **1** symbol of lookahead.

A grammar is LL(1) if, for every pair of rules **A → α | β**:

1. **α and β don't start with the same terminal**, i.e. FIRST(α) ∩ FIRST(β) = ∅
2. **At most one of them can derive ε**
3. **If β can derive ε**, then FIRST(α) must not overlap FOLLOW(A)

> **All three are saying the same thing:** *no box in the table gets two rules.*
> Condition 3 is exactly what breaks the dangling-else grammar: S′ → ε can vanish, and FIRST(eS) = { e } overlaps FOLLOW(S′) = { e, $ }.

**Quick facts:**
- No **ambiguous** grammar is LL(1)
- No **left-recursive** grammar is LL(1)

---

## Table construction checklist

1. Remove left recursion / left factor first
2. Compute FIRST and FOLLOW
3. Go **rule by rule** (not non-terminal by non-terminal)
4. Each rule goes under the terminals in **FIRST of its right-hand side**
5. ε-rules (or rules whose right side can vanish) also go under **FOLLOW of the left-hand side**
6. Check for **any box with two rules**. If you find one, the grammar is not LL(1)

---

# CS424 – Error Recovery (Synch)

*Slides: LL Review, pages 34–40*

## The idea

When the parser looks up **M[A, a]** and the box is **empty**, that's a syntax error. Without recovery, the parser stops at the first error.

**Error recovery = don't give up.** Report the error, get back on track, and keep parsing to find more errors.

> **Analogy:** reading "The cat sat on **xqzv** the mat". You don't stop reading. You skip the junk until a word you recognise ("the") and carry on.
> **Synch tokens** are those recognisable words: safe places to pick up again.

## Panic mode: how synch works

**Synch tokens for A = FOLLOW(A).**

If the parser is building A and sees a token that normally comes **after** A, then A must be missing. Give up on A, pop it, and carry on from that token.

### How to add synch to the table

1. Build the normal parsing table
2. For each non-terminal A, write **synch** in every **empty** box under a terminal in **FOLLOW(A)**
3. **Never overwrite** a real rule

## The three recovery rules

| Parser finds | Action |
|---|---|
| **M[A, a] is empty** | **Skip the input token** `a` (it's junk) and keep A |
| **M[A, a] is synch** | **Pop A** off the stack (A is missing) and keep the input |
| **Terminal on stack ≠ input** | **Pop the terminal** (pretend it was there) and report "missing X" |

> **In one line:**
> **synch** = the token is fine, the thing I'm building is missing → pop the non-terminal
> **empty** = the token is junk → skip the token

---

## Worked example

```
S → a A b
A → c A | d
```
(Makes strings like `a d b`, `a c d b`, `a c c d b`)

### FIRST and FOLLOW

| | FIRST | FOLLOW |
|---|---|---|
| **S** | { a } | { $ } (start symbol) |
| **A** | { c, d } | { b } (from S → a**A**b) |

### Normal table

| | a | b | c | d | $ |
|---|---|---|---|---|---|
| **S** | S → aAb | | | | |
| **A** | | | A → cA | A → d | |

### Add synch (FOLLOW into empty boxes)

- S row: FOLLOW(S) = { $ } → M[S, $] = **synch**
- A row: FOLLOW(A) = { b } → M[A, b] = **synch**

| | a | b | c | d | $ |
|---|---|---|---|---|---|
| **S** | S → aAb | | | | **synch** |
| **A** | | **synch** | A → cA | A → d | |

### Error 1: something missing, input `a b`

| Stack | Input | Box | Action |
|---|---|---|---|
| S $ | a b $ | S → aAb | Replace S with a A b |
| a A b $ | a b $ | | Match a ✓ |
| **A** b $ | **b** $ | **synch** | **Error: missing A** → pop A |
| b $ | b $ | | Match b ✓ |
| $ | $ | | Done ✓ |

### Error 2: extra junk token, input `a c a d b`

| Stack | Input | Box | Action |
|---|---|---|---|
| S $ | a c a d b $ | S → aAb | Replace S with a A b |
| a A b $ | a c a d b $ | | Match a ✓ |
| A b $ | c a d b $ | A → cA | Replace A with c A |
| c A b $ | c a d b $ | | Match c ✓ |
| **A** b $ | **a** d b $ | **empty** | **Error: unexpected a** → skip it |
| A b $ | d b $ | A → d | Replace A with d |
| d b $ | d b $ | | Match d ✓ |
| b $ | b $ | | Match b ✓ |
| $ | $ | | Done ✓ |

---

## Slide example (pages 37–39)

Expression grammar table with synch added:

| | id | + | * | ( | ) | $ |
|---|---|---|---|---|---|---|
| **E**  | E → TE′ | | | E → TE′ | synch | synch |
| **E′** | | E′ → +TE′ | | | E′ → ε | E′ → ε |
| **T**  | T → FT′ | synch | | T → FT′ | synch | synch |
| **T′** | | T′ → ε | T′ → *FT′ | | T′ → ε | T′ → ε |
| **F**  | F → id | synch | synch | F → (E) | synch | synch |

- **E′ and T′ have no synch:** their FOLLOW boxes already hold ε-rules, so they just vanish.
- **Input `) id * + id`:**
  - The leading `)` is skipped. E is the whole program, so the parser skips the token rather than popping E.
  - At `* +` the parser expects F but sees `+`. M[F, +] = synch, so it pops F (missing operand).
  - Parsing then finishes normally.

---

## Phase-level recovery (page 40)

- The alternative to panic mode: fill the **empty boxes** with **error routines** (small functions) instead of synch.
- Routines can **insert, delete or change** input symbols and print **proper error messages**.
- **Danger:** infinite loops. Every recovery action must eventually **consume an input symbol**.
