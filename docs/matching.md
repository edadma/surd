# Matching: exact rules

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
2. A pattern that loses a hole when built, as `?a - ?a` does, is refused: *the pattern does not depend on ?a*. Only
   the whole pattern counts, so `?a - ?a + ?a` is `?a`. If it loses several, the one written first is named.
3. **A hole used twice must be the same both times,** by `same`. So must the function of a `?f` used twice. One
   name cannot be both: `?f(?f)` is refused, *?f stands for a function and for a value*.
4. "Known" has its meaning from `expressions.md`. A set or condition that is not known to hold does not match, and
   is never a fault. What is known to be in `Real` is what is known to be defined.
5. A set given at one use of a hole holds at every use, and a hole given two sets must be in both.
6. **A condition is asked once the whole pattern has matched,** wherever in it the `when` is, and several are asked
   in the order written, so that one on a whole is asked after those on its parts. It is given the answer, and says whether it is known to hold. If not, the next way is tried.
7. An expression in a pattern may not have a symbol or a function whose name begins with `?`, since it could not be
   told from a hole: *only a hole may be called ?a*.
8. **A part of a pattern whose holes are all filled stands for the expression it then builds,** and matches exactly
   that. So `f(?a, ?b, ?a + ?b)` matches `f(x, 0, x)`, though `?a + ?b` by itself does not match `x`. Where it
   builds nothing, as `1/?a` with 0 for `a`, it does not match.

## Pieces

The pieces of a sum are its terms, each with its coefficient, and its constant if that is not 0. The pieces of a
product are its factors, each with its exponent, and its coefficient if that is not 1. Anything else is one piece.

**A sum pattern matches only a sum, and a product pattern only a product.** `?u + ?v` does not match `x` with
`v = 0`, nor `?u * ?v` match `x` with `v = 1`, nor `?b ^ ?n` match `x` with `n = 1`. A number in front of a hole
is the exception, and has a section of its own.

## Sharing out the pieces

The parts of a sum or product pattern take pieces in this order:

1. **Fixed parts,** with no holes or only holes already filled. Each piece of what the part builds must be there,
   exactly as it is, and there must be at least one: a part that builds 0 in a sum, or 1 in a product, matches
   nothing. A part becomes fixed as soon as its last hole is filled, so the second part of `sin(?a) + ?a` is. In a
   product it builds what it does as a factor, so `g(?a, ?a*?b)` matches `g(2*x + 2, 6*y*(x + 1))` with `3*y`.
2. **Shaped parts,** such as `sin(?a)^2`. Each takes one piece, and those that leave the least open go first, as
   the next section says.
3. **Denominators,** which are parts `?b^(-1)` of a product. See "Powers".
4. **Holes with a set,** in the order written. Each takes one piece.
5. **Other holes,** in the order written. Each but the last takes one piece; **the last takes all that remain,**
   and at least one must.

If there is no part of the fifth kind, no piece may be left over.

Pieces are tried in the order they are stored: the terms of a sum and then its constant, the coefficient of a
product and then its factors. When a choice fails or another answer is wanted, the latest choice moves on first. The
same answer is given only once.

**The order written is that in which the parts of the built sum or product first appear,** reading from left to
right, so `?v + ?u` against `x + y` gives `x` for `v` first. Of `?b + ?a + ?b`, which is `2*?b + ?a`, `?b` is
first. The holes of an answer are in the order written too.

**The number in front of a product pattern is taken out of the coefficient,** as in the next section, before the
pieces are shared out. What is left of it, if that is not 1, is a piece. The numbers of fixed parts are taken out in
the same way, those of all the parts that the shaped parts filled being multiplied first, so that their order does
not matter; and those filled by a denominator after it.

| Pattern | Against | Answers, in order |
|---|---|---|
| `?u + ?v` | `x + y + z` | `x`, `y + z`; then `y`, `x + z`; then `z`, `x + y` |
| `?r + (?n: Integer)` | `x + y + 3` | `3`, with `x + y` for `r` |
| `?u * ?v` | `2*x*y` | `2`, `x*y`; then `x`, `2*y`; then `y`, `2*x` |
| `x + ?r` | `x + y` | `y` |
| `x + ?r` | `y + z` | none |
| `x + ?r` | `3*x + y` | none: the piece is `3*x` |
| `2 * ?u * ?v` | `6*x*y` | `3`, `x*y`; then `x`, `3*y`; then `y`, `3*x` |
| `2 * sin(?a)` | `6*sin(x)` | none: nothing takes the `3` |
| `f(?a) * ?a * ?r` | `6*x*f(2)` | `2`, with `3*x` for `r` |

## Which shaped part goes first

A shaped part is in one of three groups, by what is in it, at any depth, around holes not yet filled:

1. **Exact:** neither of the following, as `sin(?a)`, `f(x + ?a)`, `?b^?n` and `?a*?b` once `a` is filled.
2. **Divided:** somewhere a hole by itself has a number other than 1 in front, or is to a literal power other than 1, or
   both, as `f(-?a)`, `?a^2` and `3*?a^2`. There is one value at most, and there may be none.
3. **Loose:** somewhere a sum or a product has two or more parts with unfilled holes, as `2*?a*?b` and `f(?a + ?b)`; or
   a product of two or more factors has an unfilled hole, and a number other than 1 in front, as `3*x*?a`, and as
   `2*?a*?b` still is once `a` is filled. A part that is also divided is loose.

**The next shaped part is the first written of the lowest group there is.** The groups are found afresh after each
part, since a hole it filled is no longer open; and a part whose last hole was filled is fixed, and is taken before any
other shaped part.

So `?a^2 + 2*?a*?b + ?b^2` matches `x^2 + x*y + 1/4*y^2`, with `x` and `1/2*y`, and then the other way round: both
squares go before `2*?a*?b`, which then only has to be there. Matched with `b` unknown it would fail, since `2` does
not divide `1`.

**Writing shaped parts in another order mostly changes only the order of the answers, but it can change which there
are.** Within a group the first written still goes first, and it may fail, or take a hole for something else, where
another would have settled it: `f(x*?a) + g(?a)` does not match `f(x^2) + g(x)`, since a factor `x` is not in `x^2`,
and `g(?a) + f(x*?a)` does. For bare holes it always matters, since the last one takes all that remains: `?u + ?v` and
`?v + ?u` give different answers.

## Numbers in front of a hole

`k * ?a`, with `k` a number, matches a piece or a whole expression with coefficient `c` when `c / k` is positive,
and is a whole number unless `k` is 1 or -1. For a sum, every coefficient must divide in this way, except that only
the first need be positive. The constant counts as the last coefficient, and one of 0, of a term or the constant, is
not the first: `-?a` matches `0*x^(-1) - 3` with `0*x^(-1) + 3`.

A number is its own coefficient, so `2 * ?a` matches `6` with `3`, and `?a - ?b` matches `x - 3`. With 1 for `k`
there is nothing to take out: a hole takes a piece of any sign. Only `0` has a 0 to take out, which leaves 1.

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
| `2 * ?a` | `-6*x` | no match |
| `2 * ?a` | `6*x - 4` | `3*x - 2` |
| `2 * ?a` | `6*x - 3` | no match |
| `1/2 * ?a` | `x` | `2*x` |

Without this, `sin(2 * ?a)` would match `sin(x)` with half of `x`, and its rule would never stop.

## Powers

1. `?b ^ ?n` matches one factor with coefficient 1 and an exponent other than 1. So does any power whose base is not
   a hole or whose exponent is not a literal integer: base matches base, and exponent matches exponent. `sin(?a)^2`
   does not match `sin(x)^4`.
2. `?a ^ k`, with `k` a literal integer other than 1, matches when every exponent divided by `k` is a positive whole
   number and the coefficient is an exact `k`th power: `?a^2` matches `x^4` with `x^2`, and `4*x^2*y^2` with
   `2*x*y`. It does not match `x^3`, `x^(-2)` or `2*x^2`. Of two roots of the coefficient the positive one is
   taken. A number is no product, so `?a^2` does not match `4`.
3. `k * ?a^n` is matched in the same way, the number in front being taken out first: `?a^2 - ?b^2` matches
   `x^2 - 4*y^2` with `x` and `2*y`.
4. As one of several parts of a product, `?a ^ k` takes one factor and no number: `?a^2 * ?r` against `4*x^2*y` gives
   `x` and `4*y`.
5. `?a / ?b` is `?a * ?b^(-1)`. Its denominator takes every factor with a negative literal exponent, and the
   coefficient's denominator: `3/2*x*y^(-1)` gives `3*x` and `2*y`. With neither there is no match.
6. So it is for every part `?b^(-1)` of a product with other parts. Of several, in the order written, each but the
   last takes one piece of the denominator, the coefficient's first, and the last takes all that remain:
   `?a / (?b * ?c)` against `1/2*x*y^(-1)` gives `x`, `2`, `y`, and then `x`, `y`, `2`. A set is asked of what is taken.

## Whole and part

| Used in | The pattern must account for |
|---|---|
| `match`, and the cases of a `def` | all of the expression |
| a rule set | some of the pieces of a sum or product; the rest are kept |

In a rule set, `sin(?a)^2 + cos(?a)^2 => 1` turns `sin(x)^2 + cos(x)^2 + y` into `y + 1`. A pattern whose last hole
takes all that remain leaves nothing over.

- Only a sum pattern matches part of a sum, and only a product pattern part of a product. Any other pattern, and a
  number times a hole, must account for all of the expression.
- What is left of the coefficient is a piece like any other: `2*sin(?a)*cos(?a)` in `6*sin(x)*cos(x)` leaves `3`.
- A power by itself is a product of one part, and takes one factor: `?a^2` in `x^2*y^4` gives `x`, leaving `y^4`,
  and then `y^2`, leaving `x^2`. `?a^(-1)` takes the whole denominator.

**The pieces of a sum may all carry the same multiple.** `3*sin(x)^2 + 3*cos(x)^2` becomes `3`. With `5` and `3` in
front there is no match, and neither is there with a symbol in front; `factor` first. When all of an expression is to be
accounted for there is no multiple.

- To match with the multiple `m` is to match the pattern `m*p`. So the numbers in front of holes are multiplied
  too: `x + ?r` in `3*x + 6*y` gives `2*y`, times 3, and in `3*x + 5*y` nothing.
- **A fixed part says what the multiple is,** and there is only that one. Otherwise the first shaped part to be matched does: it is tried
  on every piece with no multiple, and then on every piece with the number, other than 1, that the piece has over
  its own. The multiple may be negative or a fraction. A part with 0 in front says nothing, and leaves it to the next, which is a fixed one if that
  filled its holes: `f(?a) - f(?a) + ?a + ?r` in `0*f(2*x) + 6*x + 3*y` gives `2*x` and `y`, times 3. Where all the parts
  are holes there is none, since a hole takes the number itself.

A rule applies at the top of an expression. Looking inside is the work of a strategy.

## Limits

A match that tries more than a set number of ways is refused: *too many ways to match*. It never answers "no" when
it has only given up.

One way is one piece tried for one part. They are counted afresh for each answer, so that a match with very many answers
can give them all. Asked again after this refusal, or after one for want of memory, a match goes on from where it was.

## What is left out

- A hole that is not the last takes one piece, never several: `?u + ?v` against four terms gives four answers, not
  the fourteen there are.
- Nothing is supplied that is not there: no `+ 0`, `* 1` or `^ 1`.
- Numbers are not split: `?u * ?v` does not match `6`, nor `?u + ?v` match `5`.
- The number in front of a product pattern is taken out by itself, and has to divide. It is not first put together with
  the number of a denominator, or of a hole filled before: `2 * ?a / ?b` does not match `2/3*x*y^(-1)`, nor
  `g(?a, 2 * ?a * ?b)` match `g(1/2*y, x*y)`.
- No identity is used to find a match: `sin(?a)^2` does not match `1 - cos(x)^2`.
- What would not give back what was matched is no answer. `x^(-2)` is the only root there could be of
  `(x^(-1))^(-2)`, but `(x^(-2))^(-1)` is another expression, so `?a^(-1)` does not match it, and a denominator
  leaves such a factor where it is.
- Fixed parts are not added together: `f(?a) + ?a + 3` does not match `f(2) + 5`.
