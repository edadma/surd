# Edge cases of expressions

Every edge case of [`expressions.md`](expressions.md) that could be thought of, with the result the rules there give,
worked out by hand from them. Combinations of features are a separate pass.

In the tables `w x y z` are `Real`, `u` is `NonZero`, `b c` are `Positive`, `g` is `Negative`, `h` is
`NonNegative`, `n` is `Integer`, `k` is `Natural` and `j` is `PositiveInteger`. `f` is an unknown function. `MAX` is
9223372036854775807, the largest 64-bit integer, and `MIN` is -9223372036854775808. "stays" means it prints as it
is written in the case. "Too large" and "division by zero" are refusals.

## Numbers

| | Case | Expected |
|---|---|---|
| N1 | `MAX + 1` | `9223372036854775808` |
| N2 | `MIN - 1` | `-9223372036854775809` |
| N3 | `-MIN` | `9223372036854775808` |
| N4 | `-(-MIN)` | `MIN`, the same as the literal |
| N5 | `(MAX + 1) - 1` | `MAX`, the same as the literal |
| N6 | `(MIN - 1) + 1` | `MIN`, the same as the literal |
| N7 | `MIN * MIN` | `85070591730234615865843651857942052864` |
| N8 | `MAX * MAX` | `85070591730234615847396907784232501249` |
| N9 | `MIN * (-1)`, `MIN / (-1)` | `9223372036854775808` |
| N10 | `MIN / MIN` | `1` |
| N11 | `1 / MIN` | `-1/9223372036854775808` |
| N12 | `3 / (-6)` | `-1/2` |
| N13 | `1/MAX + 1/(MAX + 1)` | `18446744073709551615/85070591730234615856620279821087277056` |
| N14 | `1/MAX - 1/MAX` | `0` |
| N15 | `10^100 + 1 - 10^100` | `1`, the same as the literal |
| N16 | `(10^100 + 1)/10^100 - 1` | `1/10^100` written out |
| N17 | `3^39`, `3^40`, `3^41` | `4052555153018976267`, `12157665459056928801`, `36472996377170786403` |
| N18 | `(-3)^39`, `(-3)^40`, `(-3)^41` | the same with signs `-`, `+`, `-` |
| N19 | `2^62`, `2^63`, `2^64`, `(-2)^63`, `2^(-63)` | `4611686018427387904`, `9223372036854775808`, `18446744073709551616`, `MIN`, `1/9223372036854775808` |
| N20 | `3037000499^2`, `3037000500^2` | `9223372030926249001`, `9223372037000250000` |
| N21 | `6/4`, `-6/4`, `6/3`, `0/5` | `3/2`, `-3/2`, `2`, `0`, the last two the same as the integers |
| N22 | `1/3 + 1/6 + 1/2` | `1`, the same as the integer |
| N23 | `0/0`, `1/0`, `x/0`, `0/x` | division by zero, three times, and `0*x^(-1)` |

## Sums

| | Case | Expected |
|---|---|---|
| S1 | the sum of nothing | `0` |
| S2 | the sum of `x` alone; of `7` alone; of `0` alone | `x`; `7`; `0` |
| S3 | `0 + x + 0` | `x` |
| S4 | `x + 0*y^(-1)`, then `- x` | `x + 0*y^(-1)`, then `0*y^(-1)` |
| S5 | `MAX*x + x` | `9223372036854775808*x` |
| S6 | `MIN*x - x` | `-9223372036854775809*x` |
| S7 | `MIN*x + 9223372036854775808*x` | `0` |
| S8 | `(10^40 + 1)*x - 10^40*x` | `x`, the same as the symbol |
| S9 | `x/3 + x/6 + x/2` | `x`, the same as the symbol |
| S10 | `x` 30000 times | `30000*x` |
| S11 | 20000 different symbols, given in order, reversed, and shuffled | one expression, printed whole |
| S12 | those 20000 and the negative of each | `0` |
| S13 | `x + (x + (x + ... ))`, 20000 deep | `20000*x` |
| S14 | 3000 symbols added one at a time | the same as added at once |
| S15 | `x` of each of the eight sets added | eight terms, `x + x + ... + x`, in the order of the table of sets |
| S16 | `x - x`, `-x - x`, `-x + x` | `0`, `-2*x`, `0` |
| S17 | `1/x^2 - 1/x^2` | `0*x^(-1)` |
| S18 | `1/x - 1/x + 1/x^2` | `x^(-2)`, which has the part |
| S19 | `1/x^2 - 1/x^2 + 1/x` | `x^(-1)` |
| S20 | `x^(1/2) - x^(1/2)` | `0*x^(1/2)` |
| S21 | `log(x) - log(x)`; `log(b) - log(b)` | `0*log(x)`; `0` |
| S22 | `sin(x) - sin(x)`; `sin(1/x) - sin(1/x)` | `0`; `0*sin(x^(-1))` |
| S23 | `5 + 1/x - 1/x`, then `- 5` | `0*x^(-1) + 5`, then `0*x^(-1)` |
| S24 | `0*x^(-1) + 0*x^(-1)` | `0*x^(-1)` |
| S25 | `0*x^(-1) + 0*y^(-1) + 1/y` | `y^(-1) + 0*x^(-1)`, by degree -1 both, `x` before `y`: `0*x^(-1) + y^(-1)` |
| S26 | 2000 terms `1/xi` and the negative of each | one term of coefficient 0 with 2000 factors |

## Products

| | Case | Expected |
|---|---|---|
| P1 | the product of nothing | `1` |
| P2 | the product of `x` alone; of `0` alone; of `x + 1` alone | `x`; `0`; `x + 1` |
| P3 | `1*x*1` | `x` |
| P4 | `x` 30000 times | `x^30000` |
| P5 | 20000 different symbols, in order, reversed and shuffled | one product |
| P6 | those 20000, each `NonZero`, and the reciprocal of each | `1` |
| P7 | `x*(x*(x* ...))`, 20000 deep | `x^20000` |
| P8 | `x*x^(-1)*x` | `x^2*x^(-1)` |
| P9 | `x*x^(-1)*x^(-1)` | `x*x^(-2)` |
| P10 | `u^2*u^(-5)`; `u*u^(-1)` | `u^(-3)`; `1` |
| P11 | `u^(1/2)*u^(1/2)` | stays, two equal factors |
| P12 | `x^(1/2)*x^(1/2)*x^(1/2)` | stays, three equal factors |
| P13 | `0*x^(1/2)*x^(1/2)` | `0*x^(1/2)` |
| P14 | `u^n*u`; `b^n*b` | stays; `b^(n + 1)` |
| P15 | `b^MAX*b`; `x^MAX*x`; `x^MIN*x^(-1)` | exponents `9223372036854775808` twice, `-9223372036854775809` |
| P16 | `b^MAX*b^(-MAX)` | `1` |
| P17 | `MAX*x*2`; `MIN*x*(-1)` | `18446744073709551614*x`; `9223372036854775808*x` |
| P18 | `(1/2*x)*(2*y)` | `x*y` |
| P19 | `(b + 1)/(b + 1)`; `(h + 1)/(h + 1)`; `(x^2 + 1)/(x^2 + 1)` | `1` |
| P20 | `(x + 1)/(x + 1)`; `h/h`; `x^2/x^2` | both factors stay |
| P21 | `exp(x)/exp(x)` | stays: `exp` is not known to be nonzero |
| P22 | `2*b*(x + 1)/b` | `2*x + 2`: the number multiplies through once the sum stands alone |
| P23 | `0*(x + 1)`; `0*(1/x + 1)`; `0*x`; `0*0` | `0`; `0*x^(-1)`; `0`; `0` |
| P24 | `1*(x + 1)`; `-1*(x + 1)`; `1/2*(2*x + 2)` | `x + 1`; `-x - 1`; `x + 1` |

## The number of a sum

| | Case | Expected |
|---|---|---|
| C1 | `(1/2*x + 1/3)*y` | `1/6*y*(3*x + 2)` |
| C2 | `(y - x)^2`, `(y - x)^3`, `(1 - x)^(-1)` | `(x - y)^2`, `-(x - y)^3`, `-(x - 1)^(-1)` |
| C3 | `(MIN*x + MIN)*y` | `-9223372036854775808*y*(x + 1)` |
| C4 | `(MIN*x + MIN)^2` | `85070591730234615865843651857942052864*(x + 1)^2` |
| C5 | `(10^30*x + 10^30)^(-1)` | `1/10^30*(x + 1)^(-1)`, written out |
| C6 | `(2*x + 3)*y` | `y*(2*x + 3)`: no common factor |
| C7 | `(4*x + 6*y + 10)*w`; `(4*x + 6*y + 9)*w` | `2*w*(2*x + 3*y + 5)`; `w*(4*x + 6*y + 9)` |
| C8 | `(2*x + 2)^1`; `(2*x + 2)^0` | `2*x + 2`; `1` |
| C9 | `(2*x + 0*y^(-1) + 2)*w` | `2*w*(x + 0*y^(-1) + 1)`: 0 does not count |
| C10 | `(0*y^(-1) - 2)*w`, `-(0*y^(-1) - 2)*w` | the sign is that of the first coefficient that is not 0: `-2*w*(0*y^(-1) + 1)`, `2*w*(0*y^(-1) + 1)` |
| C11 | `(0*y^(-1) - 2)^2`; `(0*y^(-1) + 2)^2` | `4*(0*y^(-1) + 1)^2` both |
| C12 | the number `-1`: `(-x - 1)*(x + 1)` | `-(x + 1)^2` |
| C13 | a sum of 5000 terms, each of coefficient 6 or 10, times `y` | the number 2 comes out |

## Undefined parts

| | Case | Expected |
|---|---|---|
| U1 | `0*x^(-1)`, `0*x^(-5)`, `0*x^MIN` | `0*x^(-1)` |
| U2 | `0*x^(-1/2)`, `0*x^(1/2)`, `0*x^y` | stay |
| U3 | `0*x^3`; `0*x*y` | `0` |
| U4 | `0*u^(-1)`; `0*u^n`; `0*u^(1/2)`; `0*u^x` | `0`; `0`; stays; stays |
| U5 | `0*b^x`; `0*b^(1/x)`; `0*b^(1/x + 1/y)` | `0`; `0*x^(-1)`; `0*x^(-1)*y^(-1)` |
| U6 | `0*log(b)`; `0*log(h)`; `0*sqrt(h)`; `0*sqrt(g)` | `0`; stays; `0`; stays |
| U7 | `0*log()`; `0*log(b, b)`; `0*sqrt()`; `0*sin()`; `0*sin(x, y)`; `0*f(x)` | all stay |
| U8 | `0*(x^(-1))^(-3)` | `0*(x^(-1))^(-1)` |
| U9 | `0*(x^(-1))^0` | `0*x^(-1)` |
| U10 | `0*0^(1/2)`; `0*0^x`; `0*(-2)^n`; `0*(-2)^(1/2)` | stays; stays; `0`; stays |
| U11 | `(0*x^(-1))^2`; `^1`; `^0`; `^(-1)`; `^(-1/2)` | `0*x^(-1)`; `0*x^(-1)`; `(x^(-1))^0`; division by zero; not decided by the rules but never a crash |
| U12 | `0*x^k` | stays: not in the list of what is known defined |

## Powers

| | Case | Expected |
|---|---|---|
| W1 | `0^0`; `0^1`; `0^5`; `0^(10^30)` | `1`; `0`; `0`; `0` |
| W2 | `0^(-1)`; `0^(-1/2)`; `0^(-10^30)` | division by zero |
| W3 | `0^(1/2)`; `0^x`; `0^b`; `0^k`; `0^j` | stay |
| W4 | `1^(10^30)`; `1^(-10^30)`; `1^(1/2)`; `1^(-1/2)`; `1^x` | `1` |
| W5 | `1^(1/x)`; `1^(1/x + 5/2)`; `1^log(b)`; `1^log(x)` | stays; `1^(x^(-1) + 1/2)`; `1`; stays |
| W6 | `(-1)^(10^30)`; `(-1)^(10^30 + 1)`; `(-1)^(-10^30 - 1)` | `1`; `-1`; `-1` |
| W7 | `(-1)^(1/2)`; `(-4)^(3/2)`; `(-8)^(1/3)`; `(-1)^n`; `(-1)^(2*n)` | stay |
| W8 | `(2/3)^3`; `(2/3)^(-3)`; `(-2/3)^(-3)`; `(-1/2)^(-1)` | `8/27`; `27/8`; `-27/8`; `-2` |
| W9 | `2^(999999999/1000000000)`; `2^(1000000001/1000000000)`; `2^(-1/1000000000)` | stays; `2*2^(1/1000000000)`; `1/2*2^(999999999/1000000000)` |
| W10 | `2^(4/2)` | `4` |
| W11 | `(1/2)^(-1/2)`; `(2/3)^(5/2)`; `2^(-5/2)` | `2*(1/2)^(1/2)`; `4/9*(2/3)^(1/2)`; `1/8*2^(1/2)` |
| W12 | `2^(x + 1)`; `2^(x + 1/2)`; `2^(x - 1/2)`; `2^(x - 7/2)`; `2^(x - 3)` | `2*2^x`; stays; `1/2*2^(x + 1/2)`; `1/16*2^(x + 1/2)`; `1/8*2^x` |
| W13 | `2^(0*y^(-1) + 3)` | `8*2^(0*y^(-1))` |
| W14 | `b^(3/2)`; `(b + 1)^(3/2)`; `(b*c)^(3/2)`; `(2*b)^(3/2)` | stays; stays; `b*c*(b*c)^(1/2)`; `2*b*(2*b)^(1/2)` |
| W15 | `(x*y)^(3/2)`; `(x*y)^(1/2)`; `(2*x)^n` | stay |
| W16 | `x^0`; `(1/x)^0`; `(1/x)^1`; `log(x)^0`; `log(b)^0` | `1`; stays; `x^(-1)`; stays; `1` |
| W17 | `((1/x)^0)^2`; `((1/x)^0)^(-1)` | `(x^(-1))^0` |
| W18 | `(x^2)^(-1)`; `(x^(-2))^(-1)`; `(x^(-2))^3` | `x^(-2)`; stays; `x^(-6)` |
| W19 | `(x^2)^(1/2)`; `(x^(1/2))^2`; `(b^(1/2))^2`; `(b^2)^(1/2)` | stays; stays; `b`; `b` |
| W20 | `(x^n)^2`; `(x^n)^(-1)`; `(x^k)^(-1)`; `(u^n)^(-1)` | `x^(2*n)`; stays; `x^(-k)`; `u^(-n)` |
| W21 | `(x^n)^0`; `(x^k)^0`; `(u^n)^0` | stays; `1`; `1` |
| W22 | `(x^MAX)^2`; `(x^MAX)^MAX` | `x^18446744073709551614`; `x^85070591730234615847396907784232501249` |
| W23 | `2^(10^30)`; `2^(-10^30)`; `2^(10^30 + 1/2)`; `2^(x + 10^30)`; `(2*x)^(10^30)`; `(2*x + 2)^(10^30)` | too large |
| W24 | `x^(10^30)`; `(-x)^(10^30)`; `(x + 1)^(10^30)`; `(-x - 1)^(10^30 + 1)` | stays; `x^(10^30)`; stays; `-(x + 1)^(10^30 + 1)`, the exponent written out |
| W25 | `(-x)^2`; `(-x)^3`; `(-x)^(-1)`; `(-x)^(1/2)`; `(-x)^n` | `x^2`; `-x^3`; `-x^(-1)`; stays; stays |
| W26 | `(b^x)^y`; `(x^y)^z`; `(b^(1/2))^(1/2)` | `b^(x*y)`; stays; `b^(1/4)` |
| W27 | `x^(x^(x^ ...))`, 10000 deep | built, and the same as one built again |
| W28 | `(((x + 1)^2)^2 ...)`, 60 times | `(x + 1)^1152921504606846976` |
| W29 | a product of 5000 symbols, cubed | each cubed |

## What is known

Each row gives everything known of the expression among *integer, positive, negative, nonnegative, nonzero, defined*.

| | Case | Known |
|---|---|---|
| K1 | `0` | integer, nonnegative, defined |
| K2 | `1`; `MAX + 1` | integer, positive, nonnegative, nonzero, defined |
| K3 | `-1`; `MIN - 1` | integer, negative, nonzero, defined |
| K4 | `1/10^30`; `-1/10^30` | positive, nonnegative, nonzero, defined; negative, nonzero, defined |
| K5 | each symbol of the eight sets | `x`: defined. `u`: nonzero. `b`: positive, nonnegative, nonzero. `g`: negative, nonzero. `h`: nonnegative. `n`: integer. `k`: integer, nonnegative. `j`: all but negative. All are defined |
| K6 | `h + b`; `h + 1`; `h + h2`; `h - 1`; `b - g`; `b + g`; `b - 1` | positive; positive; nonnegative only; nothing; positive; nothing; nothing (and defined) |
| K7 | `g - 1`; `g - h`; `-h` ; `-h - b` | negative; negative; nothing; negative |
| K8 | `k + 1`; `k + j`; `n + 1`; `n + 1/2`; `n/2`; `n/2 + n/2` | positive integer; positive integer; integer; not; not; integer |
| K9 | `b*g`; `g^2`; `g^3`; `g^(-3)`; `g^(-2)` | negative; positive; negative; negative; positive |
| K10 | `h*b`; `h*g`; `-h*g`; `h*x` | nonnegative; nothing; nonnegative; nothing |
| K11 | `x^2`; `x^3`; `x^(-2)`; `x^2 + 1`; `-x^2 - 1` | nonnegative; nothing; not even defined; positive; negative |
| K12 | `u^2`; `u^3`; `u^(-2)`; `u^(-3)` | positive; nonzero; positive; nonzero |
| K13 | `h^3`; `h^(-1)`; `h^(1/2)` | nonnegative and defined; not defined; not defined |
| K14 | `b^x`; `b^(1/2)`; `b^(1/x)` | positive; positive; not defined |
| K15 | `n^2`; `n^(-1)`; `n^k`; `j^(-1)` | integer, nonnegative; nothing; nothing; positive, not an integer |
| K16 | `1 + 0*x^(-1)`; `0*x^(-1)` | nothing |
| K17 | `sin(x)`; `sin(1/x)`; `exp(x)`; `f(x)`; `f()`; `Sin(x)` | defined; nothing; defined only; nothing three times |
| K18 | `log(b)`; `log(h)`; `log(0)`; `log(1)`; `log(1/10^30)`; `log(-1)`; `log()`; `log(b, c)` | defined; nothing; nothing; defined; defined; nothing three times |
| K19 | `sqrt(h)`; `sqrt(0)`; `sqrt(g)`; `sqrt(-1/10^30)`; `sqrt(x)`; `sqrt()`; `sqrt(h, h)` | defined; defined; nothing the rest |
| K20 | `u^n`; `u^x`; `u^(1/2)`; `x^k` | defined and nonzero is known only of a literal power; the rest nothing |
| K21 | `sin()`, `sin(x, y)`, `exp()` | nothing: these take exactly one argument too |
| K22 | `u*g`; `u*x`; `b*c*x` | nonzero; nothing; nothing |

## Order

| | Case | Expected |
|---|---|---|
| O1 | `1 + y^2 + x*y + x^2 + y + x` | `x^2 + x*y + y^2 + x + y + 1` |
| O2 | names `x`, `x1`, `x10`, `x2`, `X`, `_x`, `é`, `zz` | `X + _x + x + x1 + x10 + x2 + zz + é`: by code points |
| O3 | names of 300 letters differing in the last | in the order of the last letter |
| O4 | `x + x^(1/2) + x^(3/2) + x^(-1)` | `x^(3/2) + x + x^(1/2) + x^(-1)` |
| O5 | `sin(x) + (x + 1)^2 + 2^(1/2) + 5 + 1/x` | `sin(x) + (x + 1)^2 + 2^(1/2) + x^(-1) + 5` |
| O6 | `x + x*y/z` | `x*y*z^(-1) + x`: the longer first |
| O7 | `f(y) + f(x, x) + f() + f(x) + f(x, y)` | `f() + f(x) + f(x, x) + f(x, y) + f(y)` |
| O8 | `f(10) + f(2) + f(-1) + f(1/2)` | `f(-1) + f(1/2) + f(2) + f(10)` |
| O9 | `x^2*x^y` | `x^y*x^2`: a constant is the last term |
| O10 | `x^y*x^(-y)` | `x^(-y)*x^y`: the smaller coefficient |
| O11 | `3^(1/2)*2^(1/2)*(1/2)^(1/2)*(-1)^(1/2)` | `(-1)^(1/2)*(1/2)^(1/2)*2^(1/2)*3^(1/2)` |
| O12 | a symbol `f` and a call `f(x)`, multiplied and added | `f*f(x)`; `f + f(x)` |
| O13 | a pool of every kind of expression, every pair and every three | exactly one of before, same, after; the reverse is the opposite; before is transitive |
| O14 | numbers `MIN - 1`, `MIN`, `MAX`, `MAX + 1` as arguments | in that order |

## Printing

| | Case | Expected |
|---|---|---|
| T1 | `0`; `-5`; `-1/2`; `MIN` | as written |
| T2 | `1 - x`; `x - 1`; `-x - 1`; `x - y/2`; `-x/2` | `-x + 1`; `x - 1`; `-x - 1`; `x - 1/2*y`; `-1/2*x` |
| T3 | exponents `2`, `n`, `-1`, `1/2`, `-n`, `2*n`, `n + 1`, `x*y` | `x^2`, `x^n`, and brackets round the others |
| T4 | bases `-2`, `1/2`, `x*y`, `x + y`, `-x`, `x^y`, each to `z` | brackets round each |
| T5 | bases `x`, `2`, `f(x)` to `z` | no brackets |
| T6 | `-(2^(1/2))`; `-(x + 1)^2`; `y - (x + 1)^2` | `-2^(1/2)`; `-(x + 1)^2`; `y - (x + 1)^2` |
| T7 | `f()`; `f(x + 1, -y, 1/2)`; `f(f(f(x)))` | as written, no more brackets |
| T8 | `x*(x + 1)*(y + 1)` | as written |
| T9 | an empty name; a name of 300 letters; `é`, `π` | the name exactly |
| T10 | everything printed in the pool of O13, read back and built again | the same expression |

## Substitution

| | Case | Expected |
|---|---|---|
| B1 | `y` in `x^2 + 1`; `x` of `Positive` in `x^2 + 1` | unchanged |
| B2 | `x` by `x` in everything of the pool | unchanged |
| B3 | `x` by `x + 1` in `x^2 + x` | `(x + 1)^2 + x + 1`, by degree: `x + (x + 1)^2 + 1` |
| B4 | `x` by `0` in `1/x`, `(x^(-1))^0`, `0*x^(-1)`, `y + x^(-2)` | division by zero |
| B5 | `x` by `0` in `y^x`, `0^x`, `x/y`, `log(x)` , `x + y` | `1`, `1`, `0*y^(-1)`, `log(0)`, `y` |
| B6 | `x` by `1` in `(x - 1)^(-1)`; by `2` | division by zero; `1` |
| B7 | `x` by `u` in `x*x^(-1)`; by `y` | `1`; `y*y^(-1)` |
| B8 | `x` by `1/x` in `1/x` | `(x^(-1))^(-1)` |
| B9 | `x` by `3`, `1/2`, `10^30` in `2^x` | `8`, `2^(1/2)`, too large |
| B10 | `x` by `y` in `f(x, y, x)`; a symbol `f` by `y` in `f(x)` | `f(y, y, y)`; unchanged |
| B11 | `x` by `y` in `x - y` | `0` |
| B12 | for a number, a sum, a power, a call in place of the symbol | only a symbol can be substituted for |
| B13 | `x` in `x` by a sum of 5000 terms | that sum |
| B14 | `x` in `sin(sin(... x))`, 20000 deep | the same built with the other symbol |
| B15 | `x` by `y` where `x` is not in it but the thing asked of is a number | the number |

## Calls

| | Case | Expected |
|---|---|---|
| A1 | no arguments; 10000 arguments | printed whole, in the order given |
| A2 | `f(x, y)` and `f(y, x)`; `f(x)` and `f(x, x)`; `f()` and the symbol `f` | not the same |
| A3 | `f(x)` and `ff(x)`; `f(x)` with an empty name | not the same |
| A4 | 20000 nested calls, built, compared, printed | the same as one built again, unlike one a level deeper |
| A5 | 40 levels where each holds the one before twice | built and compared without walking 2^40 paths |

## The store

| | Case | Expected |
|---|---|---|
| G1 | filled until refused | the refusal is *out of memory*; everything kept is unchanged and usable |
| G2 | after that, releasing and collecting | building works again |
| G3 | collecting with nothing kept; with everything kept; many times over | nothing left; nothing changed |
| G4 | keeping the same expression twice, releasing in the order kept | the rest stays |
| G5 | a refusal in the middle of building a large sum, product, power, call or substitution | nothing is left kept by it, and what was there is unchanged |
| G6 | collecting at every allocation | the same results |
