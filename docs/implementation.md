# Surd: implementation design

How the language in [`design.md`](design.md) is built. All of this is **proposed** unless marked otherwise. Nothing here
has been run.

## 1. What Surd is, to its machine

**Surd is FunL's machine with one thing added: a call may have itself as its value.** (direction decided)

In FunL, `f(a)` produces a value, fails, or faults. In Surd it can also produce *the expression* `f(a)`, when `f` is known to
have a value there and no definition says what it is. That expression is an ordinary value: it is stored, passed, compared,
matched and given to other functions.

**The machine knows no mathematics (decided).** To it `+` is a name, as `sin` is.

| The machine knows | It does not know |
|---|---|
| calls, failure, several results, backtracking | that `a + b` is `b + a` |
| how to choose a definition by set | what `Real` is |
| how to build an expression and take it apart | that `a + a` is `2*a`, or what a coefficient is |
| how to match a pattern against a tree | what a power, a root, a sign or a denominator is |
| that an operator's arguments may be reordered or regrouped, **where Surd code has said so** | why |
| how to add two machine integers, big integers, fractions or floats | which domains use that |

The test of this is in the suite: no source file of the machine may name a mathematical law or domain, and every feature
is tested on an algebra where the usual laws fail (section 10).

## 2. What is taken from FunL

FunL's machine is copied, not depended on: its `Value` and its instructions are closed enums, and Surd adds to both.

| From FunL | Lines, about | Change |
|---|---|---|
| control stack, marks, trail, frames, generators | 1,500 | none expected |
| run loop, instructions, emitter | 1,800 | Prolog's built-ins, regex, scanning and tasks come out |
| function clauses and their index | 1,300 | clauses are put in order by set (section 5) |
| values, objects, collector, lists, maps, numbers | 3,000 | symbols, expressions, sets and domains go in |
| scanner, parser, name resolution, compiling | 7,500 | Surd's syntax; literals touching names |
| unification, logic variables, relations | 750 | expressions unify; the occurs check is always made (section 8) |

Left behind: the reader for Prolog's own syntax (relations in FunL's syntax stay), regexes and string scanning, graphics, files and processes, tasks, packages. Anything
of these can be brought over when it is wanted.

## 3. Values

FunL's values, and these:

| Value | Holds |
|---|---|
| `Symbol` | a name, and the set it was declared in |
| `Expr` | a **head**, which is a function value; its **arguments**; and the **set** it is known to be in |
| `Set` | what kind it is, its parts, and the facts stated of it (below) |
| `Domain` | a set with its operations, the structures it has, and its `literal` |
| `Element` | a domain and a representation, as `Dual(Integer)(3, 1)` |

- **An expression is a tree and nothing else.** There is no kind for sums, products or powers. `x + 1` has the head `+` and the
  arguments `x`, `1`.
- **The head is the function itself, not its name,** so two modules may each have a `norm`.
- **Any number of arguments.** `+` with five is one node, when the code that built it chose so.
- **Immutable, on the collected heap, with its hash and size kept,** so comparing and looking up are fast.
- Two symbols are the same when name and set agree.

Code that is quoted is the same thing: `'(if a then b else c)` is an expression whose head is `if`. So a program can build,
match and evaluate code with what it uses for mathematics.

### Sets

A set is one of a few kinds, and the machine knows how to test membership in each:

| Kind | Holds | `a in A` |
|---|---|---|
| listed | its members, without repeats, in the order of `order` | hashed look-up by `same`; failing that, `==` with each |
| carved | the set it came from, and a test | in that set, and the test succeeds |
| generated | an expression, and the sets its variables range over | its own `contains`, or a fault |
| `union`, `intersect`, `minus`, `cross` | the sets it was built from | asks them |
| `Subsets(A)` | `A` | `a subset A` |
| domain | the domain | a comparison of two pointers, then `embed` |
| machine kind | the kind of value, as for `MachineInt` | a look at the value's tag |

- **A set may also carry functions of its own:** `contains`, how to draw from it, and how it compares with another. They are Surd code.
- **The test is kept as an expression as well as compiled,** so a library can look at it and reason where the machine does not.
- **Looking up by `same` comes first** because it can only say yes. Saying no needs `==` to be decided for every member.
- **Members count as repeats only when `same`.** Whether `{x, 2}` has one member or two is unknown, so `size` is a fault there.
- **`subset` follows the design's six steps** (design, section 7). Its answers between named sets are kept, and forgotten when a fact is added.
- **Choosing a definition uses the same `subset`,** except that undecided there means neither is smaller, not a fault.
- **Carving needs a set to carve from, checked when compiling,** which is what keeps Russell's paradox out.

### Primitives for expressions

These are all a library needs, and none knows any mathematics:

| Primitive | Answers |
|---|---|
| `hold(f, args)` | the expression `f(args)`, without calling `f` |
| `head(e)`, `args(e)` | its parts |
| `setOf(e)` | the set it is known to be in |
| `same(a, b)` | whether the trees are identical |
| `order(a, b)` | -1, 0 or 1, by a fixed order over all values that means nothing except that it is always the same |
| `eval(e)` | what calling it gives |

## 4. What a call does

Operators are functions, so this is also what `a + b` does.

1. Evaluate the arguments.
2. Choose the definition with the smallest sets that contain them (section 5). Run it, as in FunL.
3. If there is none, and the arguments are inside a signature of `f`, the value is `hold(f, args)`, in the signature's result set.
4. Otherwise it is a fault: *`+` is not defined for a list and a symbol in `Real`*.

Step 3 is the whole of what makes the language symbolic.

**Rules are definitions.** What a structure, a domain or a function says with `=` becomes a definition of the operator it is about, for that
set. `?a + zero = a` in `Monoid` defines `+`, for every domain that is a monoid. So there is one mechanism, and building a value
"applies the domain's rules" only because building is calling `+`. Rule sets, with `=>`, are separate functions and are
never applied by themselves.

**Machine integers stay fast.** Adding two small integers is done in the instruction itself, as in FunL, and a program may not redefine `+`
on `Integer`. Any other pair takes the steps above.

### An example

With `x in Real`, `x + 1 + x`:

| Call | What happens |
|---|---|
| `x + 1` | `1` is read as a `Real`. `Real`'s own code for `+` runs; it has nothing to combine, and answers `hold(+, [x, 1])` |
| `(x + 1) + x` | the same code sees two terms alike, and answers `hold(+, [2*x, 1])` |

With `A` in a domain that declares `+` and says nothing of it, the second would be `hold(+, [hold(+, [A, 1]), A])`. The
machine did the same in both cases.

## 5. Choosing a definition

**The order is worked out when definitions are loaded, not when a function is called.** All definitions of a function, from every
module, are sorted so that one with smaller sets comes before one with larger. Running them is then what FunL does already: try each
clause, and commit to the first whose head fits.

- Which set is smaller is settled by `subset` (section 3).
- Two that overlap with neither smaller are found at loading. A call that fits both is a fault naming the two.
- A head is tested in this order: domain of each argument (a comparison of two pointers), shape, other sets, `when`.
- A set's membership function is Surd code, called as any other, so it may itself search or fault.
- FunL's clause index carries over: clauses are looked up by the head of the first argument that some clause tests.
- Loading more definitions of a function sorts it again. Nothing already built changes.

## 6. Standard forms

**Collecting, ordering and folding are Surd code, belonging to the domain.** `Real` in the library might say:

```
domain Real is OrderedField
  commutative(+)
  associative(+)

  a + b = sumOf(merge(terms(a), terms(b)))
  a - b = a + (-1) * b
```

`terms`, `merge` and `sumOf` are ordinary functions, `merge` going by `order`, and `sumOf` ends in `hold(+, ...)`. A structure's library
can offer them to every ring, so that a new domain gets them with one line, or writes its own, or has none.

So `a*b` and `b*a` are one expression in `Real` because `Real`'s code puts factors in order, and two in `Matrix` because its code does not.

**This is the largest risk to speed,** since every symbolic `+` runs Surd code. If measuring shows it matters, the remedy is a
primitive that merges two ordered lists and combines equal keys by a function it is given. That knows no mathematics either.

## 7. Patterns

**A pattern compiles to instructions,** as a FunL clause head and a FunL regex do. Its choices are ordinary choice points, so
a rule that can match in several ways is a generator, and `when` can send it back for another. There is no separate matcher.

| Pattern | Matches |
|---|---|
| `?a` | anything; a second `?a` must be `same` |
| `?a: S` | what is in `S` |
| `f(p, q)` | an expression with the head `f` and arguments that match |
| `?f(p)` | any head |
| anything without holes | what is `same` as its value |

**Operators declared `commutative` or `associative` are shared out (decided).** The machine obeys the declaration without knowing why, and with none it
matches exactly what is written. The declaration is a mark on the operator *in a domain*, and the
instruction looks at it for the expression in hand:

| Declared | `?a + ?b` against arguments `p, q, r` |
|---|---|
| neither | no match: there are three |
| associative | `p` and `q + r`; `p + q` and `r` |
| commutative and associative | one argument and the rest, each in turn |

Parts whose holes are all filled go first, then parts with a head of their own, then bare holes, the last of which takes the rest. That
was worked out and tested in the earlier matcher, and holds for any operator. Its rules on coefficients, roots, signs and denominators do not come along.

**What is written is what is matched.** `2 * ?a` matches `2*x`, and not `6*x`: that six is twice three is arithmetic. A library can offer it as a
function a pattern may call. One question is open (section 11).

## 8. Relations

**Relations are part of the core (decided).** They are for problems where several methods might work, which one is not known in advance, and a
choice may prove wrong only later: integrating, proving conditions, solving, finding derivations. Where there is one obvious way
forward, as in `diff` and `expand`, a function is faster and easier to debug. Each can call the other, as in FunL.

- **All the clauses are tried, in the order written.** They are not sorted by set, and the first that fits does not exclude the rest.
- **Two expressions unify** when they have the same head, as many arguments, and arguments that unify in turn. A symbol unifies only with itself. The
  machine uses no law: `2*a ~ 6` fails, and finding `a = 3` is the work of `solve`.
- **The occurs check is always made,** so `v ~ sin(v)` fails for a free `v`. FunL leaves it out by default.
- **Arithmetic on an unknown that is not yet filled in is a fault.** So no expression is put in standard form with a hole in it, to be wrong once the
  hole is filled. This is why an answer is built by the last goal, `r ~ a + b`, and not written in the head.
- **A fault ends the search; only failure tries the next clause.** A goal about something that may be undecided asks
  `decide(x > 0) == #true`, which fails where `x > 0` would fault.
- **A search that may go round for ever carries its own limit,** as an argument. The machine adds none.

## 9. Deciding

`a > b` is a call like any other, and `>` is an operator that an ordered structure has. It succeeds, fails, or faults because no definition decides it.

- The machine supplies one thing: **from the sets of the arguments, the set of the result,** using signatures and facts.
- `a > b` asking whether `a - b` is in `Positive` is a definition in `OrderedGroup`, in Surd.
- `same` always answers. `==` is the domain's: for `Integer` it is exact, for `Real` it may fault.

## 10. Order of work

Each step ends in something that can be typed at a prompt, and with the three testing passes.

| | Works at the end | Shows |
|---|---|---|
| 1 | FunL's core with Surd's syntax: `def`, `val`, `if`, `match`, lists, `every`, `<-`, exact numbers, a prompt | the base is sound after trimming |
| 2 | `x in S`, signatures, calls that are their own value, `hold`, `head`, `args`, `same`, `order`, quoting, printing | symbols are natural in the language |
| 3 | sets of every kind and their operations, drawing from them, facts, choosing by set, deciding | selection works before any algebra depends on it |
| 4 | structures and domains; `Integer`, `Rational`, `Real` written in Surd; **timing** | standard forms can live in the library |
| 5 | patterns over expressions, declared operators, rule sets, strategies; `free`, `~` and relations | rules and searches are usable |
| 6 | `given`; `diff`, `expand`, `simplify`, `solve`; the well-known functions; a small `integral` and a prover of conditions, both as relations | the design's five programs, and that relations earn their place |

**From step 2 on, every feature is tested on several algebras:**

| Algebra | Breaks the assumption that |
|---|---|
| words in a group | there is a `+`, or that order does not matter |
| matrices | `a*b` is `b*a` |
| max-plus | `a + a` is `2*a` (it is `a`), or that there are negatives |
| an operator with no laws | anything may be rearranged |
| `Real` | nothing: the familiar case |

## 11. Open questions

1. **How is `?a^2 - ?b^2` matched in `Real`,** where `x^2 - y^2` is held as `x^2 + (-1)*y^2`? *Suggested:* a rule's pattern is put through the domain's
   own code when it is loaded, with its holes as symbols. The rule then has the same form as what it meets, whatever that is. The cost is that a domain's
   code may put a hole where its name sorts, which already caused trouble once; a domain would have to order holes last.
2. **Mixed sets:** is `x + n`, with `x in Real` and `n in Integer`, settled by turning `n` into a `Real` first? *Suggested:* yes, by the declared `embed`, before step 2 of a call.
3. **Is a domain's code for `+` allowed to call `+`?** It must, to add coefficients, and it can loop. *Suggested:* allowed, with a limit on depth that names the
   definitions going round.

## 12. The code set aside

The tag `commuting-core` holds expressions and matching for commuting numbers, in sysl, with its rules and tests. It is not built on. It remains
useful for its test cases, which say what `Real`'s library should do, and for how it matched deep patterns without recursion.

## 13. Where this stands

Parked in January 2027, before any of the code described here was written.

**To settle first:**

- the three questions in section 11, none of whose suggestions has been agreed. Only step 5 depends on the first.
- whether this document as a whole is agreed. Parts marked decided are; the rest is proposed.
- the smaller questions in [`design.md`](design.md), section 17: branches of `sqrt` and `log`, symbolic sizes, checking before running, and maps
  that change the operation.

**Then step 1 of section 10:** FunL's core cut down to what Surd needs, with Surd's syntax and a prompt.

**The assumptions most in doubt,** none of them measured:

| Assumption | Found out in |
|---|---|
| standard forms written in Surd are fast enough | step 4 |
| putting a rule's pattern through the domain's code gives a form that matches | step 5 |
| relations make `integral` and a prover easier to write than functions would | step 6 |
