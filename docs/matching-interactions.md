# Matching: features against each other

Every feature of [`matching.md`](matching.md) laid against every other, and against the rules of
[`expressions.md`](expressions.md) that build patterns and answers. The answers were worked out by hand from those
two documents. Each pair has a case here or a reason it cannot interact; the index at the end lists them all.

`W` is a match of the whole, `P` a match of a part. An answer is its holes in order, then `rest` for what is left
over and `times` for the multiple, where there are any. Answers are parted by `|` and are complete and in order.

Symbols: `x y z w` are `Real`, `p q` `Positive`, `m` `Negative`, `t` `NonZero`, `i j` `Integer`, `k`
`PositiveInteger`. The tests write `b c` for `p q`, `d` for `m` and `a` for `t`.

The tests are named `match pairs` and the rows they have, and many add the nearest case that must not match. Rows A are
in `match_pairs_holes_tests.sysl`, B in `match_pairs_conditions_tests.sysl`, C in `match_pairs_building_tests.sysl`, D
in `match_pairs_parts_tests.sysl`, E and T in `match_pairs_triples_tests.sysl`, F in `match_pairs_order_tests.sysl`, and
Q in `pairs_equal_more_tests.sysl`, named `equal factors`. `match_pairs_support.sysl` has what E1 to E3 ask of every row, and
`match_pairs_generated_tests.sysl` the generated cases.

## The features

| No. | Feature |
|---|---|
| 1 | a hole |
| 2 | a hole with a set |
| 3 | an exact number or symbol |
| 4 | a call |
| 5 | a function hole, `?f(p)` |
| 6 | a hole used twice, and a part whose holes are all filled |
| 7 | a condition |
| 8 | built by the rules of expressions, and refused if that loses a hole |
| 9 | a sum pattern matches only a sum, a product pattern only a product |
| 10 | fixed parts |
| 11 | shaped parts |
| 12 | denominators |
| 13 | other holes, the last taking all that remain |
| 14 | a number in front |
| 15 | a power matched base to base and exponent to exponent |
| 16 | a hole to a literal integer power |
| 17 | matching a part |
| 18 | a common multiple |
| 19 | the order of answers, and each only once |
| 20 | the limit |
| 21 | what is left out |
| 22 | filling a pattern, and replacing |
| 23 | going on after a refusal or a collection, and matches side by side |
| 24 | names beginning with `?` |
| 25 | which shaped part goes first |

## A. Holes, sets, calls and repeats

| Row | Pairs | | Pattern | Against | Answers |
|---|---|---|---|---|---|
| A1 | 1-1 1-4 1-19 | W | `f(?b, ?a)` | `f(x, 3*y)` | `b = x, a = 3*y` |
| A2 | 1-2 2-13 2-19 | W | `?a * (?n: Integer)` | `6*i*x` | `a = i*x, n = 6` \| `a = 6*x, n = i` |
| A3 | 1-3 3-9 3-10 3-13 | W | `3 + ?r` | `x + y + 3` | `r = x + y` |
| | | W | | `x + y + 5`; `3` | none; none |
| A4 | 3-4 4-4 | W | `f(?a, x, 3)` | `f(y, x, 3)` | `a = y` |
| | | W | | `f(x, y, 3)`; `f(y, x)`; `f(y, x, 4)`; `g(y, x, 3)` | none of them |
| A5 | 1-5 4-5 5-9 | W | `?f(?a)` | `g(x + y)` | `f = g, a = x + y` |
| | | W | | `g(x, y)`; `3*g(x)`; `g(x)^2`; `x` | none of them |
| A6 | 1-6 4-6 | W | `g(?a, ?b, ?a)` | `g(x + 1, y, x + 1)` | `a = x + 1, b = y` |
| | | W | | `g(x, y, y)`; `x` in `Real` and in `Positive` | none; none |
| A7 | 2-2 2-6 2-10 | W | `(?a: Integer) + f(?a: Positive)` | `f(3) + 3`; `k + f(k)` | `a = 3`; `a = k` |
| | | W | | `f(-3) - 3`; `p + f(p)`; `i + f(i)` | none of them |
| A8 | 2-5 2-4 2-11 5-11 5-13 | W | `?f(?a: Integer) + ?r` | `g(x) + h(i) + h(3)` | `f = h, a = i, r = g(x) + h(3)` \| `f = h, a = 3, r = g(x) + h(i)` |
| A9 | 2-7 7-13 | W | `(?a: Integer) + ?b when b is Positive` | `i + k + 3` | `a = i, b = k + 3` |
| A10 | 2-8 2-16 2-14 | W | `(?a: Positive) * ?a` | `4*p^2` | `a = 2*p` |
| | | W | | `x^2` | none |
| | | W | `(?a: Integer) - ?a` | | refused: *the pattern does not depend on ?a* |
| A11 | 2-14 | W | `2 * (?a: Integer)` | `6*i`; `6*i + 4` | `a = 3*i`; `a = 3*i + 2` |
| | | W | | `i`; `6*x` | none; none |
| | | W | `2 * (?a: Negative)` | `6*m`; `-6*p` | `a = 3*m`; none |
| A12 | 2-15 | W | `?b ^ (?n: Integer)` | `x^3`; `x^i`; `x^(1/2)` | `b = x, n = 3`; `b = x, n = i`; none |
| | | W | `(?b: Positive) ^ ?n` | `p^x`; `x^3` | `b = p, n = x`; none |
| A13 | 2-16 | W | `(?a: Positive)^2 * ?r` | `p^4*x^2*y` | `a = p^2, r = x^2*y` |
| A14 | 2-12 | W | `?a / (?b: Integer)` | `3/2*x`; `3/2*x*i^(-1)`; `3/2*x*y^(-1)` | `a = 3*x, b = 2`; `a = 3*x, b = 2*i`; none |
| | | W | `?a / (?b * (?c: Integer))` | `1/2*x*y^(-1)` | `a = x, b = y, c = 2` |
| A15 | 2-17 2-19 | P | `(?n: Integer) + (?m: Integer)` | `i + x + 3` | `n = i, m = 3, rest x` \| `n = 3, m = i, rest x` |
| | | W | | the same | none |
| A16 | 2-18 | P | `(?n: Integer) + sin(?a)` | `y + 1/2*sin(x) + 3/2` | `n = 3, a = x, rest y, times 1/2` |
| | | P | | `2*sin(x) + 1` | none: 1 is no whole number of 2s |
| A17 | 2-9 2-21 | W | `(?a: Integer) + ?b`; `(?a: Integer) * ?b` | `i`; `6` | none; none |
| A18 | 5-5 5-6 5-17 5-19 | P | `?f(?a) + ?f(?b)` | `g(x) + h(y) + h(z)` | `f = h, a = y, b = z, rest g(x)` \| `f = h, a = z, b = y, rest g(x)` |
| A19 | 5-24 6-24 | | `?f(?f)`; `?f(?a) + ?f` | | refused: *?f stands for a function and for a value* |
| A20 | 5-10 6-10 6-17 | P | `?f(?a) + ?a` | `x + y + g(y)` | `f = g, a = y, rest x` |
| A21 | 5-8 5-14 | W | `?f(?a) + ?f(?a)` | `2*g(x)`; `g(x)`; `6*g(x)` | `f = g, a = x`; none; none |
| | | P | | `6*g(x)` | `f = g, a = x, rest 3` |
| A22 | 5-15 5-16 | W | `?f(?a)^2` | `g(x)^2`; `g(x)^4` | `f = g, a = x`; none |
| | | W | `?f(?a)^?n` | `g(x)^4`; `g(x)` | `f = g, a = x, n = 4`; none |
| A23 | 5-12 | W | `?a / ?f(?b)` | `3*x*g(y)^(-1)`; `1/2*x*y^(-1)` | `a = 3*x, f = g, b = y`; none |
| A24 | 6-8 4-8 | W | `f(?a, ?b, ?a + ?b)` | `f(x, 0, x)`; `f(x, -x, 0)`; `f(x, y, x - y)` | `a = x, b = 0`; `a = x, b = -x`; none |
| | | W | `f(?a, 1/?a)` | `f(2, 1/2)`; `f(x, x^(-1))`; `f(0, x)` | `a = 2`; `a = x`; none, not refused |
| | | W | `f(?a, ?b, ?a^?b)` | `f(2, 3, 8)`; `f(x, 1, x)`; `f(2, 2^26 + 1, x)` | `a = 2, b = 3`; `a = x, b = 1`; none, not refused |
| | | W | `f(?a, 1/?a - 1/?a)` | `f(t, 0)`; `f(x^2, 0*x^(-1))`; `f(x, 0)` | `a = t`; `a = x^2`; none |
| A25 | 6-9 6-10 6-21 | W | `g(?a, ?a + ?b)` | `g(x, x + y)`; `g(x + y, x + y + z)`; `g(5, x + 5)` | `b = y`; `b = z`; `b = x`, with `a` first |
| | | W | | `g(x, x)`; `g(0, x + y)`; `g(x + y, x + y)`; `g(2, 5)`; `g(2, x + 5)` | none of them |
| A26 | 6-14 6-13 | W | `g(?a, ?a * ?b)` | `g(3, 6*x)`; `g(2*x, 6*x*y)`; `g(x*y, 5*x*y*z)`; `g(-1, -x*y)` | `b = 2*x`; `b = 3*y`; `b = 5*z`; `b = x*y` |
| | | W | | `g(1, x*y)`; `g(-1, x*y)`; `g(4, 6*x)`; `g(3, 6)`; `g(x*y, x*y)` | none of them |
| A27 | 6-11 6-6 | W | `f(?a) + g(?a) + ?a` | `x + f(x) + g(x)`; `x + f(x) + g(y)` | `a = x`; none |
| A28 | 6-16 | W | `?a^2 + ?a` | `x^4 + x^2`; `4*x^2 + 2*x`; `4*x^2 - 2*x` | `a = x^2`; `a = 2*x`; none: the positive root is taken |
| A29 | 6-15 | W | `?b^?n * ?n` | `3*x^3`; `3*x^2`; `6*x^3` | `b = x, n = 3`; none; none |
| | | P | | `2*x^3*y^2` | `b = y, n = 2, rest x^3` |
| A30 | 6-12 8-12 | W | `?a / ?a` | `x*x^(-1)`; `x^2*x^(-2)`; `x*y^(-1)`; `2*x*x^(-1)` | `a = x`; `a = x^2`; none; none |
| | | P | | `2*x*x^(-1)` | `a = x, rest 2` |
| A31 | 6-13 6-19 | W | `?a + ?b + f(?b)` | `x + y + z + f(y)` | `a = x + z, b = y` |

## B. Conditions

| Row | Pairs | | Pattern | Against | Answers |
|---|---|---|---|---|---|
| B1 | 1-7 7-19 | W | `?u * ?v when u is Integer` | `2*i*x` | `u = 2, v = i*x` \| `u = i, v = 2*x` |
| B2 | 7-7 | W | `f(?a when a is Integer) + ?b when b is Positive` | `p + f(x)`; `x + f(i)`; `p + f(i)` | none; none; `a = i, b = p` |
| B3 | 4-7 6-7 | W | `g(?a when b is Positive, ?b)` | `g(x, p)`; `g(p, x)` | `a = x, b = p`; none |
| B4 | 7-11 | W | `f(?a * ?b) + ?r when b is Integer` | `z + f(i*j*x) + f(2*x)` | `a = x, b = i*j, r = z + f(2*x)` \| `a = x, b = 2, r = z + f(i*j*x)` |
| B5 | 7-17 7-16 | P | `?a^2 when a is Positive` | `p^2*x^2*q^4` | `a = p, rest q^4*x^2` \| `a = q^2, rest p^2*x^2` |
| B6 | 7-18 | P | `sin(?a) + cos(?a) when a is Integer` | `2*sin(x) + 2*cos(x) + 3*sin(i) + 3*cos(i)` | `a = i, rest 2*cos(x) + 2*sin(x), times 3` |
| B7 | 7-12 | W | `?a / ?b when b is Integer` | `3/2*x*y^(-1)`; `3/2*x` | none; `a = 3*x, b = 2` |
| B8 | 7-14 | W | `2*?a when a is Integer` | `6*i`; `3*i`; `6*x` | `a = 3*i`; none; none |
| B9 | 7-15 5-7 | W | `?f(?a)^?n when n is Positive` | `g(x)^3`; `g(x)^(-3)` | `f = g, a = x, n = 3`; none |
| B10 | 7-10 3-7 | W | `x + ?r when r is Integer` | `x + i`; `x + y` | `r = i`; none |
| B11 | 7-8 | W | `sin(?a when a is Integer) - sin(?a) + ?a` | `i`; `x` | `a = i`; none: the condition is still asked |
| | | | `?a - ?a when a is Integer` | | refused: *the pattern does not depend on ?a* |
| B12 | 7-9 7-21 | W | `?u + ?v when v is 0` | `x` | none, and the condition is never asked |
| B13 | 7-20 | W | `?u + ?v`, nothing accepted | many terms, a small limit | refused, not "no": a rejected way is not an answer |
| B14 | 7-22 | | `?a^2 when a is Integer` filled with `i` | | `i^2` |
| B15 | 7-23 | W | a condition that collects | as B1 | as B1 |

## C. Patterns built by the rules of expressions

| Row | Rule | | Pattern | Against | Answers |
|---|---|---|---|---|---|
| C1 | Sums 1, Products 2; 8-13 8-14 | W | `2*(?a + ?b)` | `2*x + 6*y + 4` | `a = x, b = 3*y + 2` \| `a = 3*y, b = x + 2` \| `a = 2, b = x + 3*y` |
| | | W | | `2*x + 3*y` | none |
| C2 | Sums 2; 8-10 3-14 | W | `?a + 3 + ?a + ?b + 4` | `6*x + 4*y + 7` | `a = 3*x, b = 4*y` \| `a = 2*y, b = 6*x` |
| | | W | | `6*x + 4*y + 4` | none |
| C3 | Sums 3, Undefined parts; 8-16 | W | `1/?a - 1/?a` | `0*x^(-1)`; `0*x^(-1)*y^(-1)`; `x^(-1)`; `0` | `a = x`; `a = x*y`; none; none |
| | | W | `?r + 1/x - 1/x` | `y + 0*x^(-1)`; `y + x^(-1)` | `r = y`; none |
| C4 | Sums 3 and 4; 1-8 8-8 | | `?b - ?b + ?a - ?a`; `?a + ?b - ?a` | | refused, naming `?b`; refused, naming `?a` |
| | | W | `?a - ?a + ?a` | `x + y` | `a = x + y` |
| C5 | Products 3, Powers 1, Powers 3 | | `0*?a`; `0*?a*x^(-1)`; `?a^0`; `1^?a` | | each refused, naming `?a` |
| C6 | Products 4; 8-11 | W | `(?a + 1) * (?a + 1)` | `(x + 1)^2`; `y*(x + 1)` | `a = x`; none |
| | | W | `?a^2 * ?a^(-1)` | `x^2*x^(-1)`; `x^4*x^(-2)`; `x^2*y^(-1)`; `x` | `a = x`; `a = x^2`; none; none |
| C7 | Products 4, equal factors; 8-15 15-21 | W | `?a^?n * ?a^?n` | `(y^z)^2`; `y^z`; `x^(2*i)`; `(y^z)^3` | `a = y, n = z`; none; none; none |
| | | W | `2^?a * 2^?a` | `2^(6*x)`; `2^x` | `a = 3*x`; none |
| C8 | Products 5 | W | `(2*?a + 2)^2` | `(2*x + 2)^2`; `(6*x + 2)^2`; `(6*x + 3)^2` | `a = x`; `a = 3*x`; none |
| | | W | `(-?a - ?b)^2` | `(x - y)^2` | `a = x, b = -y` \| `a = -y, b = x` |
| | | W | `(2*?a + 2) * ?b` | `6*y*(x + 1)` | `a = x, b = 3*y` |
| C9 | Products 5, in an answer | W | `?u * ?v` | `2*y*(x + 1)` | `u = 2, v = y*(x + 1)` \| `u = y, v = 2*x + 2` \| `u = x + 1, v = 2*y` |
| C10 | Products 3, in an answer | W | `?u * ?v` | `0*x^(-1)*y^(-1)` | `u = 0, v = x^(-1)*y^(-1)` \| `u = x^(-1), v = 0*y^(-1)` \| `u = y^(-1), v = 0*x^(-1)` |
| C11 | Powers 2; 3-15 | W | `0^?a` | `0^x`; `0^(1/2)`; `0` | `a = x`; `a = 1/2`; none |
| C12 | Powers 3; 10-17 | W | `2^(?a + 3)` | `2^(x + 3)`; `2^(x + 7/2)`; `2^(x + 5)` | `a = x`; `a = x + 1/2`; none |
| | | P | | `2^(x + 5)` | `a = x, rest 4` |
| C13 | Powers 4; 16-21 | W | `(?a^2)^3` | `x^12`; `x^3` | `a = x^2`; none |
| | | W | `(?a^(-1))^(-1)` | `(x^(-1))^(-1)`; `(x^(-2))^(-1)`; `x` | `a = x`; `a = x^2`; none |
| C14 | Powers 5; 14-16 | W | `(2*?a*?b)^3` | `8*x^3*y^6` | `a = x, b = y^2` \| `a = y^2, b = x` |
| | | P | | `216*x^3*y^6` | the same two, each `rest 27` |
| | | W | `(2*?a)^3` | `216*x^3*y^6` | `a = 3*x*y^2` |
| | | P | | the same | `a = x, rest 27*y^6` \| `a = y^2, rest 27*x^3` |
| C15 | Order; 8-19 13-19 | W | `?c * ?a * ?b` | `x*y*z` | `c a b` = `x y z` \| `x z y` \| `y x z` \| `y z x` \| `z x y` \| `z y x` |
| | | W | `?b + ?a + ?b` | `2*x + y` | `b = x, a = y` |
| | | W | `(?b * ?a)^2` | `x^2*y^2` | `b = x, a = y` \| `b = y, a = x` |
| C16 | Undefined parts, in an answer | W | `?u + ?v` | `x + 0*y^(-1)` | `u = x, v = 0*y^(-1)` \| `u = 0*y^(-1), v = x` |
| C17 | What is known | W | `((?a: Positive)^?n)^2` | `p^(2*x)` | none: a set is not used in building |

Printing, equality and substitution act on finished expressions and ask nothing of the matcher: an answer is printed
and compared in every row.

## D. Parts of sums and products

| Row | Pairs | | Pattern | Against | Answers |
|---|---|---|---|---|---|
| D1 | 10-10 10-21 | W | `f(?a) + ?a + x` | `x + y + f(y)`; `x + f(x)`; `2*x + f(x)` | `a = y`; none; none |
| | | W | `f(?a) * ?a * 3` | `9*f(3)`; `3*f(3)` | `a = 3`; none |
| D2 | 10-11 | W | `f(?a) * g(?b) * ?a * ?b * ?r` | `2*x*f(2/3)*g(3)` | `a = 2/3, b = 3, r = x` |
| D3 | 10-12 | W | `f(?b) * ?a / ?b` | `x*y^(-1)*f(y)`; `4/3*x*f(3)` | `b = y, a = x`; `b = 3, a = 4*x` |
| | | W | | `4/5*x*f(3)`; `x*y^(-1)*f(0)` | none; none |
| D4 | 10-13 10-14 | W | `2*x*?r`; `-x*?r` | `6*x*y`; `-3*x*y` | `r = 3*y`; `r = 3*y` |
| | | W | | `3*x*y`; `3*x*y` | none; none |
| | | W | `-x + ?r` | `-x + y`; `x + y` | `r = y`; none |
| D5 | 10-15 | W | `x^2 * ?b^?n` | `x^2*y^5`; `x^2*y`; `x^4*y^5` | `b = y, n = 5`; none; none |
| D6 | 10-16 | W | `x * ?a^2` | `x*y^4`; `x^3` | `a = y^2`; none |
| D7 | 10-17 3-17 9-17 | P | `x + 3`; `x*y`; `x`; `f(?a)` | `x + y + 3`; `6*x*y*z`; `x + y`; `y*f(x)` | `rest y`; `rest 6*z`; none; none |
| D8 | 10-18 3-18 | P | `2*x + 3` | `4*x + y + 6`; `-2*x + y - 3`; `x + y + 3/2`; `4*x + y + 7` | `rest y` with `times 2`; `-1`; `1/2`; none |
| | | P | `x + sin(?a)` | `2*x + sin(y) + 2*sin(z)` | `a = z, rest sin(y), times 2` |
| | | P | `x + 1/y - 1/y + ?r` | `3*x + 6*z + 0*y^(-1)` | `r = 2*z, times 3` |
| D9 | 11-11 11-19 | P | `f(?a) * f(?b)` | `f(x)*f(y)*f(z)` | `a b` = `x y rest f(z)` \| `x z rest f(y)` \| `y x rest f(z)` \| `y z rest f(x)` \| `z x rest f(y)` \| `z y rest f(x)` |
| | 11-21 | W | | `f(x)^2` | none: equal factors are one piece |
| D10 | 11-12 | W | `f(?a) * ?r / ?b` | `2/3*y*z^(-1)*f(x)` | `a = x, r = 2*y, b = 3*z` |
| | | W | `?a / (f(?b) * ?c)` | `x*z^(-1)*f(y)^(-1)`; `x*f(y)^(-1)` | `a = x, b = y, c = z`; none |
| D11 | 11-13 | W | `?r + f(?a)` | `f(x) + f(y)` | `r = f(y), a = x` \| `r = f(x), a = y` |
| D12 | 11-14 4-14 | W | `2*sin(?a) + ?r` | `6*sin(x) + 2*sin(y)` | `a = y, r = 6*sin(x)` |
| D13 | 11-15 11-16 4-16 4-15 | W | `?b^2 * sin(?a)^2` | `sin(x)^2*sin(y)^2` | `b = sin(y), a = x` \| `b = sin(x), a = y` |
| D14 | 12-12 12-19 | W | `?a / (?b * ?c)` | `5/6*x*y^(-1)*z^(-2)` | `a = 5*x` with `b = 6, c = y*z^2` \| `b = y, c = 6*z^2` \| `b = z^2, c = 6*y` |
| D15 | 12-13 1-12 | W | `?a * ?c / ?b` | `3*x*y*z^(-1)` | `a = 3, c = x*y, b = z` \| `a = x, c = 3*y, b = z` \| `a = y, c = 3*x, b = z` |
| | 9-12 | W | `?a / ?b` | `-y^(-1)`; `1/2*x`; `y^(-1)`; `3/2`; `x*y` | `a = -1, b = y`; `a = x, b = 2`; none; none; none |
| D16 | 12-14 | W | `2*?a / ?b` | `6*x*y^(-1)`; `x*y^(-1)` | `a = 3*x, b = y`; none |
| | | W | `?a / (2*?b)` | `x*y^(-1)`; `1/2*x*y^(-1)`; `1/6*x*y^(-1)` | `a = 2*x, b = y`; `a = x, b = y`; none |
| D17 | 12-15 | W | `?b^?n / ?c` | `x^(-1)*y^(-2)`; `x^3*y^(-2)` | `b = x, n = -1, c = y^2` \| `b = y, n = -2, c = x`; `b = x, n = 3, c = y^2` |
| D18 | 12-16 | W | `?a^2 / ?b` | `1/3*x^2*y^(-1)` | `a = x, b = 3*y` |
| | | P | `?a^2 / ?b^2` | `4/9*x^2*y^(-4)` | `a = x, b = y^2, rest 4/9` |
| D19 | 12-17 4-12 | P | `f(?a) / ?b` | `3/2*x*y^(-1)*f(z)` | `a = z, b = 2*y, rest 3*x` |
| D20 | 12-18 | P | `1/?b + ?r` | `6*x + 3*y^(-1)` | `b = 1/3*y, r = 6*x` \| `b = y, r = 2*x, times 3` |
| D21 | 12-21 | W | `?a / ?b` | `y*(x^(-1))^(-2)*z^(-1)`; `y*(x^(-1))^(-2)` | `a = y*(x^(-1))^(-2), b = z`; none |
| D22 | 13-14 1-14 | W | `?a - ?b` | `x - 2*y + 3` | `a = x, b = 2*y - 3` |
| | | W | `-?b + ?a` | `x - 2*y - 3*z` | `b = 2*y, a = x - 3*z` \| `b = 3*z, a = x - 2*y` |
| D23 | 13-15 1-15 | W | `?b^?n * ?r` | `6*x^2*y*z^3` | `b = x, n = 2, r = 6*y*z^3` \| `b = z, n = 3, r = 6*x^2*y` |
| D24 | 13-16 1-16 | W | `?a^2 * ?r` | `4*x^2*y^4` | `a = x, r = 4*y^4` \| `a = y^2, r = 4*x^2` |
| D25 | 13-17 1-17 | P | `?u * ?v` | `2*x*y` | as W, with no rest |
| D26 | 13-18 1-18 4-18 | P | `sin(?a) + ?r` | `2*sin(x) + 4*sin(y)`; `2*sin(x) + sin(y)` | `a = x, r = 2*sin(y), times 2`; `a = y, r = 2*sin(x)` |
| | | P | `?a + ?b` | `3*x + 3*y` | `a = 3*x, b = 3*y` \| `a = 3*y, b = 3*x`: holes have no multiple |
| | | W | `x + ?r` | `3*x + 6*y` | none |
| | | P | `x + ?r` | `-x + y - z`; `-x - y + z` | none; `r = y - z, times -1` |
| D27 | 14-14 | W | `2*(3*?a)`; `2*?a + 3*?b` | `12*x - 6`; `6*x + 6*y` | `a = 2*x - 1`; `a = 3*x, b = 2*y` \| `a = 3*y, b = 2*x` |
| D28 | 14-15 | W | `2*?b^?n` | `2*x^3`; `6*x^3` | `b = x, n = 3`; none |
| | | P | | `6*x^3` | `b = x, n = 3, rest 3` |
| D29 | 14-16 | W | `2*?a^2` | `8*x^2*y^4`; `6*x^2`; `8`; `-8*x^2` | `a = 2*x*y^2`; none; none; none |
| D30 | 14-17 9-14 | P | `2*?a` | `6*x + 4*y`; `6*x + 4*y + z` | `a = 3*x + 2*y`; none |
| | | P | `2*sin(?a)` | `6*y*sin(x)`; `y + 6*sin(x)` | `a = x, rest 3*y`; none |
| D31 | 14-18 | P | `2*?b + sin(?a)` | `12*y + 3*sin(x)`; `9*y + 3*sin(x)` | `b = 2*y, a = x, times 3`; none |
| D32 | 14-21 9-21 | W | `?u * ?v`; `?u + ?v`; `2*?a` | `6`; `5`; `3*x` | none of them |
| D33 | 15-15 15-19 | W | `?b^?n * ?c^?n` | `x^2*y^2`; `x^2*y^3` | `b = x, n = 2, c = y` \| `b = y, n = 2, c = x`; none |
| | | P | `?a^?n * ?a^?m` | `x^2*x^(-1)*y^5` | `a = x, n = 2, m = -1, rest y^5` \| `a = x, n = -1, m = 2, rest y^5` |
| D34 | 15-16 | W | `?a^2 * ?b^?n` | `x^4*y^6` | `a = y^3, b = x, n = 4` \| `a = x^2, b = y, n = 6` |
| D35 | 15-17 9-15 | P | `?b^?n` | `3*x^2*y*z^5` | `b = x, n = 2, rest 3*y*z^5` \| `b = z, n = 5, rest 3*x^2*y` |
| | | W | `?b^?n` | `8`; `x`; `x*y`; `2*x^3`; `x + y` | none of them |
| D36 | 15-18 | P | `?b^?n + ?r` | `3*x^2 + 6*y` | `b = x, n = 2, r = 2*y, times 3` |
| D37 | 16-16 9-16 | W | `?a^2 * ?b^3`; `?a^2 + ?b^3` | `x^6*y^6`; `27*y^3 + 4*x^2` | `a = x^3, b = y^2` \| `a = y^3, b = x^2`; `a = 2*x, b = 3*y` |
| | | W | `?a^3`; `?a^2` | `-8*x^3`; `-4*x^2`; `4` | `a = -2*x`; none; none |
| D38 | 16-17 16-19 | P | `?a^2` | `4*x^2*y^4` | `a = x, rest 4*y^4` \| `a = y^2, rest 4*x^2` |
| | | W | | the same | `a = 2*x*y^2` |
| | | P | `?a^(-1)` | `3/2*x*y^(-1)*z^(-2)` | `a = 2*y*z^2, rest 3*x` |
| D39 | 16-18 18-19 | P | `?a^2 - ?b^2` | `4*x^2 - 4*y^2` | `a = 2*x, b = 2*y` \| `a = x, b = y, times 4` \| `a = y, b = x, times -4` |
| D40 | 11-17 11-18 17-18 17-19 | P | `sin(?a) + cos(?b)` | `cos(w) + 2*cos(y) + 2*sin(x) + sin(z)` | `a = z, b = w, rest 2*cos(y) + 2*sin(x)` \| `a = x, b = y, rest cos(w) + sin(z), times 2` |
| D41 | 9-9 | W | `?a*?b + ?c` | `x*y + z`; `x*y`; `x + z` | `a = x, b = y, c = z` \| `a = y, b = x, c = z`; none; none |
| D42 | 9-10 9-11 9-13 4-9 4-10 4-11 4-13 | W | `f(x) + ?r`; `f(?a) * ?r` | `f(x)`; `y + f(x)` | none; none |
| D43 | 17-21 18-21 | P | `?a + ?b`; `sin(?a)^2 + cos(?a)^2` | `x`; `y*sin(x)^2 + y*cos(x)^2`; `5*sin(x)^2 + 3*cos(x)^2` | none of them |
| D44 | 4-17 4-19 | P | `f(?a + ?b)` | `f(x + y + z)`; `2*f(x + y)` | three, as `?u + ?v`; none: a call must account for all |

## E. Limits, resuming, filling and replacing

| Row | Pairs | What is checked |
|---|---|---|
| E1 | 20 with 1 to 19 and 21, 23 with 1 to 19 and 21, 20-23 23-23 | every row of A to D again, with a limit so small that it is refused again and again and is asked to go on, with a collection before each answer, and side by side with another match: the same answers in the same order |
| E2 | 20-20 20-21 | a match refused for want of ways is never answered with "no" |
| E3 | 22 with 1 to 19 and 21 | every answer of every row, filled, times its multiple, with what is left over, builds what was matched, and its structure passes the checks |
| E4 | 22-17 22-18 22-22 | replacing with another expression: `sin(?a)^2 + cos(?a)^2` by `1` in `y + 3*sin(x)^2 + 3*cos(x)^2` is `y + 3`; `?a^2` by `f(?a)` in `4*x^2*y` is `4*y*f(x)` |
| E5 | 22-20 22-23 | an answer is filled while its match is still going on, and after a refusal |
| E6 | 24-3 24-4 24-5 | a symbol `?a` or a call of `?f` inside an expression in a pattern is refused: *only a hole may be called ?a* |

## F. Which shaped part goes first

Feature 25, "Which shaped part goes first", against every other. The rows are in `match_pairs_order_tests.sysl`, and every
row but F20, F22 and F23 is asked as E1 to E3 say. Where several orders of a pattern are named, each gives the same.

| Row | Pairs | | Pattern | Against | Answers |
|---|---|---|---|---|---|
| F1 | 25-1 25-13 | W | `?a * w(?a + ?b)`, both orders | `y*w(x + y + z)`; `(x + y)*w(x + y + z)` | `a = y, b = x + z`; none |
| | | W | the same with `g(?a)` | `(x + y)*w(x + y + z)*g(x + y)` | `a = x + y, b = z` |
| | | W | `?u + f(-?a) + g(?a)` | `f(x) + g(-x) + y + 2*z` | `u = y + 2*z, a = -x` |
| F2 | 25-2 | W | `(?n: Integer) + h(3*x*?n) + ?r` | `i + j + h(3*j*x)` | `n = j, r = i` |
| | | W | `g(-?a) + f(?a)`, `Positive` at either `?a`, both orders | `g(m) + f(-m)`; `g(x) + f(-x)` | `a = -m`; none |
| | | W | `h(-z*?a) + f(?a: Integer) + ?r`, both orders | `f(p) + f(i) + h(-i*z) + y` | `a = i, r = y + f(p)` |
| F3 | 25-3 25-10 | P | `x + 3*y*?b + g(?b)`, three orders | `2*x + 3*y*z + 2*g(1/2*z) + w` | `b = 1/2*z, rest w, times 2` |
| | | W | `g(-?b)*?b*f(?a)*?a*?r`, both orders | `12*x*f(2)*g(-3)`; `10*x*f(2)*g(-3)` | `b = 3, a = 2, r = 2*x`; none |
| F4 | 25-4 25-6 | W | `f(-?a, ?a)`; `f(?a, -?a)` | `f(x, -x)`; `f(-x, x)` | none: arguments go from left to right; `a = -x` |
| F5 | 25-5 | W | `?f(-?a) + g(?f(x)) + h(?a)`, both orders | `k(y) + g(k(x)) + h(-y)` | `f = k, a = -y` |
| | | W | `g(-?b) + ?f(?a)` | `g(-x) + g(-y)` | `b = y, f = g, a = -x` \| `b = x, f = g, a = -y` |
| F6 | 25-6 25-14 | W | `f(?a) + g(-?a) + h(-z*?a)`, six orders | `f(-x) + g(x) + h(x*z)`; with 1/2; with 0 | `a = -x`; `1/2`; `0` |
| F7 | 25-7 | W | `(f(-?a) when A) + (g(?b) when B) + ?r` | `f(-x) + f(-y) + g(p) + g(z)` | `a = x, b = p` \| `a = y, b = p`: `g` goes first |
| | | W | `2*?a*?b + ?a^2 + ?b^2 when a is Positive`, two orders | `x^2 + 6*p*x + 9*p^2` | `a = 3*p, b = x` |
| F8 | 25-8 25-9 25-21 | W | `3*x*?a + f(?a)`, both orders; `3*x*?a + ?r` | `3*x + f(1)` | `a = 1`; none |
| | | W | `?a^2 + g(?a)`, both orders; `?a^2 + ?r` | `4 + g(-2)` | `a = -2`; none |
| | | W | `f(?a) + g(?b) + w(?a + ?b)`; with `w` before `g` | `w(2*x) + f(x) + g(x)` | `a = x, b = x`; none: with `a` filled `w` is exact too |
| F11 | 25-11 25-25 | W | `k(f(?a) + g(-?a)) + h(-?a)`, both orders | `k(f(-x) + g(x)) + h(x)`; with `-x` for `x` | none: `k` is loose; `a = x` |
| | | W | `k(f(?a), g(-?a)) + h(-?a)`; the other order | `k(f(-x), g(x)) + h(x)` | `a = -x`; none |
| F12 | 25-12 | P | `w(?b*?c) / ?b`, both orders | `w(x*y*z)*y^(-1)*z^(-1)` | `b = y, c = x*z, rest z^(-1)` \| `b = z, c = x*y, rest y^(-1)` |
| | | W | the same with `g(-?b)` | the same with `g(-y*z)` | `b = y*z, c = x` |
| | | W | `1/?a + f(?a) + ?r`, both orders | `x^(-1) + y^(-1) + f(y)` | `a = y, r = x^(-1)` |
| F14 | 25-14 25-17 25-18 | P | `g(-?a) + x*?a`, both orders | `3*x*y + 3*g(-y) + z` | `a = y, rest z, times 3` |
| | | P | `2*?a*?b + ?a^2 + ?b^2`; with `?b^2` before `?a^2` | `3*x^2 + 18*x*y + 27*y^2 + z` | `a = x, b = 3*y, rest z, times 3`; `a = 3*y, b = x`, the same |
| | | P | the same | `x^2 + 6*x*y + 9*y^2 + 4*z^2` | `a = x, b = 3*y, rest 4*z^2` \| `a = 3*y, b = x, rest 4*z^2` |
| F15 | 25-15 | W | `x^(2*?n) * (y + ?n)`, both orders | `x^(-2*z)*(y - z)`; `x^z*(y + 1/2*z)` | `n = -z`; none: that is `1/2*x^z*(2*y + z)` |
| | | W | `(?a + ?b^2)^?n * g(-?n)`, both orders | `(x^2 + y)^3*g(-3)` | `a = y, b = x, n = 3` |
| F16 | 25-16 | W | `?a^2 * w(-z*?a)`, both orders; `?b^?n * g(-?n)` | `x^4*w(-x^2*z)`; `x^4*g(-4)` | `a = x^2`; `b = x, n = 4` |
| F19 | 25-19 | W | `?a^2 * g(?a)`, both orders | `(y^z)^2*g(y^z)` | `a = y^z` |
| | | W | `x^?a * x^(-?a)`, both orders | `x^y*x^(-y)` | `a = -y` \| `a = y` |
| F20 | 25-20 | W | `2*?a*?b + ?a^2 + ?b^2`, three orders | `x^2 + 6*x*y + 9*y^2`, with 3 ways and with 2 | both answers; refused, and then the first |
| F22 | 25-22 | P | the same, replaced by `(?a + ?b)^2` | `5*x^2 + 5*x*y + 5/4*y^2 + z - 7` | `5*(x + 1/2*y)^2 + z - 7` |
| F23 | 25-20 25-23 | W | 2000 parts `f(2*?h0*?h1)`, `f(2*?h1*?h2)`, ..., and `g(-?h0)` | the same of symbols, the last first | refused, and then every value |
| FT | 2 7 14 17 18 25 | P | `h(4*x*?a) + g(-?a) + f(?a: Negative) + ?b when b is Integer`, two orders | `2*h(-12*p*x) + 2*g(3*p) + 2*f(-3*p) + 4*i` | `a = -3*p, b = 2*i, times 2` |

There is nothing to interact with **24**, a name refused before there is a pattern; nor with **9** beyond F8, since the kind
of a part is asked when its turn has come.

## Three rules at once

| Row | | Pattern | Against | Answers |
|---|---|---|---|---|
| T1 | P | `f(?a) + ?a` | `3*x + y + 3*f(x)`; `3*f(2) + y + 6`; `3*f(2) + y + 7` | `a = x, rest y, times 3`; `a = 2, rest y, times 3`; none |
| T2 | P | `f(?a) + ?a` | `2*x + 2*y + z + 2*f(x + y)` | `a = x + y, rest z, times 2` |
| T3 | P | `f(?a) + ?a` | `y + 3*f(0)` | none: the part builds 0 |
| T4 | W | `2*f(?b)*?a / ?b` | `4*x*y^(-1)*f(y)` | `b = y, a = 2*x` |
| | P | `2*f(?b) / ?b` | `6*x*y^(-1)*f(y)` | `b = y, rest 3*x` |
| T5 | W | `f(?a + ?b) + g(?b) when a is Integer` | `f(i + x + y) + g(x + y)`; `f(i + j + x) + g(j + x)`; `f(x + y) + g(y)` | `a = i, b = x + y`; `a = i, b = j + x`; none |
| T6 | P | `f(?u * ?v) + ?u when v is Positive` | `2*p + 2*x + 2*f(p*x) + y` | `u = x, v = p, rest 2*p + y, times 2` |
| T7 | P | `sin(?a)^2 + cos(?a)^2` | `y - 1/2*sin(x)^2 - 1/2*cos(x)^2 + 7` | `a = x, rest y + 7, times -1/2` |
| T8 | W | `?a^2 + 2*?a*?b + ?b^2` | `4*x^2 + 12*x*y + 9*y^2` | `a = 2*x, b = 3*y` \| `a = 3*y, b = 2*x` |
| | W | | `4*x^2 + 11*x*y + 9*y^2`; `4*x^2 - 12*x*y + 9*y^2` | none; none |
| T9 | P | `x + ?a^2 + ?r` | `3*x + 12*y^2 + 6*z` | `a = 2*y, r = 2*z, times 3` |
| T10 | P | `?b^?n * ?n` | `6*x^3*y^2` | `b = x, n = 3, rest 2*y^2` \| `b = y, n = 2, rest 3*x^3` |
| T11 | P | `1/(?a*?c) - 1/(?a*?c) + sin(?b) + cos(?b)` | `0*x^(-1)*y^(-1) + 3*sin(z) + 3*cos(z) + sin(w) + cos(w)` | `b = w, rest 3*cos(z) + 3*sin(z)` with `a = x, c = y` \| `a = y, c = x`; then the same with `b = z, rest cos(w) + sin(w), times 3` |
| T12 | P | `f(?a) - f(?a) + ?a + sin(?b)` | `0*f(2*x) + 6*x + 3*sin(y) + sin(z)`; `0*f(5) + 15 + 3*sin(y) + sin(z)`; `0*f(x + y) + 3*x + 3*y + 3*sin(y) + sin(z)`; `0*f(x + y) + 3*x + 2*y + 3*sin(y)` | `a = 2*x`; `a = 5`; `a = x + y`, each with `b = y, rest sin(z), times 3`; none |
| T13 | P | `f(?a + ?c) - f(?a + ?c) + ?a + sin(?b)` | `0*f(x + 2*y) + 3*x + 4*y + 2*sin(w) + 3*sin(z)` | `a = 2*y, c = x, b = w, rest 3*x + 3*sin(z), times 2` \| `a = x, c = 2*y, b = z, rest 4*y + 2*sin(w), times 3` |
| T14 | W | `f(?n) * 2^?n * ?r` | `24*x*f(3)`; `4*x*f(y + 5/2)*2^(y + 1/2)`; `12*x*f(3)` | `n = 3, r = 3*x`; `n = y + 5/2, r = x`; none |
| T15 | W | `f(?b) * ?r / ?b` | `3*y*f(2*x + 2)*(x + 1)^(-1)` | `b = 2*x + 2, r = 6*y` |
| T16 | W | `-?a`; `2*?a` | `0*x^(-1) - 3`; `0*x^(-1) + 3` | `a = 0*x^(-1) + 3`; none |
| T17 | W | `g(?a, ?a * ?b)` | `g(2*x + 2, 6*y*(x + 1))`; `g(2*x + 2, 3*y*(x + 1))` | `a = 2*x + 2, b = 3*y`; none |

In T12 a part with 0 in front is matched before the multiple is known: the multiple has to be found from a filled part
whatever its value is. In T11 and T13 `sin(?b)` is exact and goes first, so it says the multiple. With `h(?b + ?d)` in
place of the parts with `?b`, which the same tests have too, the part with 0 in front goes first, and the multiple has to
be found afresh for each of its ways.

## Generated

Each pattern is written together with an expression that it has to match, so that what is expected comes from neither
matcher. They are in `match_pairs_generated_tests.sysl`, and `equal factors: many of a few` is in
`pairs_equal_more_tests.sysl`.

| Property | How |
|---|---|
| the Principle, whole and part | every answer, filled, times its multiple, with what is left over, by the store's own operations |
| a filling that the spec allows is found | nested sums, products, powers, calls, denominators, repeats, parts with 0 in front; once and no more |
| no answer twice | every answer against every other |
| one at a time, with collections, or side by side | every case is matched again a way at a time, collecting, and beside a second match |
| names of holes | changed to others that are in no such order: the same answers, in the same order |
| names of symbols and functions | changed to others in the same order: the same answers, with those names |
| equal factors | four to eleven powers of three bases, counted by hand, in eight other orders and groupings |

## Which cannot interact

- **24 with 1, 2, 7 to 23.** Such a name is refused while the pattern is made, before there is anything to match or
  fill. What it does meet is in E6, A19.
- **8 with 9, 17, 18, 20 to 23.** Building is over before matching starts, and the matcher is given only the built
  pattern. 8-9 is that the kind asked about is that of the built pattern: C1 is a sum though written as a product.
- **3 with 3, 2, 5, 6, 8, 11, 12, 16, 19 and 21.** An exact number or symbol is a fixed part with nothing to fill. It
  takes no set, no exponent of its own and no choice, so every pair of it is that of row 10 or a comparison by `same`.
- **9 with 18 and 19.** The kind is asked once, before any piece is tried or any multiple is found.
- **10 with 19.** A fixed part has one way at most.
- **15 with 15 in a sum, and 16 with 20,** are the shaped parts of D40 and E1.

## Index

Each line lists the pairs of a feature with itself and those after it. `—` is a reason above.

- **1**: 1 A1, 2 A2, 3 A3, 4 A1, 5 A5, 6 A6, 7 B1, 8 C4, 9 D15, 10 D4, 11 D11, 12 D15, 13 D22, 14 D22, 15 D23,
  16 D24, 17 D25, 18 D26, 19 A1, 20 E1, 21 D32, 22 E3, 23 E1, 24 —
- **2**: 2 A7, 3 —, 4 A8, 5 A8, 6 A7, 7 A9, 8 A10, 9 A17, 10 A7, 11 A8, 12 A14, 13 A2, 14 A11, 15 A12, 16 A13,
  17 A15, 18 A16, 19 A2, 20 E1, 21 A17, 22 E3, 23 E1, 24 —
- **3**: 3 —, 4 A4, 5 —, 6 —, 7 B10, 8 —, 9 A3, 10 A3, 11 —, 12 —, 13 A3, 14 C2, 15 C11, 16 —, 17 D7, 18 D8, 19 —,
  20 E1, 21 —, 22 E3, 23 E1, 24 E6
- **4**: 4 A4, 5 A5, 6 A6, 7 B3, 8 A24, 9 D42, 10 D42, 11 D42, 12 D19, 13 D42, 14 D12, 15 D13, 16 D13, 17 D44,
  18 D26, 19 D44, 20 E1, 21 D43, 22 E3, 23 E1, 24 E6
- **5**: 5 A18, 6 A18, 7 B9, 8 A21, 9 A5, 10 A20, 11 A8, 12 A23, 13 A8, 14 A21, 15 A22, 16 A22, 17 A18, 18 D40 with
  A18, 19 A18, 20 E1, 21 A22, 22 E3, 23 E1, 24 A19
- **6**: 6 A27, 7 B3, 8 A24, 9 A25, 10 A20, 11 A27, 12 A30, 13 A31, 14 A26, 15 A29, 16 A28, 17 A20, 18 T1, 19 A31,
  20 E1, 21 A25, 22 E3, 23 E1, 24 A19
- **7**: 7 B2, 8 B11, 9 B12, 10 B10, 11 B4, 12 B7, 13 A9, 14 B8, 15 B9, 16 B5, 17 B5, 18 B6, 19 B1, 20 B13, 21 B12,
  22 B14, 23 B15, 24 —
- **8**: 8 C4, 9 —, 10 C2, 11 C6, 12 A30, 13 C1, 14 C1, 15 C7, 16 C3, 17 —, 18 —, 19 C15, 20 to 24 —
- **9**: 9 D41, 10 D42, 11 D42, 12 D15, 13 D42, 14 D30, 15 D35, 16 D37, 17 D7, 18 —, 19 —, 20 E1, 21 D32, 22 E3,
  23 E1, 24 —
- **10**: 10 D1, 11 D2, 12 D3, 13 D4, 14 D4, 15 D5, 16 D6, 17 D7, 18 D8, 19 —, 20 E1, 21 D1, 22 E3, 23 E1, 24 —
- **11**: 11 D9, 12 D10, 13 D11, 14 D12, 15 D13, 16 D13, 17 D40, 18 D40, 19 D9, 20 E1, 21 D9, 22 E3, 23 E1, 24 —
- **12**: 12 D14, 13 D15, 14 D16, 15 D17, 16 D18, 17 D19, 18 D20, 19 D14, 20 E1, 21 D21, 22 E3, 23 E1, 24 —
- **13**: 13 C15, 14 D22, 15 D23, 16 D24, 17 D25, 18 D26, 19 C15, 20 E1, 21 D32, 22 E3, 23 E1, 24 —
- **14**: 14 D27, 15 D28, 16 D29, 17 D30, 18 D31, 19 D22, 20 E1, 21 D32, 22 E3, 23 E1, 24 —
- **15**: 15 D33, 16 D34, 17 D35, 18 D36, 19 D33, 20 E1, 21 C7, 22 E3, 23 E1, 24 —
- **16**: 16 D37, 17 D38, 18 D39, 19 D38, 20 E1, 21 C13, 22 E3, 23 E1, 24 —
- **17**: 17 D44 (only the top is matched in part), 18 D40, 19 D40, 20 E1, 21 D43, 22 E4, 23 E1, 24 —
- **18**: 18 D39 (one multiple for all), 19 D39, 20 E1, 21 D43, 22 E4, 23 E1, 24 —
- **19**: 19 C15, 20 E1, 21 D9, 22 E3, 23 E1, 24 —
- **20**: 20 E2, 21 E2, 22 E5, 23 E1, 24 — ; **21**: 21 D32, 22 E3, 23 E1, 24 — ; **22**: 22 E4, 23 E5, 24 — ;
  **23**: 23 E1, 24 — ; **24**: 24 E6
- **25**, with each from the first: 1 F1, 2 F2, 3 F3, 4 F4, 5 F5, 6 F6, 7 F7, 8 F8, 9 F8, 10 F3, 11 F11, 12 F12, 13 F1,
  14 F14, 15 F15, 16 F16, 17 F14, 18 F14, 19 F19, 20 F20, 21 F8, 22 F22, 23 F23, 24 —, 25 F11

## Equal factors against the other rules of expressions

`y^z` stands for a power that is a base itself: `y` is not known positive, nor `z` known to be an integer.

| Row | Rule | Operands | Result |
|---|---|---|---|
| Q1 | Known | `(y^z)^2` is known defined, real, nonnegative, nonzero, an integer | none of these; `p^z*p^z` is known positive |
| Q2 | Sums 1, 2 | `y^z*y^z`, `2*(y^z)^2 + 3`, added | `3*(y^z)^2 + 3` |
| Q3 | Sums 3 | `y^z*y^z`, `-(y^z)^2` added | `0*y^z` |
| | | the same with `y^z`; with `(y^z)^(-1)` | `y^z`; `0*y^z + (y^z)^(-1)`: a symbol's power is before "the rest" |
| Q4 | Sums 4, 5 | `y^z*y^z`, `y^z`, `-y^z`, `0` added | `(y^z)^2` |
| Q5 | Products 1 | `3*x*y^z` by `5*x*y^z` | `15*x^2*(y^z)^2`, as factors |
| Q6 | Products 2 | `3`, `y^z*y^z + 1` multiplied | `3*(y^z)^2 + 3` |
| Q7 | Products 3 | `0`, `y^z`, `y^z` multiplied; with `(y^z)^(-1)` too | `0*y^z`; `0*y^z*(y^z)^(-1)`, two factors |
| Q8 | Products 4, literal exponents | `(y^z)^2*(y^z)^5`; `(y^z)^(-2)*(y^z)^(-1)`; `(y^z)^2*(y^z)^(-1)` | `(y^z)^7`; `(y^z)^(-3)`; two factors |
| Q9 | Products 4, known integers | `(y^z)^i*(y^z)^i`; `(y^z)^(2*i)*(y^z)^i`; `(y^z)^i*(y^z)^(-i)`; `(y^z)^i*y^z` | `(y^z)^(2*i)`; `(y^z)^(3*i)`; two factors; two factors |
| Q10 | Products 4, other bases | `y^z*y^(2*z)`; `y^z*y`; `y^z*w^z`; `y^(z+1)*y^(z+1)` | two factors; two; two; `(y^(z + 1))^2` |
| Q11 | Products 4, positive base | `p^z*p^z`; `p^z*p^(-z)` | `p^(2*z)`; `1` |
| Q12 | Products 4, nonzero base | `t^z*t^z`; `t^z*(t^z)^(-1)` | `(t^z)^2`; two factors: `t^z` is not known defined |
| Q13 | Products 5 | `(2*x + 2)^z`, twice | `((2*x + 2)^z)^2`, with no number taken out |
| Q14 | Products 6 | `y^z`, once, with `1` | `y^z` |
| Q15 | Undefined parts | `0*(y^z)^5`; `0*(y^z)^(-5)`; `0*(y^z)^(2*i)`; `0*(y^z)^0` | `0*y^z`; `0*(y^z)^(-1)`; `0*(y^z)^i`; `0*y^z` |
| Q16 | Powers 1 | `(y^z)^0`; that twice; that by `y^z` | stays; `(y^z)^0`; two factors |
| Q17 | Powers 2 | `0^z*0^z`; `(-2)^z`, three times | `(0^z)^2`; `((-2)^z)^3` |
| Q18 | Powers 3 | `(-2)^(3/2)`, twice; `2^(3/2)`, twice | `((-2)^(3/2))^2`; `8` |
| Q19 | Powers 4 | `((y^z)^2)^3`; `((y^z)^2)^(1/2)`, twice; `((y^z)^(-1))^(-1)`, twice | `(y^z)^6`; `(((y^z)^2)^(1/2))^2`; `((y^z)^(-1))^(-2)` |
| Q20 | Powers 5 | `(3*x*y^z*y^z)^3` | `27*x^3*(y^z)^6`, as factors |
| Q21 | Powers 6 | `(3*y^z)^(2^26)` | refused: *result too large*; `(y^z)^(2^26)` is not |
| Q22 | Order | `(y^z)^2`, `x`, `f(x)`, `x + 1` in every order | one structure, and the same printed text |
| Q23 | Substitution, in `(y^z)^2` | `z` by `3`; `i`; `1/2`; `-1`; `y` by `p`; by `0` with `z` by `-1` | `y^6`; `y^(2*i)`; `(y^(1/2))^2`; `y^(-2)`; `p^(2*z)`; *division by zero* |
| Q24 | Equality | `(y^z)^2` and `y^(2*z)`; and `(w^z)^2` | not the same; not the same |

Printing cannot interact otherwise than by what Q1 to Q24 print.
