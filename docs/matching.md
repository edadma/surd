# Matching: exact rules (draft)

This says precisely what a pattern matches, which answers it gives, and in what order. It builds on
[`expressions.md`](expressions.md).

## Principle

**Filling a pattern's holes with a match's answers, and building the result, gives back what was matched.** Every
answer must pass this; it is also the main test.

The reverse is not promised. Some ways of filling the holes are left out on purpose, because they would make rules
run for ever or give answers by the thousand. Each is listed under "What is left out".

## Patterns

| Pattern | Matches |
|---|---|
| `?a` | anything, and calls it `a` |
| `?a: S` | anything known to be in the set `S` |
| `3`, `pi`, `x` | exactly that |
| `f(p, q)` | a call of `f` with as many arguments, each matching in its place |
| `?f(p)` | a call of any function of one argument |
| `p + q`, `p * q`, `p ^ q` | see below |
| `p when c` | what `p` matches, if `c` is then known to hold |

1. **A pattern is built by the rules for expressions,** with each hole standing for something defined about which
   nothing else is known. So `?a * ?a` is `?a^2`, and `?a + ?a` is `2*?a`.
2. A pattern that loses a hole when built, as `?a - ?a` does, is refused: *the pattern does not depend on ?a*.
3. **A hole used twice must be the same both times,** by `same`.
4. "Known" has its meaning from `expressions.md`. A set or condition that is not known to hold does not match, and
   is never a fault.

## Pieces

The pieces of a sum are its terms, each with its coefficient, and its constant if that is not 0. The pieces of a
product are its factors, each with its exponent, and its coefficient if that is not 1. Anything else is one piece.

**A sum pattern matches only a sum, and a product pattern only a product.** `?u + ?v` does not match `x` with
`v = 0`, nor `?u * ?v` match `x` with `v = 1`, nor `?b ^ ?n` match `x` with `n = 1`.

## Sharing out the pieces

The parts of a sum or product pattern take pieces in this order:

1. **Fixed parts,** with no holes or only holes already filled. Each must be there.
2. **Shaped parts,** such as `sin(?a)^2`, in the order written. Each takes one piece.
3. **Holes with a set or an earlier use,** in the order written. Each takes one piece.
4. **Other holes,** in the order written. Each but the last takes one piece; **the last takes all that remain,**
   and at least one must.

If there is no part of the fourth kind, no piece may be left over.

Pieces are tried in the order they are stored. When a choice fails or another answer is wanted, the latest choice
moves on first. The same answer is given only once.

| Pattern | Against | Answers, in order |
|---|---|---|
| `?u + ?v` | `x + y + z` | `x`, `y + z`; then `y`, `x + z`; then `z`, `x + y` |
| `?r + (?n: Integer)` | `x + y + 3` | `3`, with `x + y` for `r` |
| `?u * ?v` | `2*x*y` | `2`, `x*y`; then `x`, `2*y`; then `y`, `2*x` |
| `x + ?r` | `x + y` | `y` |
| `x + ?r` | `y + z` | none |

## Numbers in front of a hole

`k * ?a`, with `k` a number, matches a piece or a whole expression with coefficient `c` when `c / k` is positive,
and is a whole number unless `k` is 1 or -1. For a sum, every coefficient must divide in this way, except that only
the first need be positive.

| Pattern | Against | `a` |
|---|---|---|
| `2 * ?a` | `6*x` | `3*x` |
| `2 * ?a` | `x` | no match |
| `2 * ?a` | `3*x` | no match |
| `-?a` | `-1/2*x` | `1/2*x` |
| `-?a` | `x` | no match |
| `-?a` | `-x + y` | `x - y` |
| `-?a` | `x - y` | no match |
| `?a - ?b` | `x - 2*y` | `x`, with `2*y` for `b` |
| `?a - ?b` | `x + y` | no match |

Without this, `sin(2 * ?a)` would match `sin(x)` with half of `x`, and its rule would never stop.

## Powers

1. `?b ^ ?n` matches one factor with coefficient 1 and an exponent other than 1.
2. `?a ^ k`, with `k` a literal integer other than 1, matches when every exponent divided by `k` is a positive whole
   number and the coefficient is an exact `k`th power: `?a^2` matches `x^4` with `x^2`, and `4*x^2*y^2` with
   `2*x*y`. It does not match `x^3`, `x^(-2)` or `2*x^2`.
3. `?a / ?b` is `?a * ?b^(-1)`. Its denominator takes every factor with a negative literal exponent, and the
   coefficient's denominator: `3/2*x*y^(-1)` gives `3*x` and `2*y`. With neither there is no match.

## Whole and part

| Used in | The pattern must account for |
|---|---|
| `match`, and the cases of a `def` | all of the expression |
| a rule set | some of the pieces of a sum or product; the rest are kept |

In a rule set, `sin(?a)^2 + cos(?a)^2 => 1` turns `sin(x)^2 + cos(x)^2 + y` into `y + 1`. A pattern whose last hole
takes all that remain leaves nothing over.

**The pieces of a sum may all carry the same multiple.** `3*sin(x)^2 + 3*cos(x)^2` becomes `3`. With `5` and `3` in
front there is no match, and neither is there with a symbol in front; `factor` first.

A rule applies at the top of an expression. Looking inside is the work of a strategy.

## Limits

A match that tries more than a set number of ways is refused: *too many ways to match*. It never answers "no" when
it has only given up.

## What is left out

- A hole that is not the last takes one piece, never several: `?u + ?v` against four terms gives four answers, not
  the fourteen there are.
- Nothing is supplied that is not there: no `+ 0`, `* 1` or `^ 1`.
- Numbers are not split: `?u * ?v` does not match `6`, nor `?u + ?v` match `5`.
- No identity is used to find a match: `sin(?a)^2` does not match `1 - cos(x)^2`.
