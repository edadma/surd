# Surd

**Symbolic Unification, Rewriting and Domains**

Surd is a programming language for mathematics. Symbols and expressions are ordinary values, search
is part of evaluation, and algebraic domains are things a program defines. What a computer algebra
system has built in (`diff`, `solve`, `factor`, `simplify`) is a library of functions written in
Surd, which anyone can read, replace or extend.

A surd is a root left in exact form: `√2`, not `1.414`. Surd treats every expression that way.

Status: design, with a prototype of the core under way.

- [`docs/design.md`](docs/design.md): the starting design
- [`docs/expressions.md`](docs/expressions.md): exactly what building an expression does
- [`docs/testing.md`](docs/testing.md): how it is tested
