# Surd

**Symbolic Unification, Rewriting and Domains**

Surd is a programming language for mathematics. Symbols and expressions are ordinary values, search
is part of evaluation, and algebraic domains are things a program defines. What a computer algebra
system has built in (`diff`, `solve`, `factor`, `simplify`) is a library of functions written in
Surd, which anyone can read, replace or extend.

A surd is a root left in exact form: `√2`, not `1.414`. Surd treats every expression that way.

Status: design, parked since January 2027. There is nothing to run yet. Where it stopped, and what is undecided, is in
[section 13 of the implementation design](docs/implementation.md#13-where-this-stands).

- [`docs/design.md`](docs/design.md): the starting design
- [`docs/implementation.md`](docs/implementation.md): how it is to be built
- [`docs/testing.md`](docs/testing.md): how it is tested
