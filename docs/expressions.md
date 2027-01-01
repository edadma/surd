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

Each question answers "known" or "not known". Not known never means false. Every answer but "defined" is given
only for an expression that is also known to be defined: `1 + 0*x^(-1)` is not known to be positive.

Signs multiply through a product, a nonpositive part being the negative of a nonnegative one, and a literal
integer power has the sign of the product it stands for. So `x^(-3)` is known negative where `x` is.

- **Integer:** an integer; a symbol of an integer set; a sum or product with integer coefficients and constant
  whose parts are all known integers; a known integer to a literal integer power of 0 or more.
- **Positive:** a positive number; a symbol of `Positive` or `PositiveInteger`; a sum whose parts, with their
  coefficients, are all known nonnegative with at least one positive; a product whose known signs make it
  positive; a positive base to a power known to be real; an even literal power of a known nonzero.
- **Negative:** the same with the sign turned.
- **Nonnegative:** known positive; zero; a symbol of `NonNegative` or `Natural`; sums and products of known
  nonnegatives; an even literal power, 0 or more, of anything real and defined.
- **Nonzero:** known positive or negative; a symbol of `NonZero`; a product with nonzero coefficient whose
  bases are all known nonzero; a known nonzero to a known integer power.
- **Defined:** a number or symbol; a sum, product or total function (`sin`, `cos`, `exp`) of defined parts; a
  defined base to a literal integer power of 0 or more; a known nonzero defined base to a known integer; a
  known positive defined base to any defined power. `log` is defined where its argument is known positive,
  `sqrt` where it is known nonnegative. Each of these five takes exactly one argument, and with any other number
  it is not known to be defined. Nor is any other function; names are exact, so `Sin` is one.

## Sums

1. A sum inside a sum is flattened, and so is a number times a sum, with the number multiplied through. So
   `(x + y) - (x + y)` cancels.
2. Constants fold. Like terms, being those equal apart from coefficient, collect.
3. A term whose coefficient becomes 0 disappears if it is known to be defined. Otherwise its *undefined parts*
   (below) stay with coefficient 0: `1/x - 1/x` and `y/x - y/x` are both `0*x^(-1)`. A part goes when another
   term has it already: `0*x^(-1) + y*x^(-1)` is `y*x^(-1)`. The parts left of all such terms are one term:
   `1/x - 1/x + 1/y - 1/y` is `0*x^(-1)*y^(-1)`.
4. A sum of nothing is its constant. A sum of one term with constant 0 is that term.
5. Adding 0 changes nothing.

## Products

1. A product inside a product is flattened, and coefficients multiply.
2. **A number other than 0 multiplies through a sum it stands alone with; nothing else does.** `2*(x + 1)` is
   `2*x + 2`, while `x*(x + 1)` stays.
3. A coefficient of 0 removes every factor known to be defined. Of the others their *undefined parts* (below)
   stay, with coefficient 0: with `b` positive, `0 * b^(1/y + 2)` is `0*y^(-1)`, and `0 * (1/x + 1/y)` is
   `0*x^(-1)*y^(-1)`.
4. Factors with the same base combine when that changes nothing about where they are defined:
   - known integer exponents add when each is a positive multiple of the other, or both are 0: `x^2 * x^5` is
     `x^7`, and with `n` an integer `x^(2*n) * x^n` is `x^(3*n)`;
   - any literal integer exponents add when the base is known nonzero;
   - any exponents add when the base is known positive.

   Where the base is not known positive, a power whose exponent is not known to be an integer is a base itself,
   taken once: `y^z * y^z` is `(y^z)^2`, and that times `y^z` is `(y^z)^3`. So **equal factors are always one
   power**. Otherwise both factors stay: `x^2 * x^(-1)`, `x * x^n`, `x^n * x^(-n)`, `y^z * y^(-z)` and
   `x^(1/2) * x^(3/2)` keep two.
5. **A sum to a literal integer power, as one of several factors or to a power other than 1, has its number taken
   out.** The number is the greatest that leaves whole coefficients with no common factor, with the sign that
   makes the first term positive. The constant counts as the last term, and a term of coefficient 0 does not
   count. So `(2*x + 2)*(x + 1)` is `2*(x + 1)^2`, `(2*x + 2)*y` is `2*y*(x + 1)`, `(-x - y)^2` is `(x + y)^2`,
   and `(0*y^(-1) - 2)*x` is `-2*x*(0*y^(-1) + 1)`.
6. A product of nothing is its coefficient. One factor with exponent 1 and coefficient 1 is its base.

## Undefined parts

What is 0 wherever it is defined still says where that is, by the parts of it that may be undefined, each once:

- An expression known to be defined has none.
- Those of a sum or a product are those of all its terms or factors.
- Those of a power to 0 or a positive literal integer are those of its base.
- A power to a negative literal integer is one part, the base to the `-1`: `0 * x^(-5)` is `0*x^(-1)`.
- Of a base not known positive, a power to any other known integer that is not literal is one part, to the exponent
  without the positive number that can be taken out of it: with `n` an integer, `0 * x^(2*n)` is `0*x^n`, and
  `0 * x^(-4*n - 6)` is `0*x^(-2*n - 3)`.
- Those of any other power of a known positive base are those of the exponent.
- Any other power, and a call, is a part itself.

## Powers

1. `b^1` is `b`. `b^0` is `1` where `b` is known to be defined; `0^0` is `1`.
2. A number to a literal integer power is computed. `0` to a negative literal power, a fraction too, is refused:
   *division by zero*. `0` to any other power stays: `0^(1/2)`, `0^x`.
3. A number to a fractional power stays, except that `1` to any defined power is `1`. `4^(1/2)` stays.
   **The whole part of the exponent is split off** where the base is known positive and is a number, a product, or
   a sum with a number to take out, so that the fraction left is between 0 and 1: `2^(3/2)` is `2*2^(1/2)`, and
   `2^(-1/2)` is `1/2*2^(1/2)`. Of an exponent that is a sum, it is the whole part of the constant: `2^(x + 5/2)`
   is `4*2^(x + 1/2)`.
4. `(b^m)^n` is `b^(m*n)` when `b` is known positive, or when `n` is a literal integer, `m` is a known integer,
   and one of these holds: `n` is positive; `m` is known nonnegative; `b` is known nonzero. Otherwise it stays:
   `(x^(-1))^(-1)` is undefined at 0 and `x` is not, and `(x^(-1))^0` is not `1`. This goes before rule 3: with
   `b` positive, `(b^x)^(y + 3/2)` is `b^(1/2*x*(2*y + 3))`, with nothing split off.
5. A product to a literal integer power is distributed: `(2*x*y)^3` is `8*x^3*y^3`. A sum is not.
6. No number may reach 2^(2^26 + 1), above or below the line of a fraction. One that would, however it comes
   about, is refused, never a crash: *result too large*. An exponent of anything but a number is not worked out,
   so it may be any number there is.

## Order

One total order over all expressions fixes how terms and factors are stored and printed, so the same operands
in any order and any grouping give the same expression, wherever the rules above apply equally.

- Terms: higher total degree first, then by the order of their factors; the constant is last. Degree counts
  literal exponents of symbols; anything else counts as 0.
- Factors: symbols by name, then calls by name and arguments, then sums, then the rest; a tie goes to the
  higher exponent.

What that leaves open is settled so that the order is total:

- Names go by their characters' code points, a name before one that begins with it.
- Symbols of one name go by their set, in the order of the table of sets above.
- "The rest" are powers and products, which go as terms do, and then numbers.
- Of two exponents that are not both literal, the one that comes first as a term is first.
- Where one list of factors or terms begins with the whole of the other, the longer is first; of two argument
  lists, the shorter.
- What still ties goes to the smaller coefficient, those of two sums being compared in turn, and then the smaller
  constant. Two numbers go by size, the
  smaller first.

## Equality

`same(a, b)` is identity of structure, and always answers.

## Printing

Printed text uses only `+ - * / ^`, brackets and calls, and reads back with the usual precedence. A name is
printed exactly as it is, whatever is in it; keeping names to what can be read back is for whoever makes them.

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
simplify, and may be refused with *division by zero*. An `x` inside `v` is not replaced again. If `x` is not a
symbol it is refused: *only a symbol can be substituted for*.

For a `v` known to be in the set of `x`, the result has the value of what was first written with `v` in place of
`x`. It may have another structure, since the rules ask what is known at the time: `(b^2)^(1/2)` is `b` for a
positive `b`, so `2*b` for `b` gives `2*b`, while `((2*b)^2)^(1/2)` is `(4*b^2)^(1/2)`.

## Any order, any grouping

The same operands, added or multiplied in any order and any grouping, give the same expression, wherever each
way of grouping them is accepted. These are the cases that depend on more than one rule, and each has a test:

| Operands | Result |
|---|---|
| `2*(x + 1)`, `y`, `-y` added | `2*x + 2` |
| `2`, `x + 1`, `x + 1` multiplied | `2*(x + 1)^2` |
| `2^(1/3)`, `2^(2/3)`, `2^(1/2)` multiplied | `2*2^(1/2)` |
| `0`, `b^2`, `b^(1/y)` multiplied, `b` positive | `0*y^(-1)` |
| `0`, `b^(1/y)`, `b^(1/y)` multiplied, `b` positive | `0*y^(-1)` |
| `0`, `1/x + 1/y`, `z`, `1/z` multiplied | `0*x^(-1)*y^(-1)*z^(-1)` |
| `1/(x*y)`, `-1/(x*y)`, `1/x`, `z` added | `z + x^(-1) + 0*y^(-1)` |
| `y^z`, `y^z`, `y^z` multiplied | `(y^z)^3` |
| `x^n`, `x^n`, `x^(-n)`, `x` multiplied, `n` an integer | `x^(-n)*x^(2*n)*x` |
| `0`, `x^n`, `x^n` multiplied, `n` an integer | `0*x^n` |
