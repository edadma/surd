# Edge cases of matching

Each rule of [`matching.md`](matching.md) at its limits, with the answers the rules there give, worked out by hand from
them, and the test that checks it. Those of [`expressions.md`](expressions.md) are in [`edge-cases.md`](edge-cases.md).
Combinations of rules are a separate pass.

Each table is headed by the file its tests are in. The last column is the start of the test's name, after "match edge: ".
`x y z w` are `Real`, `i` is `Integer`, `n` is `Natural`, `k` is `PositiveInteger`, `a` is `NonZero`, `b c` are
`Positive`, `d` is `Negative`, `e` is `NonNegative`, and nothing is known of the functions `f g h`.

**"None" is no answer and no refusal. Every list of answers is complete and in order**, and every test asks again after the
last. Each test has more of the nearest cases that do not match than the row names. What is not said to be part is whole.

## Patterns: `match_edge_pattern_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| a hole alone | `?a` against numbers, 0 and past 64 bits too, and one of each kind of expression | the whole, once | a hole alone |
| no holes | `x` against `x`; `y`, `-x`, `x^2`, `f(x)`, `x + 1`, an `x` of another set | once, with no holes; none | a pattern with no holes |
| no holes | `0`, `1`, `-7/2`, `2^64`, `1/2^64`, each against itself and its neighbours | once; none | a pattern with no holes |
| no holes | `x + 3*y - 2` and `2*x*y^2`, against themselves and with one piece missing, over, or changed | once; none | a fixed sum or product |
| arguments | `f()` against `f()`, `g()`, `f(x)`, and a symbol `f` | once; none | a call matches one |
| arguments | `f(?a, ?b)` against 0, 1, 2 and 3 arguments; `?f(?a)` against 0, 1 and 2 | 2 only; 1 only | a call matches one |
| a hole used thrice | `f(?a, ?a, ?a)`, `h(?f(x), ?f(y), ?f(z))`, `f(?a, f(?a, f(?a, ?a)))`, with each place in turn another | none but where all agree | a hole or a function hole |
| a function used thrice | `h(?f(?a), ?f(?b), ?f(?c))`, with each function in turn another; `?f(?a) + ?f(?b) + ?r` against `f(x) + g(y) + g(z)` | none; `f is g`, each way round | a hole or a function hole |
| the same structure | `f(?a, ?a)` against `x` in two sets; `2^64` and `2^64 + 1`; `-1` and `1`; `x^2*x^(-1)` and `x` | none | a hole used twice |
| lost holes | `?a - ?a`, `0*?a`, `?a^0`, `1^?a`; `0*(?b + ?a)`; `?a*(?b - ?b)` | *the pattern does not depend on ?a*; `?b`; `?a` | of the holes |
| lost holes | `?b + ?a - ?a`, `?c + ?a + ?b - ?a - ?b`: what is left is a hole by itself | `?a` is named, not the one left | of the holes |
| a number of 0 | `1/?a - 1/?a` against `0*x^(-1)`; `x^(-1)`, `0` | `a = x`; none | a hole that is left |
| two kinds | `?f(?f)`, `?f(x) + ?f`, `?f + ?f(x)` | *?f stands for a function and for a value* | one name for a function |
| refused names | symbols `?`, `?a`, `??`, one 50 deep and shared 2^50 times; functions `?g` and `?` | *only a hole may be called* and the name | only a hole |
| allowed names | symbols `a?`, ` ?a`, `¿a`, and the empty name | each matches only itself | only a hole |
| names | ten holes whose names are empty, `α`, `名`, `?`, `a b`, `a`, `ab`, `abc`, and two of 10000 letters | each its own value, in the order written | holes with names |
| names | the empty name, `名` and `a b`, each lost, and each for a function and a value | the refusals above, with the name | a hole that loses |
| names | `x + ?x` against `x + y`, `y + z` | `x = y`; none | a hole is not the symbol |
| built first | `?a + ?a + ?a` against `6*x`, `3`, `2*x`, `-3*x`; `?a*?a*?a` against `8*x^3`, `-8*x^3`, `27` | `2*x`, `1`, none, none; `2*x`, `-2*x`, none | a pattern is built first |
| no parts | a sum and a product of no parts, and of one hole | `0`; `1`; the hole | a sum or a product of no parts |
| not used | parts written and not used that would be refused, or whose condition would be asked | no difference | a sum or a product of no parts |
| filled parts | `f(?a, ?b, ?a + ?b)` against `f(x, 0, x)`, `f(x, -x, 0)`, `f(2, 3, 5)`, `f(x, 0, 0)` | the first two arguments; none for the last | a part whose holes |
| filled parts | `f(?a, 1/?a)` against `f(0, 0)`; `f(?a, ?b, ?a^?b)` against `f(0, -1, 0)` and `f(2, 2^70, x)` | none, and no refusal | a filled part that builds nothing |
| filled parts | `f(?b*?a, x/?b)` against `f(0*y^(-1), x*(y^(-1))^(-1))`, where 0 is tried for `b` first | `b = y^(-1)`, `a = 0` | a filled part that builds nothing |

## Sets and conditions: `match_edge_known_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| sets | each of the eight, against 0, 1, -1, halves, 2^64, -2^64, a symbol of each set, `x^(-1)`, `a^(-1)`, `sin(x)`, `f(x)` | just those known to be in it | each set |
| two sets | `f(?a: Integer, ?a: Positive)` against 3, -3, 1/2, 0, `k`, `i`, `b` twice | 3 and `k` only | two sets |
| two sets | a set at the first, the middle or the last of three uses | it holds at every one | two sets |
| one piece each | `(?p: Positive) + (?q: Positive)` against `b + 3`; `b + c + 3`; `b` | `b, 3` and `3, b`; none; none | holes with a set |
| a set and the rest | `?r + (?k: Integer)` against `i + x + 3`; `x + 3*y + 1/2` | `k = i`, `k = 3`; none | a hole with a set |
| a set and the rest | `?r*(?k: Integer)` against `6*i*x`, `3/2*i*x`, `-x*y`, `x*y` | 6 and `i`; `i`; -1; none | a hole with a set |
| after a number | `2*(?a: Integer)` against `6*i`, `4*i + 2`, `6*x`; `1/2*(?a: Integer)` against `3/2`, `1/2*x` | `3*i`, `2*i + 1`, none; `3`, none | a set is asked |
| after a root | `(?a: Positive)^2` against `4*b^2`, `x^2` | `2*b`; none | a set is asked |
| a denominator | `?a/(?q: Integer)` against `1/3*x*i^(-1)`, `1/3*x*y^(-1)` | `q = 3*i`; none | a set on a denominator |
| a denominator | the set on the first and on the last of two, against `1/2*x*y^(-1)` | `q = 2`; `r = 2` | a set on a denominator |
| a filled part | `f(?a) + (?a: Integer)` against `f(3) + 3`, `f(x) + x` | `3`; none | a set on a hole |
| conditions | never known, of three answers; and where nothing matches | asked of the three in order; not asked | a condition never known |
| conditions | known only of the last answer | that one | a condition known only |
| conditions | `f(?a when A, g(?b when B) when C) when D`, each in turn not known | asked `ABCD`, and no further than the one not known | several conditions |
| conditions | `(?a when A) when B` used twice, beside others | `AB` once, then the others | conditions one on another |
| conditions | on the first argument, where the last does not match | not asked | a condition on a part |
| conditions | one that builds from the answer, collects, and runs another match to its end | every second of six answers | a condition that builds |

## Sums: `match_edge_sum_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| only a sum | `?u + ?v` against a symbol, a number, a product, a power, a call | none | a sum of holes |
| two pieces | the same against `x + y`, `x - 1/2`, `x + 0*y^(-1)`, `0*y^(-1) - 7` | each way round | a sum of holes |
| three holes | `?u + ?v + ?w` against 2, 3 and 4 pieces | none; 6; 12, the last taking two | three holes |
| a constant | `?a + 3` against `x + 3`, `3`, `x + 4`, `x + 6`, `x`; `?a + 2^64` against `x + 2^64 + 1` | `x`; none the rest | a fixed constant |
| fixed terms | `x + ?r` against `x - y + 2`, `x`, `-x + y`, `2*x + y`, `x*y + y` | `-y + 2`; none the rest | a fixed term |
| filled parts | `f(?a) + ?a + ?r` against `f(x + 3) + x + y + 3`; without `y`, `x` or `3`; `f(0) + x + y` | `r = y`; none | a filled part of several pieces |
| shapes | `f(?a) + f(?b)` against `f(x) + f(y)`, `2*f(x)`, `f(x) + 2*f(y)`, three calls | two; none the rest | shapes take one |
| the order written | `?c + ?b + ?a`, `?b + ?a + ?b`, `?a + ?b + ?b` | the first written moves last | holes of a sum |

## Numbers in front: `match_edge_number_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| a number | `2*?a` against 6, 2, 0, -6, 5, 3/2, 1; `1/2*?a` against 3, 1/2, 1/3; `-?a` against -5/3, 5/3, 0 | 3, 1, none the rest; 6, 1, none; 5/3, none, none | a number in front of a hole, against |
| fractions | `2/3*?a` against `4/3*x`, `2*x`, `x`; `-2*?a` against `-6*x`, `6*x`, `-x` | `2*x`, `3*x`, none; `3*x`, none, none | a fraction or a negative |
| past 64 bits | `2^70*?a` against `3*2^70*x`, `2^69*x`, `(2^70 + 1)*x`; `2^(-70)*?a` against `x` | `3*x`, none, none; `2^70*x` | a number past 64 bits |
| sums | `2*?a` against `6*x - 4*y + 8`, `-6*x + 4`, `6*x + 3*y`, `6*x + 5` | `3*x - 2*y + 4`; none the rest | a number in front of a hole goes |
| 0 is not first | `2*?a` against `0*y^(-1) + 4`, `0*y^(-1) - 4`, `0*y^(-1)`; `-?a` against `0*y^(-1) - 2` | `0*y^(-1) + 2`, none, none; `0*y^(-1) + 2` | a term with 0 |
| two holes | `2*?a + 2*?b` against `2*x - 4*y + 2*z`; `?a - ?b` against `x - y + z`, `-x - y`, `x + 3` | `z, x - 2*y`; `x, y - z`; two; none | numbers in front of two |
| products | `2*?u*?v` against `2*x*y`, `3*x*y`, `-2*x*y`, `6*x`, `2*x`, `6` | two; none; none; two; none; none | a number in front of a product |

## Products: `match_edge_product_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| only a product | `?u*?v` against a symbol, numbers, a sum, a power, a call | none | a product of holes |
| factors | the same against `-x`, `x^2*y`, `x*x^(-1)`, `2*x*(y + 1)`; three holes against two factors and three | each way round, `2*(y + 1)` as `2*y + 2`; none; 6 | a product of holes |
| fixed factors | `x*?r` against `x*y`, `-x`, `x*x^(-1)`, `x`, `x^2*y`, `x^(-1)*y` | `y`, `-1`, `x^(-1)`; none the rest | a fixed factor |
| nothing left | `2*f(?a)` against `2*f(x)`, `6*f(x)`, `f(x)`, `2*f(x)*y`, `2*f(x)^2` | `x`; none the rest | with no hole for the rest |
| filled numbers | `f(?a)*?a*?r` against `6*x*f(2)`, `6*x*f(-2)`, `3*x*f(1/2)`, `5*x*f(2)`, `x*f(1)`, `x*f(0)` | `r = 3*x`, none, `6*x`, none the rest | a part filled with a number |
| filled numbers | `f(?a)*?a` against `0*f(0)`, `0*f(1)` | `0`; none | a part filled with a number |
| filled numbers | `f(?a)*g(?b)*?a*?b*?r` against `6*x*f(-2)*g(-3)`, `7*x*f(7/3)*g(3)`, `9*x*f(-2)*g(-3)` | `r = x` twice; none | the numbers of several |
| filled numbers | `f(?a)*?a*g(?a)*?r` against `3*x*f(2)*f(3)*g(3)`, where 2 is tried for `a` first | `a = 3`, `r = x*f(2)` | the numbers of several |
| filled products | `f(?a)*?a*?r` against `6*x*y*f(2*x*y)`, `6*x*y*f(4*x*y)`, `6*x^2*y*f(x)` | `r = 3`; none; none | a filled part of several factors |

## Powers and denominators: `match_edge_power_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| any power | `?b^?n` against `x^(-1)`, `2^(1/2)`, `x^(2^70)`, `0^x`, `(x^(-1))^0`; `x`, `4`, `2*x^3`, `x^3*y^2`, `2^(3/2)` | base and exponent; none | ?b^?n against |
| base and exponent | `?b^?b`, `2^?n`, `?b^(1/2)`, `?b^x`, `f(?a)^2`, each beside what nearly is | only that exponent, or that base | a base or an exponent |
| squares | `?a^2` against `x^6*y^2`, `4/9*x^2`, `4*(x + 1)^2`, `x^(2^70)` | `x^3*y`, `2/3*x`, `2*x + 2`, `x^(2^69)` | a square of a whole |
| no squares | `x^3`, `x^(-2)`, `2*x^2`, `-4*x^2`, `x^2*y`, `x^(2*i)`, `b^x`, `4`, `2/9*x^2`, `x^(2^70 + 1)` | none | a square of a whole |
| large powers | `2^140`, `(10^40 + 1)^2`, `3^(-80)` times `x^2`, and 1 more and less; `7^90`, `-(7^90)` times `x^3` | the root; none | a huge coefficient |
| every size | `exact_root` of `r^n`, `r^n + 1`, `r^n - 1`, `-r^n`, `1/r^n`, with `r` at each side of 28 powers of 2, and `n` 2 to 1000 | `r`; none; none; by the sign; `1/r` | an exact root |
| large k | `?a^1000`, `?a^(2^70)`, `?a^(2^70 + 1)`, `?a^(-2^70)` beside their neighbours and with 2 or -1 in front | the root, of odd ones with the sign; none | a root of thousands |
| negative k | `?a^(-1)` against `2*x^(-1)`, `(x^(-1))^(-1)`, `(x^(-1))^(-2)`, `1/3`; `?a^(-2)`; `?a^(-3)` against `-1/8*x^(-3)` | `1/2*x`, `x^(-1)`, none, none; `-2*x` | a root with a negative |
| a number in front | `2*?a^2` against `8*x^2`, `4*x^2`, `8`; `1/2*?a^2` against `x^2`; `-2*?a^3` against `-16*x^3`, `16*x^3` | `2*x`, none, none; none; `2*x`, none | a number in front of a power |
| two squares | `?a^2 - ?b^2` against `-x^2 + y^2`, `x^2 + y^2`, `x^4 - 9` | `y, x`; none; none | a difference |
| beside others | `?a^2*?r` against `x^2*y^2`, `4*x^2`, `x^2`, `x^3*y`; `?a^2*?b^3` against `x^6*y^6`; `?a*?b^(-2)` | two; `r = 4`; none; none; two | a power beside |
| quotients | `?a/?b` against `1/3*x`, `0*x^(-1)`, `-5/7*x^(-1)`, `x*y^(-2^70)`; `x`, `1/2`, `1/2*x^(-1)`, `x*y^(-i)` | `3`, `x`, `7*x`, `y^(2^70)`; none | a quotient |
| gives it back | `?a/?b` against `x*b^(-1/2)`, `x*y^(-1/2)`, `x*(2*y + 2)^(-1)`, `y*(x^(-1))^(-2)`, and those with `z^(-1)` | `b^(1/2)`; none; `2*y + 2`; none; `z` | a denominator takes only |
| a number in front | `3*?a/?b` against `6*x*y^(-1)`, `3/2*x*y^(-1)` | `2*x, y`; none | a number in front of a quotient |
| several | `?a/(?b*?c)` against one, two and three pieces below the line | none; two; three, the last taking two | several denominators |
| filled | `f(?b)*?a/?b` against `1/2*x*f(2)`, `x*f(2)`, `x*f(0)`; `?a/?a` against `x*x^(-1)`, `x*x^(-2)`, `1` | `x`, `2*x`, none; `x`, none, none | a denominator that another |

## Whole and part: `match_edge_part_tests.sysl`

All but the last row are part.

| Rule | Case | Expected | Test |
|---|---|---|---|
| fixed parts | `x + y`, `x*y`, `2*x`, `-x`, `x^2`, in themselves, with one over, and with one missing or changed | nothing left; what is over; none | fixed parts within |
| all of it | `f(?a)`, `3`, `x`, `2*?a` in a sum and a product; a sum in a product and a product in a sum | none | what is no sum |
| the coefficient | `2*f(?a)` in `6*f(x)*y`, `2*f(x)*f(y)`, `3*f(x)`; `1/3*f(?a)` in `5/3*f(x)*y` | leaves `3*y`; two; none; leaves `5*y` | what is left |
| a power alone | `?a^2` in `4*x^2*y^4`, `4*x^2`, `x*y`; `2*?a^2` in `8*x^2`, `3*x^2` | `x` and `y^2`; `x` leaves 4; none; `x` leaves 4; none | a power by itself |
| a denominator alone | `?a^(-1)` in `3/2*x*y^(-1)`, `1/3*x`, `0*x^(-1)`, `1/3`, `x` | `2*y` leaves `3*x`; `3` leaves `x`; `x` leaves 0; none; none | a denominator by itself |
| the rest | `f(?a) + ?r` in `f(x) + y + z`, `f(x)` | nothing left; none | a last hole |
| multiples | `f(?a) + g(?a)` with -3/2 in front; with 5 and 3; with 3 and with 2^65 | times -3/2; none; both | the multiple a shaped |
| multiples | 3 in front of the first two and nothing in front of the others | those with nothing first | the multiple a shaped |
| fixed says | `x + ?r` in `3*x + 6*y`, `3*x + 5*y`, `-x + y`, `1/2*x + y`; `2*x + ?r` in `3*x + 6*y`; `?r + 1` in `5*x + 5`, `5*x + 1` | `2*y`; none; none; `2*y`; `4*y` times 3/2; `x`; `5*x` | the multiple a fixed |
| 0 says nothing | `0*x^(-1) + f(?a)` in `0*x^(-1) + 3*f(y)`; with a hole for `f(?a)` | times 3; no multiple | a part with 0 |
| holes and roots | `?u + ?v` in `3*x + 3*y`; `?a^2 + ?b^2` in `4*x^2 + 4*y^2` | no multiple; two without, then two times 4 | holes alone |
| whole | `f(?a) + g(?a)` against `3*f(x) + 3*g(x)` | none | the multiple a shaped |

## Which shaped part goes first: `match_edge_order_tests.sysl`

The names of these begin "match edge order: ".

**Each part in the first rows is found to be in its group and in no other.** It is written before and after a part of each of
the three groups, with two pieces for each and no hole in common, so that the order of the four answers says which was
matched first.

| Rule | Case | Expected | Test |
|---|---|---|---|
| exact | `w(?a)`, with a number in front or to a power; `x*?a`, `?a^?a`, `w(?a, ?a)`, `?a^?b`, `x^?a`, `?a^x`, `3*?f(x)`, `w(?f(?a))`; numbers, powers and sums with no hole beside one | exact | what is exact |
| divided | a hole with -1, 1/3 or 5 in front, or to the 2, 3, 1/2, -1 or -2, or both, by itself or beside fixed factors, in a base, an exponent, or three deep; with the same hole open to anything beside it | divided | what is divided |
| loose | two parts with holes, or one hole in both, as `?a + ?a^2`, `?a/?a` and `?a*?a^?a`; `?f(x)*?a`; 3, -1, 1/2 or 0 in front of several factors, as `-x/?a`, `2*x*w(?a)` and `2*x*?f(y)` | loose | what is loose |
| built first | `1/2*(?a + ?a)`, `-(-?a)`, `(-w(?a))^2`, `w((2*x + 2*?a)^2)`, `3*x*?a - 2*x*?a` | exact: nothing is in front of the hole | of what is built |
| built first | `?a + ?a`, `?a*?a`, `(2*?a)^2`, `(x*?a)^2`, `(?a^2)^3`, `w(2*(x + ?a))`, `w(-(x + ?a))` | divided | of what is built |
| built first | `y*(2*x + 2*?a)`, `(2*x*?a)^2`, `x*?a + x*?a`, `?a*?b*?b` | loose | of what is built |
| one filled | `?a + ?m`, `?a + 2*?m`, `?a*?m`, `w(?a, -?m)`, `?m*?f(x)`, `?a^?m`, each once `m` is `z` or 2 | exact | the group of a part with another |
| one filled | `?m - ?a`, `?m*?a^2`, `?m/?a`; `2*?a*?m`, `w(-?a*?m)`, `w(?m + ?a + ?b^2)` | divided; loose | the group of a part with another |
| a function filled | `w(?f(x)*?a)`; `?f(x)*?a^2`; `-?f(x)*?a`, once `f` is `g` | exact; divided; loose | the group of a part whose function |
| factors | the same of `w(?a)^2`, `x + ?a`, `x^?a`, `?a^?b`; `?a^2`, `?a^(1/2)`, `x^(-?a)`, `x + 2*?a`; `(?a + ?b^2)^(-1)`, `x^(3*y*?a)` | exact; divided; loose | the groups of the factors |
| factors | a number in front of the product; `2*x + 2*?a` as one of several factors | no part changes its group; exact | the groups of the factors |
| 0 in front | `0*f(?a)` and `g(-?a)`; `0*?a^(-1)` and `g(?a)`; `0*?a^(-1)*?b^(-1)` and `g(-?a)`, where only one order matches | exact; divided; loose | a part with 0 in front |
| cubes | the four parts of `(?a + ?b)^3` in 24 orders, against `(2*x + 3*y)^3`, `(2*x - 3*y)^3`, `(x + 1/3*y)^3` written out; with each coefficient changed, a part missing, or one over | two, the first written cube taking the first piece; none | a cube of a sum |
| a square completed | `x^2 + 2*x*?a + ?a^2` in six orders, with `x*y` and `1/4*y^2`; with `3*x` and `9/4` | `1/2*y`; none: a number has no root | a square to be completed |
| differences | `?a^2 - ?b^2` and the other way round, with fractions, a power and 2^64; `(?a - ?b)*(?a + ?b)` and the other way round | the same answer; one answer, and two | differences of squares |
| angles | `sin(?a)^2 + cos(?a)^2`, `cos(?a)^2 - sin(?a)^2`, `2*sin(?a)*cos(?a) + cos(2*?a)`, and with `g(?a)`, which finds `1/2*x`, in every place | the same answers; none with two angles | squares of sines |
| angles | `sin(?a + ?b) - sin(?a)*cos(?b) - cos(?a)*sin(?b)` with `x + y` and `z`, in three orders | one where the sum is first, and two where it is not | the sine of a sum |
| a quadratic | `?a*x^2 + ?b*x + ?c`, and with the first two exchanged | each coefficient; none where it is 1 or not there | the coefficients |
| wide | 3000 parts of each group; with one piece missing | each its value, and the last loose ones move first; refused, and not "none" | 3000 parts |
| chains | 1000 parts `2*?h0*?h1`, `2*?h1*?h2`, ..., with the two holes of the first either way round; with one link wrong | every value; none | a chain of 1000 |
| chains | 10000 of them against one and two calls | none | a chain of 10000 |
| too many | 8 and 40 loose parts that fit two ways each, and one that never does | none; refused, and again when asked again; beside each, all that fit | loose parts that fit |
| deep | a hole with -1 or `3*z` in front, and one with neither, 10000 deep | its group is that of what is at the bottom | what makes a part |
| shared | 300 parts, each with the one before it in it twice, and the hole at the bottom | matched; none | 300 parts |
| one and many | one hole in 10000 parts; 5000 holes in one part, each filled by another | every value; none where one is another | one hole in |
| nested | `f(-?h) + g(?h) + k(...)`, 2000 deep, in two orders | every value; none with another at the bottom | a sum in a part |

## Running a match: `match_edge_run_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| no more | asked three times after the last answer, after none, and after a collection | no more each time | a match asked again |
| stopping | fifty matches let go after the first of six answers | nothing is left of them, and a new one gives all six | a match let go |
| together | two matches of one pattern, and three of one expression, asked in turn | the answers of each | two matches |
| many | one pattern on 300 expressions | every third matches | one pattern |
| dropped | the pattern and the expression let go, and what was there built over | all the answers | a match goes on |
| limits | nine patterns whose ways are counted by hand, with just enough and one fewer | the answer; *too many ways to match*, then the answer | the last way |
| limits | a limit of 0, and patterns that try no piece | refused each time; answered | the last way |
| limits | six answers with one way each, and with two | three refusals, and each answer once; none | refused again |
| memory | six matches in a full store with room for 0, 1, 2, ... objects, until none is refused | *out of memory*, then the same answers | memory running out |
| fill | holes not found; a function as a value, and a value as a function | *nothing was found for* the first | filling names |
| fill | holes that stand for symbols named `?a` and `?b` | filled once | every hole |
| fill | `?b/?a`, `?a^(-?b)`, `?a^?b` with 0, 2 and 2^70 | *division by zero*; *result too large*; beside each, one that is not | a fill that is refused |
| replace | with a multiple and what is left; coming to 0, to what is left, and to a refusal, after which the match goes on | by the rules for expressions | replacing |

## Size: `match_edge_size_tests.sysl`

The names of these begin "match edge size: ".

| Rule | Case | Expected | Test |
|---|---|---|---|
| pieces | `?u + ?v` and `?u*?v` against 500 | all 500 answers of each | every answer |
| factors | `?a/?b` and `?a^2` against 10000 | the denominator; the root | a denominator |
| fixed parts | 10000 terms or factors, and one of them not there | the rest; none | a fixed part |
| holes | `f` of 10000 holes; sums and products of 400 | each its value, in the order written | a call of 10000 |
| in vain | `f(?a) + ?a + ?r` against 2000 calls | none; the one whose argument is there | 2000 calls |
| sharing | what is shared 2^300 times over, in a hole used twice, in a filled part, in a fixed part, and with a set; each beside one with another symbol at the bottom | matched; none | a hole that stands; a fixed pattern |
| roots | of a square of 20000 digits; of `12345^70000`, `3^100000`; 1 more and less | the root; none | the root of a number; a high root |
