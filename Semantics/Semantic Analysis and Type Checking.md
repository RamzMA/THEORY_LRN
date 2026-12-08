# CS424 – Syntax-Directed Translation, Attributes and Type Checking

**Covers:** Lecture 6 – Syntax-Directed Translation (sa), Lecture 7 – Type Checking (1), Lecture 8 – Type Checking (2)

---

## Week 7 — Syntax-Directed Translation

### Two ways to attach meaning to grammar rules

| | Syntax-directed definition (SDD) | Translation scheme |
|---|---|---|
| What it is | High-level spec: rules say **what** to compute | Rules embedded in productions that say **when** to compute |
| Evaluation order | Hidden; you don't specify it | Shown explicitly |
| Detail | Hides implementation details | Shows some implementation details |

**How it works:** parse the input → build the parse tree → walk the tree, evaluating the semantic rules at each node.
SDDs can also be done in **one pass**, evaluating rules **during parsing**, without building the tree.

### Syntax-directed definition

- A **CFG where each grammar symbol has a set of attributes**
- An **attribute** can be anything useful: a string, number, **type**, memory location, object…
- Each production $A \to \alpha$ has semantic rules of the form

$$b = f(c_1, c_2, \dots, c_k)$$

where $f$ is a function and the $c_i$ are attributes of symbols in that production.

### Synthesised vs inherited attributes

| | Synthesised | Inherited |
|---|---|---|
| Computed from | The node's **children** | The node's **parent and/or siblings** |
| Direction | **Up** the tree | **Down** or **sideways** |
| In rule $b = f(c_1..c_k)$ | b is an attribute of **A** (left side) | b is an attribute of a symbol on the **right side** |
| Example | E.val = E₁.val + T.val | L.in = T.type |
| Used for | Values of expressions, building ASTs | Context: e.g. passing a declared type to a list of names |

> **Exam answer:** A synthesised attribute at a node is computed only from attributes of its children, so information flows **up** the parse tree (e.g. E.val = E₁.val + T.val). An inherited attribute is computed from the attributes of its parent and siblings, so information flows **down or across** (e.g. in D → T L, L.in = T.type passes the declared type down to the identifiers). An SDD using only synthesised attributes is **S-attributed** and can be evaluated bottom-up during LR parsing; inherited attributes are needed when a construct depends on its **context**.

**L-attributed** (beyond the slides): inherited attributes only depend on the **parent** and **siblings to the left** → can be evaluated in one left-to-right pass.

---

### Synthesised example: desk calculator (S-attributed)

| Production | Semantic rule |
|---|---|
| L → E **n** | print(E.val) |
| E → E₁ + T | E.val = E₁.val + T.val |
| E → T | E.val = T.val |
| T → T₁ * F | T.val = T₁.val × F.val |
| T → F | T.val = F.val |
| F → ( E ) | F.val = E.val |
| F → **digit** | F.val = digit.lexval |

- **lexval** is supplied by the **lexical analyser**
- **n** = newline (end of expression)
- **S-attributed** = uses **only synthesised** attributes

#### Annotated parse tree for `3 * 5 + 4 n`

Build the tree, then fill `val` **from the leaves up**:

```
                     L            → print(19)
                  /     \
           E.val=19       n
          /    |    \
   E.val=15    +    T.val=4
      |                 |
   T.val=15          F.val=4
   /   |   \            |
T.val=3 *  F.val=5   digit.lexval=4
   |          |
F.val=3   digit.lexval=5
   |
digit.lexval=3
```

**Order of evaluation (bottom-up):**
1. digit.lexval = 3 → F.val = 3 → T.val = 3
2. digit.lexval = 5 → F.val = 5
3. T.val = T₁.val × F.val = 3 × 5 = **15**
4. E.val = T.val = 15
5. digit.lexval = 4 → F.val = 4 → T.val = 4
6. E.val = E₁.val + T.val = 15 + 4 = **19**
7. L → print(**19**)

> Note `*` is lower in the tree than `+`, so it's evaluated first. The grammar's structure gives `*` higher precedence.

---

### Inherited example: declarations

| Production | Semantic rule |
|---|---|
| D → T L | L.in = T.type |
| T → **int** | T.type = integer |
| T → **real** | T.type = real |
| L → L₁ , **id** | L₁.in = L.in; addtype(id.entry, L.in) |
| L → **id** | addtype(id.entry, L.in) |

- **T.type** is **synthesised** (from the keyword)
- **L.in** is **inherited**: it carries the type **down** the list
- **addtype** puts each identifier's type into the **symbol table**

#### Annotated tree for `real id₁, id₂, id₃`

```
               D
            /     \
   T.type=real    L.in=real          → addtype(id₃, real)
        |         /     |    \
      real   L.in=real  ,   id₃      → addtype(id₂, real)
              /   |   \
       L.in=real  ,   id₂
            |                        → addtype(id₁, real)
           id₁
```

The type is computed once at T, then **passed down** through every L.

> Inherited attributes are natural for **context**. You *could* rewrite an SDD to use only synthesised attributes, but it's less natural.

---

### Abstract syntax trees (AST)

- **Parse tree** = **concrete syntax tree**; its grammar = **concrete syntax**
- **AST:** each node is an **operator**, its children are the **operands**. No extra nodes for every grammar symbol.

| Parse tree for `9 - 5 + 2` | AST |
|---|---|
| Has E, T and digit nodes for every step | `+` at the root, with `-` (9, 5) on the left and 2 on the right |

```
        +
       / \
      -   2
     / \
    9   5
```

#### SDD that builds an AST (S-attributed)

| Production | Semantic rule |
|---|---|
| E → E₁ + T | E.nptr = mknode('+', E₁.nptr, T.nptr) |
| E → E₁ − T | E.nptr = mknode('−', E₁.nptr, T.nptr) |
| E → T | E.nptr = T.nptr |
| T → ( E ) | T.nptr = E.nptr |
| T → **id** | T.nptr = mkleaf(id, id.entry) |
| T → **num** | T.nptr = mkleaf(num, num.val) |

- **mknode(op, left, right):** operator node with two child pointers
- **mkleaf(id, entry):** identifier leaf, with a pointer to its **symbol-table entry**
- **mkleaf(num, val):** number leaf holding its value
- **nptr** (synthesised) = pointer to the node built so far

**For `a - 4 + c`** (calls in order):
1. p₁ = mkleaf(id, entry_a)
2. p₂ = mkleaf(num, 4)
3. p₃ = mknode('−', p₁, p₂)
4. p₄ = mkleaf(id, entry_c)
5. p₅ = mknode('+', p₃, p₄) ← root

---

### Dependency graphs

- If attribute **b depends on c**, the rule for c must be evaluated **before** b
- **Dependency graph:** one node per attribute, an **edge c → b** if b depends on c
- Procedure calls (like addtype) get a **dummy synthesised attribute** so every rule has the form b = f(…)

**Example:** E → E₁ + E₂ with E.val = E₁.val + E₂.val gives edges **E₁.val → E.val** and **E₂.val → E.val**.

#### Evaluation order: topological sort

A **topological sort** of a DAG orders the nodes so every edge goes from **earlier to later**. Evaluating rules in that order means every attribute is ready before it's used.

**Order for `real id₁, id₂, id₃`** (slide 17, a-numbers are graph nodes):
```
a4 = real;              (T.type)
a5 = a4;                (L.in at the top)
addtype(id3.entry, a5);
a7 = a5;                (next L.in down)
addtype(id2.entry, a7);
a9 = a7;
addtype(id1.entry, a9);
```

#### Three ways to evaluate semantic rules

| Method | When the order is decided | How |
|---|---|---|
| **Parse-tree** | Compile time | Topological sort of each parse tree's dependency graph. **Fails only if the graph has a cycle** |
| **Rule-based** | Compiler-construction time | Analyse the rules (by hand or tool); fix an order **per production** |
| **Oblivious** | Not based on the rules | Order fixed by e.g. the **parsing method**. Simplest, but **restricts** which SDDs work |

---

### Generating intermediate code: three-address code (TAC)

| Production | Translation rule |
|---|---|
| E → E₁ **or** E₂ | E.place = newtemp; emit(E.place = E₁.place **or** E₂.place) |
| E → E₁ **and** E₂ | E.place = newtemp; emit(E.place = E₁.place **and** E₂.place) |
| E → **not** E₁ | E.place = newtemp; emit(E.place = **not** E₁.place) |
| E → id₁ **relop** id₂ | E.place = newtemp; emit 4 lines (below) |

**The 4 lines for a comparison** (nextstat = number of the line about to be written):
```
if id1 relop id2 goto nextstat + 3
E.place = 0
goto nextstat + 2
E.place = 1
```
So E.place = **1 if true, 0 if false**.

- **newtemp** = make a new temporary (t1, t2, …)
- **E.place** = name of the variable holding E's value

#### Worked example: `not (a < b and c < d or e < f)`

**Precedence:** `and` binds tighter than `or`, and `not` applies to the whole bracket:

$$\textbf{not}\ \big(\ (a<b\ \textbf{and}\ c<d)\ \textbf{or}\ e<f\ \big)$$

**Reductions happen bottom-up in this order:** a<b, c<d, and, e<f, or, not. Start numbering at 100:

```
100: if a < b goto 103
101: t1 = 0
102: goto 104
103: t1 = 1
104: if c < d goto 107
105: t2 = 0
106: goto 108
107: t2 = 1
108: t3 = t1 and t2
109: if e < f goto 112
110: t4 = 0
111: goto 113
112: t4 = 1
113: t5 = t3 or t4
114: t6 = not t5
```

| Lines | From rule | Result |
|---|---|---|
| 100–103 | E → a < b | t1 |
| 104–107 | E → c < d | t2 |
| 108 | E → E₁ and E₂ | t3 = t1 and t2 |
| 109–112 | E → e < f | t4 |
| 113 | E → E₁ or E₂ | t5 = t3 or t4 |
| 114 | E → not E₁ | **t6** = final answer |

**Check the jumps:** at line 100, nextstat = 100, so goto 100 + 3 = **103** and the second goto (line 102) is 102 + 2 = **104**. Same pattern at 104 and 109.

> **Common mistakes:** doing `or` before `and`; forgetting each comparison gives **4 lines**; getting the goto targets wrong (always +3 from the `if` line and +2 from the `goto` line).

---

## Week 7 — Type Checking (1)

### Static checking

**Static** = done by the **compiler**. **Dynamic** = done while the program **runs**.

| Static check | What it catches |
|---|---|
| **Type checks** | Operator applied to incompatible operands |
| **Flow-of-control checks** | e.g. a `break` with nowhere to jump to |
| **Uniqueness checks** | Something defined more than once, e.g. two identifiers with the same name in a class |
| **Name-related checks** | A name that must appear twice, e.g. matching block names at start and end |

**Where the type checker sits:** after the parser, before intermediate code generation (works on the syntax tree).

### Type expressions

A **type expression** is either a **basic type** or a **type constructor** applied to type expressions.

1. **Basic types:** boolean, char, integer, real, plus:
   - **type_error**: signals an error during checking
   - **void**: "no value", used to check statements
2. **Type names** are type expressions
3. **Type constructors:**

| Constructor | Type expression | Meaning / example |
|---|---|---|
| **Array** | array(I, T) | Elements of type T, index set I. `int A[] = new int[10]` → array(1..10, integer) |
| **Product** | T₁ × T₂ | Cartesian product (pairs) |
| **Record** | record((name₁ × T₁) × …) | Like a product, but **fields have names** |
| **Pointer** | pointer(T) | Pointer to an object of type T |
| **Function** | D → R | Maps domain type D to range type R |

**Function examples:**
- fun takes two ints, returns int: **int × int → int**
- fun1: **char × char → pointer(integer)** (domain char × char, range pointer(integer))

**Precedence:** × binds tighter than →, so int × int → int = (int × int) → int. → is **right-associative**.

**Representation:** a type expression can be drawn as a **tree or DAG**. For char × char → pointer(integer): root `→`, left child `×` (char, char), right child `pointer` (integer).

### Type systems

- **Type system** = the rules that assign type expressions to parts of a program. A **type checker** implements a type system.
- Specified in a **syntax-directed** way (semantic rules on productions)
- **Any** check can be done dynamically if values carry their types at runtime

| Term | Meaning |
|---|---|
| **Sound** type system | If it gives a part a type other than type_error, **no type error can happen** when that part runs. No need for dynamic type checks |
| **Strongly typed** language | Its compiler **guarantees** accepted programs run without type errors |

**Some checks must be dynamic:** for `char Table[] = new char[255]` and `Table[i]`, the compiler can't generally know at compile time that i will be in 0–254.

### A simple language

$$
\begin{aligned}
P &\to D ; E \\
D &\to D ; D \mid \textbf{id} : T \\
T &\to \textbf{char} \mid \textbf{integer} \mid \textbf{array}[\textbf{num}]\ \textbf{of}\ T \mid \uparrow T \\
E &\to \textbf{literal} \mid \textbf{num} \mid \textbf{id} \mid E\ \textbf{mod}\ E \mid E[E] \mid E\uparrow
\end{aligned}
$$

Example program: `key : integer; key mod 1999`. Arrays start at 1.

#### Declarations (save types in the symbol table)

| Production | Rule |
|---|---|
| D → **id** : T | addtype(id.entry, T.type) |
| T → **char** | T.type = char |
| T → **integer** | T.type = integer |
| T → ↑ T₁ | T.type = pointer(T₁.type) |
| T → **array** [ **num** ] **of** T₁ | T.type = array(1..num.val, T₁.type) |

### Type checking expressions

E.type is **synthesised**.

| Production | Rule |
|---|---|
| E → **literal** | E.type = char |
| E → **num** | E.type = integer |
| E → **id** | E.type = lookup(id.entry) |
| E → E₁ **mod** E₂ | E.type = **if** E₁.type == integer **and** E₂.type == integer **then** integer **else** type_error |
| **E → E₁ [ E₂ ]** | E.type = **if** E₂.type == integer **and** E₁.type == array(s, t) **then t else** type_error |
| **E → E₁ ↑** | E.type = **if** E₁.type == pointer(t) **then t else** type_error |

- **lookup(e)** fetches the declared type from the symbol table
- **Array:** index must be integer; result = the **element type t**. The index set s isn't used
- **Pointer (↑ postfix = dereference):** result = the type t it **points to**

> **Exam answer (array and pointer rules):**
> - E → E₁ [ E₂ ] { E.type = if E₂.type == integer and E₁.type == array(S, T) then T else type_error }
> - E → E₁ ↑ { E.type = if E₁.type == pointer(T) then T else type_error }
>
> Explain each in one line: the index must be an integer and E₁ must be an array, giving the element type; E₁ must be a pointer, giving the type pointed to. Otherwise type_error.

**Worked check:** with `A : array[10] of char; i : integer`:
- A[i]: E₂ = integer ✓, E₁ = array(1..10, char) ✓ → **char**
- A[A]: E₂ = array, not integer → **type_error**
- p : ↑integer; p↑ → **integer**. i↑ → i is integer, not pointer → **type_error**

### Type checking statements

Statements have no value → type **void** if OK, **type_error** otherwise. Program becomes P → D ; S. Expression rules are still needed (statements contain expressions).

| Production | Rule |
|---|---|
| S → **id** = E | S.type = **if** id.type == E.type **then** void **else** type_error |
| S → **if** E **then** S₁ | S.type = **if** E.type == boolean **then** S₁.type **else** type_error |
| S → **while** E **do** S₁ | S.type = **if** E.type == boolean **then** S₁.type **else** type_error |
| S → S₁ ; S₂ | S.type = **if** S₁.type == void **and** S₂.type == void **then** void **else** type_error |

> Errors **propagate up**: one bad statement makes the whole sequence type_error.

---

## Week 7 — Type Checking (2)

### Type checking functions

**Function types in declarations:**
$$T \to T_1\ \text{"}\!\to\!\text{"}\ T_2 \quad \{\, T.type = T_1.type \to T_2.type \,\}$$
(The quoted arrow is the type constructor, not the grammar arrow.)

**Function application** E → E₁ ( E₂ ):
$$E.type = \textbf{if } E_2.type == s \textbf{ and } E_1.type == s \to t \textbf{ then } t \textbf{ else } type\_error$$

E₁ must be a function from the **argument's type s** to some **result type t**; the call has type **t**.

**Several arguments:** n arguments of types T₁…Tₙ = **one argument of product type** T₁ × … × Tₙ.

**Example:** root : (real → real) × real → real
= takes a **function from reals to reals** and a **real**, returns a **real**.

**Worked check:** f : integer × integer → char, call f(x, y) with x, y integer
→ argument type integer × integer matches s → result **char**.

---

### Equivalence of type expressions

Rules say "if two types are **equal** then … else type_error", so we need a precise meaning of **equal**. The question: does a **type name** stand for itself, or is it an **abbreviation** for another type expression?

| | Structural equivalence | Name equivalence (beyond the slides) |
|---|---|---|
| Equal when | Same basic type, or the **same constructor** applied to structurally equivalent types (**identical** expressions) | They have the **same name** |
| Type names | Replaced by what they stand for | Each name is a distinct type |

**Examples:** integer ≡ only integer. pointer(integer) ≡ only pointer(integer).

#### Structural equivalence algorithm

```
sequiv(s, t):
  if s and t are the same basic type          → true
  if s = array(s1, s2) and t = array(t1, t2)  → sequiv(s1,t1) and sequiv(s2,t2)
  if s = s1 × s2      and t = t1 × t2         → sequiv(s1,t1) and sequiv(s2,t2)
  if s = pointer(s1)  and t = pointer(t1)     → sequiv(s1,t1)
  if s = s1 → s2      and t = t1 → t2         → sequiv(s1,t1) and sequiv(s2,t2)
  else                                        → false
```

**Worked check:** sequiv(pointer(array(1..5, int)), pointer(array(1..5, int)))
→ both pointer → sequiv(array(1..5,int), array(1..5,int)) → indices equal and int = int → **true**.

### Compact bit encoding (C compiler)

Encode a type as an integer so **different integers = structurally different types**. Compare integers first (fast); run sequiv only if the integers match.

**Simplified constructors:** pointer(t), freturns(t) = function returning t, array(t).

| Constructor | Bits |
|---|---|
| pointer | 01 |
| array | 10 |
| freturns | 11 |

| Basic type | Bits |
|---|---|
| boolean | 0000 |
| char | 0001 |
| integer | 0010 |
| float | 0011 |
| double | 0100 |

**Rightmost 4 bits = basic type.** Then reading **right to left**, each 2 bits = the next constructor applied (innermost first).

| Type expression | Encoding |
|---|---|
| char | 000000 0001 |
| freturns(char) | 000011 0001 |
| pointer(freturns(char)) | 000111 0001 |
| array(pointer(freturns(char))) | 100111 0001 |

**How to read 100111 0001:** 0001 = char → 11 = freturns → 01 = pointer → 10 = array → array(pointer(freturns(char))).

### Cycles in type representations

Recursive data structures (linked lists, trees) use structs with pointers to the same struct:
```c
struct cell {
    int info;
    struct cell *next;
};
```
- The type of `cell` refers to itself → a **cycle** in the type graph
- **C uses an acyclic representation:** type names must be declared before use, **except pointers to undeclared structs**. So every potential cycle comes from **pointers to structs**, and the cycle is broken at the struct **name**.

### Type conversions

`x + i` with x **float** and i **integer**: ints and floats are stored differently and use different machine instructions, so one operand must be converted. Usually **int → float**, then float addition.

The type checker **inserts the conversion** into the intermediate code. Postfix for x + i:
```
x i inttofloat float+
```

| | Implicit (coercion) | Explicit |
|---|---|---|
| Who does it | Compiler, automatically | Programmer writes it |
| Limits | Usually only where **no information is lost** (int → float, not float → int) | Any; looks like a **function call** to the type checker |

**Implicit conversion of constants** can be done at **compile time** → faster programs.

**Overloading:** a symbol with **different meanings depending on context** (e.g. `+` for int and float).

#### Rules with coercion (int and float)

| Production | Rule |
|---|---|
| E → **num** | E.type = integer |
| E → **num . num** | E.type = float |
| E → **id** | E.type = lookup(id.entry) |
| E → E₁ **op** E₂ | integer op integer → **integer**; integer op float → **float**; float op integer → **float**; float op float → **float**; else **type_error** |

> **Rule of thumb:** if **either** side is float, the result is float.

---

### Type inference

- **Type variables** (α, β, …) stand for **unknown types**
- Use: check **consistent use** of identifiers in languages that **don't require declarations**. If a variable is always used as an integer, its type is **inferred** as integer; inconsistent use is an error
- **Type inference** = working out a construct's type **from how it's used**, often a function's type from its body

#### Worked example: deref

```
function deref(p) { return p↑; }
```
1. Nothing known about p → give it type variable **β**
2. ↑ takes a pointer and returns the object → p must be a pointer to something unknown, **α**: **β = pointer(α)**
3. p↑ has type **α**
4. So deref has type

$$\forall \alpha.\ pointer(\alpha) \to \alpha$$

**∀ = "for any type"** → deref is **polymorphic** (works for any pointer type).
Another example: length : ∀α. list(α) → integer (list is a type constructor).

### Substitutions

A **substitution** S maps **type variables → type expressions**.

```
subst(t):
  if t is a basic type   → return t
  if t is a variable     → return S(t)
  if t is t1 → t2        → return subst(t1) → subst(t2)
```

- **S(t)** = result of applying S to t = an **instance** of t
- If S doesn't mention a variable α, then S(α) = α (identity)
- **s < t** means **s is an instance of t**

| Instance? | Why |
|---|---|
| pointer(integer) < pointer(α) ✅ | α := integer |
| pointer(float) < pointer(α) ✅ | α := float |
| integer → integer < α → α ✅ | α := integer, both sides |
| pointer(α) < β ✅ | β := pointer(α) |
| α < β ✅ | β := α |
| integer < float ❌ | substitutions don't change **basic types** |
| integer → float < α → α ❌ | α can't be integer **and** float (**inconsistent**) |
| integer → α < α → α ❌ | **every** α must be replaced the same way |

### Unification

t₁ and t₂ **unify** if some substitution S makes **S(t₁) = S(t₂)**.

**Most general unifier (MGU):** the substitution with the **fewest constraints**, such that S(t₁) = S(t₂), and every other unifier S′ is an instance of it (S′(t) is an instance of S(t) for all t).

**Worked example:** unify α → integer with pointer(β) → β
- Left sides: α = pointer(β)
- Right sides: integer = β
- MGU: **β := integer, α := pointer(integer)** → both become pointer(integer) → integer ✅

**Cyclone live-coding link (L2):** `f(x) { const y = x; return y + 1; }` with α = type(x), β = type(y), γ = type(y + 1). Constraints: α = β (assignment), β = int and γ = int (+ takes and returns ints) → unify → **α = β = γ = int**.
