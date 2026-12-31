# Expressions: exact rules

This says precisely what building an expression does. It covers commuting symbols and exact numbers. Floats,
symbols that do not commute, quoting and `given` are not covered yet.

## Principle

Building never changes the value of an expression **or where it is defined**. `x / x` is undefined at 0 and
`1` is not, so one does not become the other unless `x` is known to be nonzero.

## Kinds

| Kind | Holds |
|---|---|
| number | an exact integer of any size, or a fraction in lowest terms |
| symbol | a name and a set; two symbols are the same when both agree |
| sum | a constant, and distinct terms each with a coefficient |
| product | a coefficient, and factors that are each a base and an exponent |
| call | a function's name and its arguments |

A power is a product of one factor with coefficient 1. `a - b` is `a + (-1)*b`, `-a` is `(-1)*a`, and `a / b`
is `a * b^(-1)`.

## Sets of a symbol

`Real`, `NonZero`, `Positive`, `Negative`, `NonNegative`, `Integer`, `Natural` (0 and up), `PositiveInteger`.

## What is known

Each question answers "known" or "not known". Not known never means false.

- **Integer:** an integer; a symbol of an integer set; a sum or product with integer coefficients and constant
  whose parts are all known integers; a known integer to a literal power of 0 or more.
- **Positive:** a positive number; a symbol of `Positive` or `PositiveInteger`; a sum whose parts, with their
  coefficients, are all known nonnegative with at least one positive; a product whose known signs make it
  positive; a positive base to a power known to be real; an even literal power of a known nonzero.
- **Negative:** the same with the sign turned.
- **Nonnegative:** known positive; zero; a symbol of `NonNegative` or `Natural`; sums and products of known
  nonnegatives; an even literal power, 0 or more, of anything real and defined.
- **Nonzero:** known positive or negative; a symbol of `NonZero`; a product with nonzero coefficient whose
  bases are all known nonzero; a known nonzero to a literal integer power.
- **Defined:** a number or symbol; a sum, product or total function (`sin`, `cos`, `exp`) of defined parts; a
  defined base to a literal integer power of 0 or more; a known nonzero defined base to a known integer; a
  known positive defined base to any defined power. `log` is defined where its argument is known positive,
  `sqrt` where it is known nonnegative. Any other function is not known to be defined.

## Sums

1. A sum inside a sum is flattened. A number times a sum, **added to something**, is flattened too, with the
   number multiplied through, so `(x + y) - (x + y)` can cancel.
2. Constants fold. Like terms, being those equal apart from coefficient, collect.
3. A term whose coefficient becomes 0 disappears if it is known to be defined. Otherwise it stays with
   coefficient 0: `1/x - 1/x` is `0*x^(-1)`.
4. A sum of nothing is its constant. A sum of one term with constant 0 is that term.
5. Adding 0 changes nothing: `2*(x + 1) + 0` is `2*(x + 1)`.

## Products

1. A product inside a product is flattened, and coefficients multiply.
2. **A product is never multiplied out over a sum**: `2*(x + 1)` and `x*(x + 1)` stay.
3. A coefficient of 0 removes every factor known to be defined. If any remain, they stay with coefficient 0.
4. Factors with the same base combine when that changes nothing about where they are defined:
   - literal integer exponents that are both positive, or both negative, add;
   - any literal integer exponents add when the base is known nonzero;
   - any exponents add when the base is known positive.
   Otherwise both factors stay, so `x^2 * x^(-1)` keeps two factors.
5. A product of nothing is its coefficient. One factor with exponent 1 and coefficient 1 is its base.

## Powers

1. `b^1` is `b`. `b^0` is `1` where `b` is known to be defined; `0^0` is `1`.
2. A number to a literal integer power is computed. `0` to a negative power is refused: *division by zero*.
3. A number to a fractional power stays, except that `1` to any defined power is `1`. `4^(1/2)` stays.
4. `(b^m)^n` is `b^(m*n)` when `n` is a literal integer and `m` is a known integer, or when `b` is known
   positive.
5. A product to a literal integer power is distributed: `(2*x*y)^3` is `8*x^3*y^3`. A sum is not.
6. A result too large to compute is refused, never a crash.

## Order

One total order over all expressions fixes how terms and factors are stored and printed, so the same operands
in any order and any grouping give the same expression, wherever the rules above apply equally.

- Terms: higher total degree first, then by the order of their factors; the constant is last. Degree counts
  literal exponents of symbols; anything else counts as 0.
- Factors: symbols by name, then calls by name and arguments, then sums, then the rest; a tie goes to the
  higher exponent.

## Equality

`same(a, b)` is identity of structure, and always answers.

## Printing

Printed text uses only `+ - * / ^`, brackets and calls, and reads back with the usual precedence.

| Expression | Prints |
|---|---|
| sum of `x^2`, `3x`, `1` | `x^2 + 3*x + 1` |
| sum of `x` and `-2y` | `x - 2*y` |
| `-1` times `x` | `-x` |
| `1/2` times `x` | `1/2*x` |
| `x` to the `-1` | `x^(-1)` |
| `x` to the `1/2` | `x^(1/2)` |
| `x + 1`, squared | `(x + 1)^2` |
| `-2`, to the `n` | `(-2)^n` |

## Substitution

`subst(e, x, v)` replaces a symbol everywhere and builds the result again by all the rules above, so it may
simplify, and may be refused with *division by zero*.
