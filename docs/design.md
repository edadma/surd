# Surd: starting design

Each section is marked:

- **Decided**: settled; changing it needs a reason.
- **Proposed**: a recommendation to argue with.
- **Open**: a real question, listed at the end with a suggested answer.

Syntax is provisional throughout. No program here has been run, since there is nothing to run it on.

## 1. Purpose (decided)

Surd is a real programming language in which mathematics is natural to write.

- Symbols and expressions are values, alongside numbers, lists and functions.
- The functions of a computer algebra system are written in Surd, not built into it.
- People can define their own domains and write serious algorithms over them.

**Your mathematics is the library.** Surd does not try to match the breadth of Mathematica, Sage or
Axiom. It aims to be the most pleasant place to write a new algorithm, or to work in a structure the
large systems serve badly: tropical semirings, dual numbers, Clifford algebras, p-adics, quantum
groups.

Not goals: a complete CAS, a proof assistant, or a system in which declaring axioms is enough to make
it compute.

## 2. The central ideas

1. **Evaluation is ordinary.** Arguments are evaluated, then the function is called. An expression
   such as `x + 1` is the *result* of adding 1 to a symbol, as `[x, 1]` is the result of building a
   list. Nothing is rewritten behind the program's back.
2. **An evaluation has three outcomes: a value, failure, or a fault.** Failure means "no" and drives
   search. A fault means "this cannot be answered" and stops the program.
3. **Simplification is programmed.** Axioms say what is equal, not which form is simpler.
4. **There are two kinds of mathematical value.** An *expression* is a tree, good for people and
   identities. A *domain element* has a compact representation, good for algorithms. Moving between
   them is easy and explicit.

## 3. Evaluation and search (proposed, proven in FunL)

Every expression produces a value or fails, and may produce more values when asked again.

```
every p <- 1..1000 & prime(p) & prime(p + 2) do
  write(p, p + 2)
```

| Form | Meaning |
|---|---|
| `a & b` | `b`, for each success of `a` |
| `a \| b` | the values of `a`, then those of `b` |
| `x <- c` | draws each element of `c` into `x`; `x` is restored on backtracking |
| `yield e` | makes a function a generator |
| `e limit n` | at most `n` values of `e` |
| `every e do s` | runs `s` for every value |
| `[e \| x <- c]` | collects values into a list |

A comparison that holds produces its right operand, so `0 < k < 10` chains. A statement, or the test
of an `if`, is *bounded*: it takes the first success and drops the alternatives, so backtracking
never leaks out of it.

Assignment with `:=` to a `var` survives backtracking. A binding made by `<-` or by unification does
not.

## 4. Names and symbols (proposed)

| Written | What it is | How it gets a value |
|---|---|---|
| `val n = 5`, `var n = 5` | an ordinary variable | when defined; a `var` changes with `:=` |
| `x in Real`, as a statement | a symbol: a mathematical object | never; `subst(e, x, 3)` makes a new expression |
| `free y` | an unknown the program is looking for | by unification, undone on backtracking |
| `?u` | a hole in a pattern | by matching, within one rule or case |

Symbols and `free` variables are the pair to keep apart. A symbol stands for *some* element of its set and
stays itself. A free variable is a blank that search fills in, and using one in arithmetic before it
is filled is a fault.

A symbol always has a set, and that decides which laws apply. With `A, B in Matrix(Real, 3, 3)`,
`A*B` and `B*A` are different expressions without anything further being said.

Ordinary functions are defined with `def` (decided); `f(x) = x^2` alone on a line is an equation, so it is an
error that suggests `def`.

### Declaring a symbol (decided)

```
x in Real
a, b, c in Integer
```

As a statement, `x in Real` declares `x` as a symbol. Anywhere else it is a test. The two do not collide,
because a test standing alone as a statement would do nothing:

| Where | `x` is new | `x` is already defined |
|---|---|---|
| a statement | declares the symbol | an error: *x is already defined* |
| the last line of a block, giving its value | an error: nothing could use the symbol | a test |
| inside an expression, such as after `if` | an error: *x is not defined* | a test |
| a line of a relation's body | a test of a logic variable | a test |

A name used without being declared is an error, so a typo in an expression never becomes a symbol.

### `in` declares and tests

`in` states or tests membership: it declares a symbol (`x in Real`) and asks a question
(`if n in Prime`). A question that cannot be decided is a fault.

### `:` selects (decided)

In a parameter or a pattern, `:` names the set that a definition or case is *for*:

```
def sin(a: MachineReal) = MachineReal.sin(a)
```

It is not a test made after the function is called. It is part of choosing which definition is called at all
(section 11), so an argument outside the set means another definition is looked for, not that this one failed.

`is` relates a domain to a structure, as in `Rational is Field`, and is not used for elements: `x is Real` is an
error that suggests `in`. Drawing elements is `<-`.

A colon also labels an argument in a call, `simplify(e, cost: leaves)`, and an entry in a map. The three never
meet: a definition has `=` after its brackets.

### Equality has four spellings

| Written | Meaning |
|---|---|
| `x = e` after `val`, `var`, `def`, or in a function's, domain's or structure's own rules | definition |
| `x := e` | assignment |
| `a == b` | a test: succeeds, fails, or faults if it cannot be decided |
| `a = b` within an expression | an *equation*, a value that can be passed to `solve` |
| `a ~ b` | unification |

An equation standing alone as a statement is a compile error suggesting `:=` or `==`.

## 5. Expressions (proposed)

```
x in Real

val e = sin(x^2) + 3x
write(e)              // sin(x^2) + 3x
write(3 + x + 4)      // x + 7
write(sin(1))         // sin(1)
write(sin(1.0))       // 0.8414709848078965
write(subst(e, x, 0)) // 0
```

**The machine knows no mathematics (decided).** To it an expression is a function applied to arguments, whether the
function is `+`, `sin` or one of the program's own. What it means, and which forms are equal, is for the domain.

**Each domain's own code, written in Surd, puts its expressions in a standard form as they are built.** `Real` folds
numbers, collects like terms and orders them, which is why `3 + x + 4` is `x + 7`. A matrix domain's code keeps a product in
order. A domain that says nothing has expressions that stay as written.

`Real`'s standard form never expands, factors, or applies an identity: `(x + 1)^2` stays as written.

It also never assumes what is not known. `x/x` becomes `1` only if `x` is known to be nonzero;
otherwise it stays as written, and `cancel(x/x)` gives `1 given x != 0` (section 6). In a field of rational functions the generator `t` is not an unknown number, and there `t/t` is `1`.

**Quoting holds an expression as written.** `'(1 + 1)`, `'(diff(x^2, x))` and `'(x > 0)` are
expressions that have not been evaluated; `eval` evaluates one. A quote is how an inequality becomes
a value, since a bare `x > 0` is a test.

**A number touching a name or bracket multiplies it:** `2x`, `3x^2`, `2(a + b)`. This binds tighter
than `/`, so `1/2x` is `1/(2x)`. `nx` is one name, and `f(x)` is always a call.

## 6. Deciding (rule decided, mechanism proposed)

**A comparison that cannot obviously be decided is a fault.** It is neither false nor a guess.

```
n in PositiveInteger
x in Real

if n > 0 then ...            // holds
if n + 1 > 0 then ...        // holds
if x > 0 then ...            // fault: cannot decide x > 0 for x in Real
```

| Context | Undecided means |
|---|---|
| `if`, `while`, `&`, `not`, any ordinary test | a fault |
| a `when` guard on a rule or case | the rule does not apply |
| `decide(x > 0)` | the value `#unknown`; otherwise `#true` or `#false` |

A fault is not a failure, so `|` does not recover from one and a search never silently loses answers.

### What "obviously" means

Whether a program runs must not depend on how clever this version of Surd is, so the procedure is
fixed, and it does not search:

1. The domain turns the comparison into a membership. In one with an order and subtraction, `a > b` asks whether `a - b`
   is in `Positive`, and `a == b` whether `a - b` is in `{0}`. That is Surd code, which another domain may replace.
2. Work out a set for the expression, from the leaves up, using the *facts* sets declare.
3. If that set lies inside the target, the answer is yes. If it is disjoint from it, no. Otherwise
   it is undecided.

```
set Positive = { r in Real | r > 0 }
  fact PositiveInteger subset Positive
  fact Positive disjoint {0}
  fact Positive + Positive -> Positive
  fact Positive * Positive -> Positive
```

A fact may also be a function from sets to a set, which is how intervals work. `x^2 - x + 1 > 0`
stays undecided, though true, until a library supplies something that knows it.

Facts are trusted. Adding a correct one can turn a fault into an answer and never reverses an
answer. It *can* let a `when` guard succeed where it was skipped, so a rewritten result may take a
different, still equal, form.

### Conditional values

**`e given c` is a value that holds only when `c` does.** The condition is decided first:

| `c` is | `e given c` |
|---|---|
| true | is `e` |
| false | fails, without evaluating `e`, so a search moves on |
| undecided | is a conditional value, with `e` evaluated assuming `c` |

- **Arithmetic and functions with a signature carry conditions along (decided).** `(e given c) + 1` is
  `(e + 1) given c`, and combining two conditional values joins their conditions with `and`.
- **What is left under a coefficient of 0 is shown as a condition (decided).** An expression such as
  `1/x + 0*y^(-1)` keeps its last term only to say where it is undefined, so at the prompt it is shown as
  `1/x given y != 0`. A part that is a condition on something's sign, such as `0*log(y)`, is shown the same way,
  as `given y > 0`. The expression itself is unchanged; the program sees the same value either way.
- **Substitution decides again.** Substituting `a = 0` into a value given `a != 0` fails; it never
  divides by zero.
- **Tests stay strict.** Testing a conditional value whose condition is not known to hold is a fault.
- **It can be taken apart** with `r.value` and `r.condition`.

`assuming c` opens a block in which `c` is a known fact, so tests that depend on it can be decided
there.

Joined conditions drop duplicates and anything already known. They are not otherwise simplified, so
long ones are possible; see the risks.

## 7. Sets (built in: decided; details proposed)

**A set is a built-in kind of value.** Declaring `x in Real`, choosing a definition and deciding `x > 0` all rest on sets.
What is built in is logic, which means the same in every structure: membership, one set lying inside another, and building
sets from sets. No set knows anything of `+` or `*`; that belongs to domains.

### Making one

```
set Primary = { #red, #green, #blue }       // by listing
set Natural = { n in Integer | n >= 0 }     // carved from a set, by a test
set Even    = { 2k | k in Integer }         // by generation
```

`set` names one. The braces alone are an expression, so a set can be passed, returned and kept in a list. `{}` is the empty set, and the
empty map is `{:}` (in FunL `{}` is the empty map).

With `<-` in place of `in`, the members are worked out at once and the set is a listed one, as in FunL: `{ 2k | k <- 1..5 }` is
`{2, 4, 6, 8, 10}`. With `in`, the set is described and nothing is run.

**A test always carves from a set that already exists.** `{ s | s not in s }` is therefore not a set, and Russell's paradox cannot be
written. For the same reason there is no set of all sets: sets of sets are carved from `Subsets(A)`.

### Operations

| Written | Is |
|---|---|
| `a in A`, `a not in A` | membership |
| `A subset B`, `A == B` | every member of `A` is in `B`; each lies inside the other |
| `A union B`, `A intersect B`, `A minus B` | sets |
| `A cross B` | the set of pairs |
| `Subsets(A)` | the set of sets inside `A` |
| `size(A)` | how many members a listed set has |

### Membership

For a listed set, `a in A` asks whether `a` is equal to some member, so it can be undecided: with `x in Integer`,
`x in {x, 2}` holds, and `3 in {x, 2}` is a fault. For the same reason `size({x, 2})` is a fault.

For a carved set, `a` must be in the set it came from and pass the test. For a generated set the general test cannot be computed, so the set may
supply its own:

```
set Even = { 2k | k in Integer }
  contains(n: Integer) = n mod 2 == 0
```

Without one, membership is a fault.

### One set inside another

`A subset B` cannot be worked out in general. As with comparisons (section 6), the procedure is fixed and does not search:

1. They are the same set, or `A` is empty.
2. `A` is listed: each member is tested.
3. `A` was carved, in one step or several, from a set inside `B`.
4. Facts say so, directly or in a chain.
5. `A` or `B` is built with `union`, `intersect`, `minus` or `cross`: its parts are asked.
6. The set says how, as `Interval` does.

Otherwise it is undecided, and a test of it is a fault. `{ n in Integer | n > 5 }` inside `Natural` is undecided until a fact says it, obvious though
it looks: the machine does not reason about tests.

### Drawing members

`n <- A` produces the members of a listed set one at a time, in a fixed order that does not depend on how the set was written. A carved set draws
from the set it came from and keeps what passes. An infinite set can be drawn from if it, or the set it came from, says how:

```
every p <- { n in Natural | isPrime(n) } limit 10 do write(p)
```

A set that does not say how is a fault to draw from.

### Sets in symbolic work

A symbol may stand for a set, and operations on it stay as expressions, as `a + 1` does:

```
A, B in Subsets(Real)

A union B            // stays A union B
x in A union B       // a fault in a test: undecided
```

`Subsets(U)` is a domain, with `union`, `intersect` and `minus` as its operations. That `A union A` is `A` is a law in its library, written in Surd, and
not something the machine knows.

## 8. Structures and domains (proposed)

| Kind | Says | Examples |
|---|---|---|
| `set` | what belongs | `Positive`, `Even` |
| `structure` | which operations exist and which laws hold | `Group`, `Ring`, `Field` |
| `domain` | a set together with its operations, laws and rules, and how elements are stored | `Integer`, `Real`, `Polynomial(Rational)` |

```
structure EuclideanDomain extends IntegralDomain
  a mod b
  a div b
  size(a) -> Natural
```

**Domains are values.** `Polynomial(R)` and `Matrix(R, m, n)` are functions returning domains, and a
user's domain has the same standing as a built-in one. Calling a domain makes an element.

```
domain Dual(R is CommutativeRing) is CommutativeRing
  rep (re: R, eps: R)

  zero  = Self(0, 0)
  one   = Self(1, 0)
  a + b = Self(a.re + b.re, a.eps + b.eps)
  -a    = Self(-a.re, -a.eps)
  a * b = Self(a.re * b.re, a.re * b.eps + a.eps * b.re)

  embed R via r -> Self(r, 0)
```

Many domains need no representation of their own, because they are quotients:

```
val P = Polynomial(Rational)
val t = P.generator
val GaussianRational = P / (t^2 + 1)
```

### Sets inside domains

**The familiar number sets are domains, not bare sets (decided).** `Integer`, `Rational`, `Real` and
`Complex` each come with operations, laws and rules, and can be used wherever a set can.

A set carved out of a domain belongs to it. `Positive` and `Interval(0, 1)` are sets in `Real`, and
`Even` and `Prime` are sets in `Integer`. Their elements use the domain's operations and rules, and
facts say when a result stays in the smaller set:

```
n in Natural

n + 1        // in Natural, by a fact
n - 1        // in Integer: nothing says it stays in Natural
```

So `p in Positive` obeys every rule of `Real`, and any that `Positive` adds. A set may also
carry a structure of its own: `Natural` is a semiring, though not a ring.

### Rules of a domain

A domain may state directed rules, which its elements always obey:

```
domain Complex is Field
  extends Real by i
  i^2 = -1

domain Real is OrderedField
  sqrt(?a^2) = abs(a)
```

They are part of building a value, so they must always make progress and leave one answer. `check`
looks for rules that loop or disagree, though it cannot find every case. Identities that are a matter
of taste, such as `sin^2 + cos^2 => 1`, stay in rule sets that a program applies when it wants them.

### Rules of a structure

A structure may state rules too, and every domain that has the structure inherits them:

```
structure Group extends Monoid
  inv(a)
  ?a * inv(?a) = one
  inv(?a) * ?a = one
  inv(inv(?a)) = a

structure Field extends CommutativeRing
  inverse(a) when a != 0
  ?a * inverse(?a) = one   when a != 0
```

- **On expressions, they rewrite.** With `g in G` for any group `G`, `inv(inv(g))` is `g`.
- **On elements, they are checked.** An element's own code computes its value, so nothing is left to rewrite;
  `check(G)` tests that both sides of every inherited rule agree.
- **Where a structure's rule and a domain's both apply, the more particular wins,** as when choosing a
  definition (section 11).

A law such as `associative(*)` has no direction, so it cannot be a rule: it says how terms may be regrouped or
reordered, and matching and standard forms use it for that.

### Laws

Laws come from a fixed vocabulary: `associative`, `commutative`, `identity`, `inverse`, `idempotent`,
`annihilates`, `distributes`. They are used in three ways:

- **Choosing algorithms.** `gcd` asks for a `EuclideanDomain`.
- **Canonical form and matching.** Terms are reordered only where `+` is commutative.
- **Testing.** `check(Dual(Integer))` tries every declared law on random elements and reports a
  counterexample.

Laws, unlike a domain's directed rules, are **not** run as rewrites. They are the specification; the domain's code computes.
Surd trusts a declared law: `check` can refute one but not prove it.

### Moving between domains

`embed` declares that one domain sits inside another. Mixed arithmetic uses the smallest declared
domain containing both sides. Two equally small candidates are an error, never a guess, and
embeddings that reach the same domain by two routes must agree.

An expression becomes an element explicitly, and back:

```
val p = P.from(x^2 - 1, x)
val e = p.at(x)
```

### Maps that respect operations (proposed)

A `hom` is a function between domains that preserves their operations:

```
hom reduce(n: Integer) -> Mod(7) = Mod(7)(n)

hom det(m: Matrix(Real, 2, 2)) -> Real preserves * =
  m(0, 0) * m(1, 1) - m(0, 1) * m(1, 0)
```

- **It preserves every operation of the structures both domains have,** unless `preserves` names
  fewer. `reduce` preserves `+`, `*`, `0` and `1`; a determinant preserves only `*`.
- **The claim is trusted and can be tested.** `check(reduce)` tries random elements and reports a
  counterexample, as it does for laws.
- **It is an ordinary function otherwise:** passed, stored, and composed with `f >> g`, which
  preserves what both do.
- **It can be lifted.** With `P = Polynomial(Integer)`, `P.lift(reduce)` maps polynomials over `Integer` to polynomials over
  `Mod(7)`, coefficient by coefficient.
- **It is applied only where written.** An `embed` is a `hom` that loses nothing and that mixed
  arithmetic may apply by itself.

Algorithms that work modulo several primes and combine the answers, as fast polynomial `gcd` does,
are written with these.

## 9. Numbers (proposed)

- `Integer` is unbounded and `Rational` is exact. `7/2` is a rational.
- `Real` is a domain whose elements are exact: rationals, constants such as `pi`, and expressions in
  standard form. Equality in it cannot always be decided, so `==` may fault (section 6).

### What a written number means

**A number as written belongs to no one set; a domain or set says how it reads one (decided).** `1.0` can be a
`Real`, a `Complex` or a `MachineReal`, and `1` an `Integer`, a `Rational` or a `MachineInt`. The mechanism is
proposed:

```
domain Real is OrderedField
  literal(d) = d.exact               // 0.1 is exactly 1/10

set MachineReal
  literal(d) = MachineReal.nearest(d) // 0.1 is the nearest machine number

domain Complex is Field
  extends Real by i                  // reads what Real reads
```

`literal` is given the number exactly as written, so nothing is lost before the domain sees it. A domain with
none of its own uses that of a domain embedded in it, so with `t` from `Polynomial(Rational)`, `t + 0.5` adds
exactly `1/2`.

Which set reads it is settled where it is written, by the first of these that applies:

1. **Stated:** `val a: Real = 0.1`, `Real(0.1)`, or an argument whose definitions all want the same set.
2. **The other operand:** in `x + 0.1` with `x in Real`, `0.1` is `1/10`.
3. **The default:** `Integer` without a decimal point, `MachineReal` with one. So `sin(1.0)` is computed.

After that it is an ordinary value of that set. `val a = 0.1` makes a `MachineReal`, and `x + a` is then a fault
that suggests `val a: Real = 0.1` or `exact(a)`.

### Machine numbers (decided)

**`MachineInt` and `MachineReal` are built-in sets, not domains.** They have operations but promise no laws, so
no algebraic rule is ever applied to them: regrouping a machine sum can change its value.

Each has its own functions, reached by its name, and a function that has a machine version says so in a
rule of its own:

```
sin(a: MachineReal) = MachineReal.sin(a)
```

Choosing by set does the rest: `sin(1)` stays `sin(1)`, and `sin(1.0)` is computed.

- **`MachineReal` is not inside `Real`, nor `MachineInt` inside `Integer`.** Otherwise a machine number would take
  on the rules of the larger set, and it also has values that are not real numbers, such as infinity.
- A number written beside a machine number becomes one, by the rule above. Other moves are explicit: `approx(e)` gives a `MachineReal`, `exact(f)` the rational it stands for.
- Sets of a stated size, such as `Int32` and `Float32`, can follow the same pattern later. Unsigned ones with
  wrapping arithmetic really are rings, and can be domains.

## 10. Patterns, unification and relations (proposed)

```
match e
  ?a + 0                 -> a
  ?a * ?a                -> a^2
  ?b ^ (?n: Integer)   -> power(b, n)
```

In a pattern `?a` binds, and a plain name means what it means outside, so `sin(pi)` matches only
`pi`. A repeated hole must match equal things. In a `def`, a parameter that is just a name binds as
usual.

Matching follows the domain's laws: `?a + ?b` can split a sum of five terms, and in a rule each split
is an alternative.

Matching goes one way. **Unification**, `~`, fills in `free` variables on either side, and
**relations** are definitions whose clauses are all tried:

```
def
  append([], ys, ys)
  append(h : t, ys, h : r) :- append(t, ys, r)

free front, back
every append(front, back, [1, 2, 3]) do write(front, back)
```

An unknown never unifies with an expression that contains it. Relations suit problems where several methods might
work and a choice may prove wrong only later. Each method is a clause, and another is added without
touching the rest:

```
def
  integral(?c, x, r) :- independent(c, x) & r ~ c*x
  integral(?u + ?v, x, r) :- integral(u, x, a) & integral(v, x, b) & r ~ a + b
  integral(?u * ?dv, x, r) :-
    integral(dv, x, v)
    integral(v * diff(u, x), x, w)
    r ~ u*v - w
```

The last clause can go round for ever, so a real version carries a limit on depth.

Unification compares expressions as they stand and does not search for rearrangements. Unification modulo
associativity and commutativity can have an enormous number of answers, and is left to libraries.

### Keeping matching affordable

Matching modulo associativity and commutativity is NP-complete, so it is kept away from ordinary
arithmetic:

- **No search:** folding and collecting terms are done by the domain's own code (section 5), not by rules that are searched.
- **Search only for structured patterns** such as `sin(?a)^2 + cos(?a)^2`. Fixed parts are matched
  first, then the parts with fewest candidates. The search grows mainly with the pattern, which is
  small, and candidates are looked up by head.
- **Rules are indexed by their rarest symbol**, so a trigonometric rule is never tried on a sum with
  no `sin` or `cos`.

## 11. Functions (decided, apart from details)

There is one keyword, `def`, and two ways to use it.

**With a body,** a function computes its answer:

```
def f(a) = a^2 + 1
```

It works on symbols when its body does: `f(x)` is `x^2 + 1`. One that tests `a > 0` faults on a symbol that does
not decide it.

**With a signature and a list of cases,** it says where the function exists, and what is known about it there:

```
def sin(Real) -> Interval(-1, 1)
  sin(0)      = 0
  sin(pi / 2) = 1
  sin(pi)     = 0
  sin(-?a)    = -sin(a)
  sin(a: MachineReal) = MachineReal.sin(a)
```

- **Inside the signature's set, a call that no case covers is itself the value.** `sin(1)` stays `sin(1)`,
  because `sin` has a value there even though no case names it.
- **Outside it, a call that no case covers is a fault.** `sin("a")` is an error. A case may cover something
  outside, as the last one does.
- **The result set feeds deciding,** so `sin(x) <= 1` holds for every real `x`.
- **The list may be empty.** `def g(Real) -> Real` declares a function about which nothing else is known, as in a
  differential equation.

The same form serves functions that are computed:

```
def factorial(Natural) -> Natural
  factorial(0) = 1
  factorial(n: PositiveInteger) = n * factorial(n - 1)
```

`factorial(5)` is `120`, `factorial(k)` stays as written for `k in Natural`, and `factorial(-3)` is a fault.

The cost is that a forgotten case shows up as a call left unevaluated, and not as an error.

Cases run on every call, so they should always make progress. Identities that are a matter of choice belong in
rule sets.

### Choosing a definition (decided)

A function may have many definitions, in any number of modules. **The one chosen is the one with the
smallest sets that contain the arguments.** The order in which definitions are written or loaded
does not matter.

```
def abs(Real) -> NonNegativeReal
  abs(a: NonNegativeReal) = a
  abs(a: Negative)        = -a
```

This is one idea for three things. A constant stands for a set of one element, a pattern for the set
of expressions with its shape, and `:` names a set directly. With several arguments, one definition
is smaller than another when no argument's set is larger and at least one is smaller.

| Case | What happens |
|---|---|
| no definition contains the arguments | the call stays as written inside a signature's set, and otherwise faults |
| two apply and neither is smaller | a fault, cured by defining the function on the intersection, `Even & Prime` |
| two modules define it on the same sets | an error when both are loaded |
| it is not known which set is smaller | treated as neither; a `fact A subset B` settles it |
| membership is undecided for a definition that might be the one to choose | the same |

The last case never falls back to a more general definition, which could give a wrong answer.

Selection looks first at the domains of the arguments, which is cheap and can be remembered per
call site. Sets given by a predicate, such as `Prime`, are tested only when a definition for those
domains names one.

This governs every `def`. The cases of a `match` are tried in order, a relation tries all of
its clauses, and a rule set offers every rule that applies.

## 12. Rules and strategies (proposed)

A rule has one of four homes, from the most general to the most particular:

| Home | For | Applied | Example |
|---|---|---|---|
| a structure | what is always true, and always simpler, in every domain of that kind | whenever a value of such a domain is built | `inv(inv(?a)) = a` in `Group` |
| a domain | what is always true there and always simpler | whenever a value is built | `i^2 = -1` in `Complex` |
| a function | that function's own values | whenever it is called | `sin(0) = 0` |
| a rule set | what is true, but a matter of choice | only when a program asks | `sin(?a)^2 + cos(?a)^2 => 1` |

**`=` defines and `=>` rewrites (decided).** The first three homes say what is so, and use `=`, as `def` does. A
rule set offers a step that a program may take or not, and uses `=>`, which also shows which way it goes.

This section is about the last.

```
rules trig
  sin(?a)^2 + cos(?a)^2 => 1
  sin(2 * ?a)           => 2 * sin(a) * cos(a)

rules logs
  log(?a * ?b)          => log(a) + log(b)   when a > 0 and b > 0
```

**A rule set is a function that generates.** `trig(e)` produces each result of rewriting `e` at its
top, and fails if no rule applies. Strategies are therefore ordinary functions:

```
def choice(r, s)(e) = r(e) | s(e)
def attempt(s)(e)   = (s(e) | e) limit 1
def bottomUp(s)(e)  = s(mapParts(bottomUp(s), e))

def fixpoint(s)(e) =
  val next = s(e)
  if same(next, e) then e else fixpoint(s)(next)
```

`attempt` matters: without it, `bottomUp(trig)` fails at the first leaf no rule matches. `same` is
structural identity, which is always decidable, unlike `==`.

Surd does not promise that a user's rules terminate or give one answer, which cannot be decided in
general. It offers step limits, cycle detection, a trace of which rule fired where, and a warning
when two rules disagree on an expression both match.

## 13. Five programs

The test of the design. Each should read better than its Axiom or Mathematica counterpart.

### Differentiation

```
def diff(e, x) =
  match e
    x                                 -> 1
    ?c when independent(c, x)         -> 0
    ?u + ?v                           -> diff(u, x) + diff(v, x)
    ?u * ?v                           -> diff(u, x) * v + u * diff(v, x)
    ?u ^ ?n when independent(n, x)    -> n * u^(n - 1) * diff(u, x)
    ?f(?u)                            -> derivative(f)(u) * diff(u, x)

def derivative(Function) -> Function
  derivative(sin) = cos
  derivative(cos) = a -> -sin(a)
  derivative(exp) = exp
```

A library that adds a function adds its `derivative` clause and leaves `diff` alone.

### Greatest common divisor, in any Euclidean domain

```
def gcd[R is EuclideanDomain](a: R, b: R) =
  var u = a
  var v = b
  while v != 0
    (u, v) := (v, u mod v)
  unitNormal(u)

write(gcd(84, 36))                      // 12
write(gcd(t^2 - 1, t^2 - 3t + 2))       // t - 1
```

### A new domain

With `Dual` from section 8, ordinary functions differentiate themselves:

```
def f(a) = a^3 + 2a

val D = Dual(Integer)
write(f(D(3, 1)))     // (33, 29): f(3) = 33, f'(3) = 29
write(f(x))           // x^3 + 2x
check(D)
```

### Solving quadratics

For an unknown in `Real`:

```
def solve(eq: Equation, x: Symbol) =
  match coefficients(eq.left - eq.right, x)      // lowest power first
    [?c, ?b]     -> -c / b given b != 0
    [?c, ?b, ?a] ->
      val d = b^2 - 4 * a * c
      (-b + sqrt(d)) / 2a given a != 0 and d >= 0
        | (-b - sqrt(d)) / 2a given a != 0 and d >= 0
        | -c / b given a == 0 and b != 0

every r <- [solve(x^2 = 4, x)] do write(r)       // 2, then -2
```

The roots are simply several results. With numbers every condition is decided and the impossible
cases fail. With symbolic coefficients all three cases come back, each saying when it holds. An
equation true for every `x` has no roots to list, and `solve` does not yet say so.

### Simplification

```
def forms(e) =
  e | expand(e) | factor(e) | fixpoint(bottomUp(attempt(trig)))(e)

def simplify(e, cost = size) = least(cost, [f | f <- forms(e)])
```

Simplifying is a search over forms with a chosen measure. Nothing about it is built in.

## 14. Core and library

| In the language | In libraries, written in Surd |
|---|---|
| evaluation, generators, backtracking, faults | `diff`, `solve`, `integrate`, `limit` |
| symbols, expressions, quoting | standard forms; `simplify`, `expand`, `factor` |
| matching, unification, relations | strategies, rule sets, cost measures |
| sets and their operations, facts, the deciding procedure | `Natural`, `Interval` and other particular sets; the laws of `union`; richer facts |
| structures, domains, embeddings, as mechanisms | `Integer`, `Real` and the rest; polynomials, matrices, quotients, finite fields |
| big integers, rationals, machine numbers | Gröbner bases, equality saturation |

## 15. Implementation (proposed)

[`implementation.md`](implementation.md) has the detailed design.

- **Surd is written in sysl (decided),** all of it: front end, machine and the core's data. The
  machine copies dynamic values constantly, so it needs them held inline; and expressions are shared
  by the machine, the matcher and the printer, so they should live in one heap under one collector.
- **The parser is built on the `sysl-lang/parsing` package (decided),** as FunL's is: its cursor, layout
  for indentation, operator precedence and error reports. Parsing machinery that is not about Surd in
  particular goes into that package, not here.
- **Start from FunL's machine design.** One control stack holds choice points and marks, a trail
  undoes bindings, and there is no host recursion. It already runs generators, relations and Prolog.
- **Only what a Surd program can hold goes on the collected heap.**

  | Where | What |
  |---|---|
  | inline, no allocation | small integers, floats, atoms, booleans |
  | collected (`gc`) | expressions, lists, closures, frames, logic variables, domains and their elements |
  | counted (`&T`) or owned (`Buf`) | syntax trees, compiled code, symbol tables, modules, the machine's stacks and trail |

  A collected object may own counted storage, as a closure holds its code and a big integer its
  digits. The other direction needs care: a collected value held by counted storage, such as a
  constant in compiled code or a cell of the machine's stack, must be reported to the collector as a
  root.
- **Code that cannot fail or generate must not pay for backtracking.** Tight loops in `gcd` or
  polynomial multiplication are where a library in the language succeeds or does not.
- **Declared domains are the route to speed.** `a in R` is checked at the call. Once `R` is known to
  be `MachineReal` or `Polynomial(MachineInt)`, a compiler can fix the representation and call its operations
  directly. The language must not contain anything that prevents this, though the first version can
  look operations up at run time.

### The first version (decided: keep it lean)

The first version exists to find out how the language should work. It has an evaluator, a basic simplifier, a
basic equation solver and the well-known functions, and little else.

| In | Left for later |
|---|---|
| exact numbers, `MachineInt`, `MachineReal`, `approx` | machine numbers of a stated size |
| sets: listed, carved and generated, their operations, and facts | symbols that stand for sets |
| symbols in any set, and deciding | |
| `def` in both forms, `if`, `match`, lists, function values | modules, packages |
| several results: `\|`, `<-`, `every`, `limit`; relations, `free`, unification | |
| patterns, rule sets, strategies | rules added by other modules |
| `given`, equations, quoting | `assuming` |
| `sqrt`, `abs`, `exp`, `log`, `sin`, `cos`, `tan`, `pi` | inverse and hyperbolic functions |
| `expand`, `simplify`, `diff`; `solve` for linear and quadratic equations | `factor`, higher degrees, systems, a full `integrate` |
| a small `integral` and a prover of conditions, written as relations | |
| `Integer`, `Rational`, `Real`, `Complex`, and the structures they have, with rules written in Surd | new domains and structures, `hom` |
| a prompt to type at | |

**`simplify`, `diff`, `solve` and `integral` are written in Surd.** That is the test of the design: where one of them is
awkward to write, the language is what changes.

The order is in [`implementation.md`](implementation.md), which starts from FunL's machine.

Domains defined by the program come straight after, since they are the reason for Surd, and by then the ground
under them will have been tested.

## 16. Risks

| Risk | Answer |
|---|---|
| Rule sets loop or disagree | rules are a tool, not the engine; limits, traces, warnings |
| Matching is slow | the no-search tier, indexing, small patterns |
| The library can never be large enough | aim at new mathematics, not at coverage |
| Conditions pile up on answers | drop known and repeated ones first; a condition simplifier if that is not enough |
| Undecided faults become tiresome | good facts for common sets; messages naming the missing one |
| Too many concepts to learn | declaring symbols and `def` alone must suffice for a first hour |
| Axiom's fate: powerful, unloved | the five programs, judged on how they read |

## 17. Open questions

1. **Branches of `sqrt`, `log` and powers.** *Suggested:* on `Real`, `sqrt` of a negative is a fault;
   complex versions belong to `Complex` with principal values.
2. **Symbolic sizes,** as in `Matrix(Real, n, n)` with `n` a symbol. *Suggested:* expressions may use
   them, elements may not.
3. **Are types checked before running?** *Suggested:* dynamically at first, with the annotations
   designed so that a static checker can be added.
4. **Maps that change the operation.** `exp` turns `+` into `*`. *Suggested:* allow
   `preserves + as *`, once something needs it.

## 18. Related systems

| System | What to learn from it |
|---|---|
| FunL | one machine for generators, relations and functions; failure kept apart from faults |
| Icon, Prolog | goal-directed evaluation; unification and the trail |
| Axiom / FriCAS | domains as values with declared structure, and what made them hard to use |
| Mathematica | the convenience of rules, and the cost of making everything one |
| Maude, Stratego | matching modulo laws; strategies as programs |
| Julia, SymPy | speed from declared types; symbolic values inside an ordinary language |
