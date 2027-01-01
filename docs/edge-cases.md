# Edge cases of expressions

Every edge case of [`expressions.md`](expressions.md) that could be thought of, with the result the rules there give,
worked out by hand from them, and the test that checks it, by the start of its name. The tests are in the files
named `edge_*_tests.sysl`, unless another is named. Combinations of features are a separate pass.

In the tables `w x y z` are `Real`, `a` is `NonZero`, `b c` are `Positive`, `d` is `Negative`, `e h` are
`NonNegative`, `i` is `Integer`, `n` is `Natural` and `k` is `PositiveInteger`. `f` is an unknown function. `MAX` is
9223372036854775807, the largest 64-bit integer, and `MIN` is -9223372036854775808. "Stays" means it prints as it
is written in the case. "Too large" and "division by zero" are refusals.

## Numbers

| | Case | Expected | Test |
|---|---|---|---|
| N1 | `MAX + 1` | `9223372036854775808` | edge numbers: one past each end |
| N2 | `MIN - 1` | `-9223372036854775809` | edge numbers: one past each end |
| N3 | `-MIN` | `9223372036854775808` | edge numbers: the most negative |
| N4 | `-(-MIN)` | `MIN`, the same as the literal | edge numbers: the most negative |
| N5 | `(MAX + 1) - 1` | `MAX`, the same as the literal | edge numbers: one past each end |
| N6 | `(MIN - 1) + 1` | `MIN`, the same as the literal | edge numbers: one past each end |
| N7 | `MIN * MIN` | `85070591730234615865843651857942052864` | edge numbers: the most negative |
| N8 | `MAX * MAX` | `85070591730234615847396907784232501249` | edge numbers: products and powers |
| N9 | `MIN * (-1)`, `MIN / (-1)` | `9223372036854775808` | edge numbers: the most negative |
| N10 | `MIN / MIN` | `1` | edge numbers: the most negative |
| N11 | `1 / MIN` | `-1/9223372036854775808` | edge numbers: the most negative |
| N12 | `3 / (-6)` | `-1/2` | edge numbers: fractions reduce |
| N13 | `1/MAX + 1/(MAX + 1)` | `18446744073709551615/85070591730234615856620279821087277056` | edge numbers: fractions past 64 bits |
| N14 | `1/MAX - 1/MAX` | `0` | edge numbers: fractions past 64 bits |
| N15 | `10^50 + 1 - 10^50` | `1`, the same as the literal | edge numbers: fractions past 64 bits |
| N16 | `(10^30 + 1)/10^30 - 1` | `1/10^30` written out | edge numbers: fractions past 64 bits |
| N17 | `3^39`, `3^40`, `3^41` | `4052555153018976267`, `12157665459056928801`, `36472996377170786403` | edge numbers: products and powers |
| N18 | `(-3)^39`, `(-3)^40`, `(-3)^41` | the same with signs `-`, `+`, `-` | edge numbers: products and powers |
| N19 | `2^62`, `2^63`, `2^64`, `(-2)^63`, `2^(-63)` | `4611686018427387904`, `9223372036854775808`, `18446744073709551616`, `MIN`, `1/9223372036854775808` | edge numbers: products and powers |
| N20 | `3037000499^2`, `3037000500^2` | `9223372030926249001`, `9223372037000250000` | edge numbers: products and powers |
| N21 | `6/4`, `-6/4`, `6/3`, `0/5` | `3/2`, `-3/2`, `2`, `0`, the last two the same as the integers | edge numbers: fractions reduce |
| N22 | `1/3 + 1/6 + 1/2` | `1`, the same as the integer | edge numbers: fractions reduce |
| N23 | `0/0`, `1/0`, `x/0`, `0/x` | division by zero, three times, and `0*x^(-1)` | edge numbers: 0 divided |

## Sums

| | Case | Expected | Test |
|---|---|---|---|
| S1 | the sum of nothing | `0` | edge sums: of nothing |
| S2 | the sum of `x` alone; of `7` alone; of `0` alone | `x`; `7`; `0` | edge sums: of nothing |
| S3 | `0 + x + 0` | `x` | edge sums: of nothing |
| S4 | `x + 0*y^(-1)`, then `- x` | `x + 0*y^(-1)`, then `0*y^(-1)` | edge sums: a term of coefficient 0 |
| S5 | `MAX*x + x` | `9223372036854775808*x` | edge sums: coefficients on both |
| S6 | `MIN*x - x` | `-9223372036854775809*x` | edge sums: coefficients on both |
| S7 | `MIN*x + 9223372036854775808*x` | `0` | edge sums: coefficients on both |
| S8 | `(10^40 + 1)*x - 10^40*x` | `x`, the same as the symbol | edge sums: coefficients on both |
| S9 | `x/3 + x/6 + x/2` | `x`, the same as the symbol | edge sums: coefficients that come to |
| S10 | `x` 20000 times | `20000*x` | edge size: one symbol many times |
| S11 | 20000 different symbols, given in order, reversed, and shuffled | one expression, printed whole | edge size: many different terms |
| S12 | those 20000 and the negative of each | `0` | edge size: many different terms |
| S13 | `x + (x + (x + ... ))`, 20000 deep | `20000*x` | edge size: one symbol many times |
| S14 | 1000 symbols added one at a time | the same as added at once | edge size: many terms and factors one at |
| S15 | `x` of each of the eight sets added | eight terms, `x + x + ... + x`, in the order of the table of sets | edge sums: symbols of one name |
| S16 | `x - x`, `-x - x`, `-x + x` | `0`, `-2*x`, `0` | edge sums: coefficients that come to |
| S17 | `1/x^2 - 1/x^2` | `0*x^(-1)` | edge sums: a term of coefficient 0 |
| S18 | `1/x - 1/x + 1/x^2` | `x^(-2)`, which has the part | edge sums: a term of coefficient 0 |
| S19 | `1/x^2 - 1/x^2 + 1/x` | `x^(-1)` | edge sums: a term of coefficient 0 |
| S20 | `x^(1/2) - x^(1/2)` | `0*x^(1/2)` | edge sums: a term of coefficient 0 |
| S21 | `log(x) - log(x)`; `log(b) - log(b)` | `0*log(x)`; `0` | edge sums: a term of coefficient 0 |
| S22 | `sin(x) - sin(x)`; `sin(1/x) - sin(1/x)` | `0`; `0*sin(x^(-1))` | edge sums: a term of coefficient 0 |
| S23 | `5 + 1/x - 1/x`, then `- 5` | `0*x^(-1) + 5`, then `0*x^(-1)` | edge sums: a term of coefficient 0 |
| S24 | `0*x^(-1) + 0*x^(-1)` | `0*x^(-1)` | edge sums: a term of coefficient 0 |
| S25 | `0*x^(-1) + 0*y^(-1) + 1/y` | `0*x^(-1) + y^(-1)`: of one degree, `x` before `y` | edge sums: a term of coefficient 0 |
| S26 | 20000 terms `1/v` of different `v`, and the negative of each | one term of coefficient 0 with 20000 factors | edge size: many terms that come to 0 |

## Products

| | Case | Expected | Test |
|---|---|---|---|
| P1 | the product of nothing | `1` | edge products: of nothing |
| P2 | the product of `x` alone; of `0` alone; of `x + 1` alone | `x`; `0`; `x + 1` | edge products: of nothing |
| P3 | `1*x*1` | `x` | edge products: of nothing |
| P4 | `x` 20000 times | `x^20000` | edge size: one symbol many times |
| P5 | 20000 different symbols, in order, reversed and shuffled | one product | edge size: many different factors |
| P6 | those 20000, each `NonZero`, and the reciprocal of each | `1` | edge size: many different factors |
| P7 | `x*(x*(x* ...))`, 20000 deep | `x^20000` | edge size: one symbol many times |
| P8 | `x*x^(-1)*x` | `x^2*x^(-1)` | edge products: one thing many ways |
| P9 | `x*x^(-1)*x^(-1)` | `x*x^(-2)` | edge products: one thing many ways |
| P10 | `a^2*a^(-5)`; `a*a^(-1)` | `a^(-3)`; `1` | edge products: a base just known |
| P11 | `a^(1/2)*a^(1/2)` | `(a^(1/2))^2` | edge products: a base just known |
| P12 | `x^(1/2)*x^(1/2)*x^(1/2)`; `(1/x)^0*(1/x)^0` | `(x^(1/2))^3`; `(x^(-1))^0` | edge products: one thing many ways |
| P13 | `0*x^(1/2)*x^(1/2)` | `0*x^(1/2)` | edge products: 0 times what is |
| P14 | `a^i*a`; `b^i*b` | stays; `b^(i + 1)` | edge products: a base just known |
| P15 | `b^MAX*b`; `x^MAX*x`; `x^MIN*x^(-1)` | exponents `9223372036854775808` twice, `-9223372036854775809` | edge products: exponents on both |
| P16 | `b^MAX*b^(-MAX)` | `1` | edge products: exponents on both |
| P17 | `MAX*x*2`; `MIN*x*(-1)` | `18446744073709551614*x`; `9223372036854775808*x` | edge products: coefficients on both |
| P18 | `(1/2*x)*(2*y)` | `x*y` | edge products: coefficients on both |
| P19 | `(b + 1)/(b + 1)`; `(e + 1)/(e + 1)`; `(x^2 + 1)/(x^2 + 1)` | `1` | edge products: a base just known |
| P20 | `(x + 1)/(x + 1)`; `e/e`; `x^2/x^2` | both factors stay | edge products: one thing many ways |
| P21 | `exp(x)/exp(x)` | stays: `exp` is not known to be nonzero | edge products: one thing many ways |
| P22 | `2*b*(x + 1)/b` | `2*x + 2`: the number multiplies through once the sum stands alone | edge products: a number and a sum alone |
| P23 | `0*(x + 1)`; `0*(1/x + 1)`; `0*x`; `0*0` | `0`; `0*x^(-1)`; `0`; `0` | edge products: 0 times things |
| P24 | `1*(x + 1)`; `-1*(x + 1)`; `1/2*(2*x + 2)` | `x + 1`; `-x - 1`; `x + 1` | edge products: a number and a sum alone |
| P25 | `x^(1/2)*x*x`; `x*x^(5/2)`; `x^(-1)*x^(1/2)*x^2` | `x^2*x^(1/2)`; `x^(5/2)*x`; `x^2*x^(1/2)*x^(-1)`: what stays apart is still in order | edge order: factors of one base that stay |
| P26 | any three of 35 operands, each at the edge of a rule, added or multiplied | one result, in every order and grouping, with the value of what was written | edge grouping: any three (both) |
| P27 | `((x^y)^z)*((x^y)^z)`; `((x^y)^z)^2*x^y*(x^y)^z*x^y` | `((x^y)^z)^2`; `(x^y)^2*((x^y)^z)^3` | edge products: equal powers of powers |
| P28 | `(x^y)^i*(x^y)^i`; `x^y*(x^y)^i`; `(x^y)^2*(x^y)^i` | `(x^y)^(2*i)`; stays; stays | edge products: equal powers of powers |
| P29 | `(x^(-1))^i*(x^(-1))^(2*i)`; `(x^(-1))^(-1)*(x^(-1))^(-1)`; `(x^i)^(-1)*(x^i)^(-1)*x^i` | `(x^(-1))^(3*i)`; `(x^(-1))^(-2)`; `x^i*(x^i)^(-2)` | edge products: equal powers of powers |
| P30 | `(x^2)^(1/2)` and `(x^i)^(1/2)`, each twice | `((x^2)^(1/2))^2`; `((x^i)^(1/2))^2` | edge products: equal powers of powers |
| P31 | `0^x*0^x`; `0^n*0^n`; `(-1)^(1/2)` four times; `(-8)^(1/3)` three times | `(0^x)^2`; `0^(2*n)`; `((-1)^(1/2))^4`; `((-8)^(1/3))^3` | edge products: equal powers of numbers |
| P32 | `4^(1/2)*4^(1/2)`; `1^(1/x)*1^(1/x)` | `4`; `1^(2*x^(-1))`: the base is positive | edge products: equal powers of numbers |
| P33 | `(3*y^z)*(-5*y^z)`; `(-x)^y*(-x)^y`; `(2*x)^i*(2*x)^i*x`; `(2*x)^(3/2)` twice | `-15*(y^z)^2`; `((-x)^y)^2`; `x*(2*x)^(2*i)`; `((2*x)^(3/2))^2` | edge products: equal powers of numbers |
| P34 | `x^(1/3)` three times; `x^(2/3*i)` twice; `x^(1/2*i)*x^(1/2*i)*x^i` | `(x^(1/3))^3`; `(x^(2/3*i))^2`; `x^i*(x^(1/2*i))^2` | edge products: equal powers whose exponents |
| P35 | `x^(1/y)*x^(1/y)`; `x^(0/y)*x^(0/y)` | `(x^(y^(-1)))^2`; `(x^(0*y^(-1)))^2` | edge products: equal powers whose exponents |
| P36 | `(y^z)^0*(y^z)^0`; `(y^z)^0*y^z*(y^z)^2`; `(x^i)^0*x^i*(x^i)^0` | `(y^z)^0`; `(y^z)^3*(y^z)^0`; `x^i*(x^i)^0` | edge products: equal powers whose exponents |
| P37 | `x^(i - j)*x^(j - i)`; `x^(-i - j)*x^(-3*i - 3*j)`; `x^(i*j + i)*x^(2*i + 2*i*j)` | stays; `x^(-4*i - 4*j)`; `x^(3*i*j + 3*i)` | edge products: equal powers whose exponents |
| P38 | `(y^z)^MAX*y^z`; `x^(MAX*i)*x^i` | `9223372036854775808` times | edge products: equal powers taken more |
| P39 | `y^z` 20000 times, at once and one at a time | `(y^z)^20000` | edge size: one power many times |
| P40 | `x` to 5000 different symbols, each twice, shuffled; the symbols integers, then real | each `x^(2*v)`; each `(x^v)^2` | edge size: many different powers |
| P41 | `(x*y)^z`, `(x + 1)^z`, `(-2)^z`, `3*sin(x)^y`, `a^z`, `(y^z)^(1/2)`, each taken twice or three times | the power once, to the 2 or the 3 | edge equal: a product, a sum |
| P42 | `(b*c)^z*(b*c)^z`; `(b + 1)^z*(b + 1)^z` | `(b*c)^(2*z)`; `(b + 1)^(2*z)` | edge equal: a product, a sum |
| P43 | `y^z*y^x`; `y^z*y^(2*z)`; `x^z*y^z`; `y^z` with `z` in two sets, one of them twice | stay; the last `y^z*(y^z)^2` | edge equal: factors that are nearly |
| P44 | `(y^z)^(-1)*(y^z)^3*(y^z)^(-2)`; `y^z` four times in two groupings | `(y^z)^3*(y^z)^(-3)`; `(y^z)^4` | edge equal: in any grouping |
| P45 | `y^z*y^z` to the `3`, `-1`, `0`, `1/2` | `(y^z)^6`; `(y^z)^(-2)`; `(y^z)^0`; `((y^z)^2)^(1/2)` | edge equal: a power of a power |
| P46 | `y^z*y^z - (y^z)^2`; `0*(y^z)^2*(y^z)^(-3)`; `0*((x*y)^z)^5` | `0*y^z`; `0*y^z*(y^z)^(-1)`; `0*(x*y)^z` | edge equal: taken from each other |
| P47 | in `(y^z)^2`, `z` by 3, -1, 0, 1/2, `i`; `y` by `b`, -2, 2, 0, 1 | `y^6`, `y^(-2)`, `1`, `(y^(1/2))^2`, `y^(2*i)`; `b^(2*z)`, `((-2)^z)^2`, `2^(2*z)`, `(0^z)^2`, `1` | edge equal: a value put in |

## The number of a sum

| | Case | Expected | Test |
|---|---|---|---|
| C1 | `(1/2*x + 1/3)*y` | `1/6*y*(3*x + 2)` | edge products: the number of a sum, its |
| C2 | `(y - x)^2`, `(y - x)^3`, `(1 - x)^(-1)` | `(x - y)^2`, `-(x - y)^3`, `-(x - 1)^(-1)` | edge products: the number of a sum, its |
| C3 | `(MIN*x + MIN)*y` | `-9223372036854775808*y*(x + 1)` | edge products: the number of a sum past |
| C4 | `(MIN*x + MIN)^2` | `85070591730234615865843651857942052864*(x + 1)^2` | edge products: the number of a sum past |
| C5 | `(10^30*x + 10^30)^(-1)` | `1/10^30*(x + 1)^(-1)`, written out | edge products: the number of a sum past |
| C6 | `(2*x + 3)*y` | `y*(2*x + 3)`: no common factor | edge products: the number of a sum, its |
| C7 | `(4*x + 6*y + 10)*w`; `(4*x + 6*y + 9)*w` | `2*w*(2*x + 3*y + 5)`; `w*(4*x + 6*y + 9)` | edge products: the number of a sum, its |
| C8 | `(2*x + 2)^1`; `(2*x + 2)^0` | `2*x + 2`; `1` | edge products: the number of a sum, its |
| C9 | `(2*x + 0*y^(-1) + 2)*w` | `2*w*(x + 0*y^(-1) + 1)`: 0 does not count | edge products: a coefficient of 0 counts |
| C10 | `(0*y^(-1) - 2)*w`, `-(0*y^(-1) - 2)*w` | the sign is that of the first coefficient that is not 0: `-2*w*(0*y^(-1) + 1)`, `2*w*(0*y^(-1) + 1)` | edge products: a coefficient of 0 counts |
| C11 | `(0*y^(-1) - 2)^2`; `(0*y^(-1) + 2)^2` | `4*(0*y^(-1) + 1)^2` both | edge products: a coefficient of 0 counts |
| C12 | the number `-1`: `(-x - 1)*(x + 1)` | `-(x + 1)^2` | edge products: the number of a sum, its |
| C13 | a sum of 5000 terms, each of coefficient 6 or 10, times `y` | the number 2 comes out | edge size: the number of a sum |

## Undefined parts

| | Case | Expected | Test |
|---|---|---|---|
| U1 | `0*x^(-1)`, `0*x^(-5)`, `0*x^MIN` | `0*x^(-1)` | edge products: 0 times things |
| U2 | `0*x^(-1/2)`, `0*x^(1/2)`, `0*x^y` | stay | edge products: 0 times what is |
| U3 | `0*x^3`; `0*x*y` | `0` | edge products: 0 times things |
| U4 | `0*a^(-1)`; `0*a^i`; `0*a^(1/2)`; `0*a^x` | `0`; `0`; stays; stays | edge products: 0 times things; edge products: 0 times what is |
| U5 | `0*b^x`; `0*b^(1/x)`; `0*b^(1/x + 1/y)` | `0`; `0*x^(-1)`; `0*x^(-1)*y^(-1)` | edge products: 0 times things |
| U6 | `0*log(b)`; `0*log(e)`; `0*sqrt(e)`; `0*sqrt(d)` | `0`; stays; `0`; stays | edge products: 0 times things; edge products: 0 times what is |
| U7 | `0*log()`; `0*log(b, b)`; `0*sqrt()`; `0*sin()`; `0*sin(x, y)`; `0*f(x)` | all stay | edge products: 0 times what is |
| U8 | `0*(x^(-1))^(-3)` | `0*(x^(-1))^(-1)` | edge products: 0 times what is |
| U9 | `0*(x^(-1))^0` | `0*x^(-1)` | edge products: 0 times what is |
| U10 | `0*0^(1/2)`; `0*0^x`; `0*(-2)^i`; `0*(-2)^(1/2)` | stays; stays; `0`; stays | edge products: 0 times things; edge products: 0 times what is |
| U11 | `(0*x^(-1))^2`; `^1`; `^0`; `^(-1)`; `^(-1/2)` | `0*x^(-1)`; `0*x^(-1)`; `(x^(-1))^0`; division by zero; stays | edge powers: of 0 times |
| U12 | `0*x^n` | stays: not in the list of what is known defined | edge products: 0 times what is |
| U13 | `0*x^(MIN*i)`; `0*x^(9223372036854775808*i)*x^(2*i)` | `0*x^(-i)`; `0*x^i` | edge products: equal powers taken more |

## Powers

| | Case | Expected | Test |
|---|---|---|---|
| W1 | `0^0`; `0^1`; `0^5`; `0^(10^30)` | `1`; `0`; `0`; `0` | edge powers: 0 to every |
| W2 | `0^(-1)`; `0^(-1/2)`; `0^(-10^30)` | division by zero | edge powers: 0 to every |
| W3 | `0^(1/2)`; `0^x`; `0^b`; `0^n`; `0^k` | stay | edge powers: 0 to every |
| W4 | `1^(10^30)`; `1^(-10^30)`; `1^(1/2)`; `1^(-1/2)`; `1^x` | `1` | edge powers: 1 and -1 |
| W5 | `1^(1/x)`; `1^(1/x + 5/2)`; `1^log(b)`; `1^log(x)` | stays; `1^(x^(-1) + 1/2)`; `1`; stays | edge powers: 1 and -1 |
| W6 | `(-1)^(10^30)`; `(-1)^(10^30 + 1)`; `(-1)^(-10^30 - 1)` | `1`; `-1`; `-1` | edge powers: 1 and -1 |
| W7 | `(-1)^(1/2)`; `(-4)^(3/2)`; `(-8)^(1/3)`; `(-1)^i`; `(-1)^(2*i)` | stay | edge powers: 1 and -1; edge powers: negative numbers to |
| W8 | `(2/3)^3`; `(2/3)^(-3)`; `(-2/3)^(-3)`; `(-1/2)^(-1)` | `8/27`; `27/8`; `-27/8`; `-2` | edge powers: negative numbers to |
| W9 | `2^(999999999/1000000000)`; `2^(1000000001/1000000000)`; `2^(-1/1000000000)` | stays; `2*2^(1/1000000000)`; `1/2*2^(999999999/1000000000)` | edge powers: exponents just below |
| W10 | `2^(4/2)` | `4` | edge powers: exponents just below |
| W11 | `(1/2)^(-1/2)`; `(2/3)^(5/2)`; `2^(-5/2)` | `2*(1/2)^(1/2)`; `4/9*(2/3)^(1/2)`; `1/8*2^(1/2)` | edge powers: exponents just below |
| W12 | `2^(x + 1)`; `2^(x + 1/2)`; `2^(x - 1/2)`; `2^(x - 7/2)`; `2^(x - 3)` | `2*2^x`; stays; `1/2*2^(x + 1/2)`; `1/16*2^(x + 1/2)`; `1/8*2^x` | edge powers: the constant of an exponent |
| W13 | `2^(0*y^(-1) + 3)` | `8*2^(0*y^(-1))` | edge powers: the constant of an exponent |
| W14 | `b^(3/2)`; `(b + 1)^(3/2)`; `(b*c)^(3/2)`; `(2*b)^(3/2)` | stays; stays; `b*c*(b*c)^(1/2)`; `2*b*(2*b)^(1/2)` | edge powers: the whole part |
| W30 | `(1 - d)^(3/2)`, positive with a first coefficient of `-1` | `-(-d + 1)^(1/2)*(d - 1)` | edge powers: the whole part |
| W15 | `(x*y)^(3/2)`; `(x*y)^(1/2)`; `(2*x)^i` | stay | edge powers: the whole part |
| W16 | `x^0`; `(1/x)^0`; `(1/x)^1`; `log(x)^0`; `log(b)^0` | `1`; stays; `x^(-1)`; stays; `1` | edge powers: to 0 and to 1 |
| W17 | `((1/x)^0)^2`; `((1/x)^0)^(-1)` | `(x^(-1))^0` | edge powers: to 0 and to 1 |
| W18 | `(x^2)^(-1)`; `(x^(-2))^(-1)`; `(x^(-2))^3` | `x^(-2)`; stays; `x^(-6)` | edge powers: of powers |
| W19 | `(x^2)^(1/2)`; `(x^(1/2))^2`; `(b^(1/2))^2`; `(b^2)^(1/2)` | stays; stays; `b`; `b` | edge powers: of powers |
| W20 | `(x^i)^2`; `(x^i)^(-1)`; `(x^n)^(-1)`; `(a^i)^(-1)` | `x^(2*i)`; stays; `x^(-n)`; `a^(-i)` | edge powers: of powers |
| W21 | `(x^i)^0`; `(x^n)^0`; `(a^i)^0` | stays; `1`; `1` | edge powers: of powers |
| W22 | `(x^MAX)^2`; `(x^MAX)^MAX` | `x^18446744073709551614`; `x^85070591730234615847396907784232501249` | edge powers: exponents past 64 bits |
| W23 | `2^(10^30)`; `2^(-10^30)`; `2^(10^30 + 1/2)`; `2^(x + 10^30)`; `(2*x)^(10^30)`; `(2*x + 2)^(10^30)` | too large | edge powers: results too large |
| W31 | `2^(2^26)`; `2^(2^26 + 1)` | computed; too large | edge powers: results too large |
| W24 | `x^(10^30)`; `(-x)^(10^30)`; `(x + 1)^(10^30)`; `(-x - 1)^(10^30 + 1)` | stays; `x^(10^30)`; stays; `-(x + 1)^(10^30 + 1)`, the exponent written out | edge powers: exponents past 64 bits |
| W25 | `(-x)^2`; `(-x)^3`; `(-x)^(-1)`; `(-x)^(1/2)`; `(-x)^i` | `x^2`; `-x^3`; `-x^(-1)`; stays; stays | edge powers: the whole part; edge powers: of a product, its sign |
| W26 | `(b^x)^y`; `(x^y)^z`; `(b^(1/2))^(1/2)` | `b^(x*y)`; stays; `b^(1/4)` | edge powers: of powers |
| W27 | `x^(x^(x^ ...))`, 20000 deep | built, and the same as one built again | edge size: powers in the exponents |
| W28 | `(((x + 1)^2)^2 ...)`, 60 times | `(x + 1)^1152921504606846976` | edge size: a power of a sum |
| W29 | a product of 20000 symbols to the `-3` | each to the `-3` | edge size: many different factors |

## What is known

Each row gives everything known of the expression among *integer, positive, negative, nonnegative, nonzero, defined*.

| | Case | Known | Test |
|---|---|---|---|
| K1 | `0` | integer, nonnegative, defined | edge facts: 0, 1 and -1 |
| K2 | `1`; `MAX + 1` | integer, positive, nonnegative, nonzero, defined | edge facts: 0, 1 and -1 |
| K3 | `-1`; `MIN - 1` | integer, negative, nonzero, defined | edge facts: 0, 1 and -1 |
| K4 | `1/10^30`; `-1/10^30` | positive, nonnegative, nonzero, defined; negative, nonzero, defined | edge facts: 0, 1 and -1 |
| K5 | each symbol of the eight sets | `x`: defined. `a`: nonzero. `b`: positive, nonnegative, nonzero. `d`: negative, nonzero. `e`: nonnegative. `i`: integer. `n`: integer, nonnegative. `k`: all but negative. All are defined | the sets (`facts_tests.sysl`) |
| K6 | `e + b`; `e + 1`; `e + h`; `e - 1`; `b - d`; `b + d`; `b - 1` | positive; positive; nonnegative only; nothing; positive; nothing; nothing (and defined) | edge facts: a sum, one step |
| K7 | `d - 1`; `d - e`; `-e` ; `-e - b` | negative; negative; nothing; negative | edge facts: a sum, one step |
| K8 | `n + 1`; `n + k`; `i + 1`; `i + 1/2`; `i/2`; `i/2 + i/2` | positive integer; positive integer; integer; not; not; integer | edge facts: integers, and |
| K9 | `b*d`; `d^2`; `d^3`; `d^(-3)`; `d^(-2)` | negative; positive; negative; negative; positive | edge facts: signs multiply; edge facts: powers of each sign |
| K10 | `e*b`; `e*d`; `-e*d`; `e*x` | nonnegative; nothing; nonnegative; nothing | edge facts: signs multiply |
| K11 | `x^2`; `x^3`; `x^(-2)`; `x^2 + 1`; `-x^2 - 1` | nonnegative; nothing; not even defined; positive; negative | edge facts: powers of each sign |
| K12 | `a^2`; `a^3`; `a^(-2)`; `a^(-3)` | positive; nonzero; positive; nonzero | edge facts: powers of each sign |
| K13 | `e^3`; `e^(-1)`; `e^(1/2)` | nonnegative and defined; not defined; not defined | edge facts: powers of each sign |
| K14 | `b^x`; `b^(1/2)`; `b^(1/x)` | positive; positive; not defined | edge facts: powers of each sign |
| K15 | `i^2`; `i^(-1)`; `i^n`; `k^(-1)` | integer, nonnegative; nothing; nothing; positive, not an integer | edge facts: integers, and |
| K16 | `1 + 0*x^(-1)`; `0*x^(-1)` | nothing | edge facts: nothing is known where |
| K17 | `sin(x)`; `sin(1/x)`; `exp(x)`; `f(x)`; `f()`; `Sin(x)` | defined; nothing; defined only; nothing three times | edge facts: calls at the edge; edge facts: a function's name |
| K18 | `log(b)`; `log(e)`; `log(0)`; `log(1)`; `log(1/10^30)`; `log(-1)`; `log()`; `log(b, c)` | defined; nothing; nothing; defined; defined; nothing three times | edge facts: calls at the edge |
| K19 | `sqrt(e)`; `sqrt(0)`; `sqrt(d)`; `sqrt(-1/10^30)`; `sqrt(x)`; `sqrt()`; `sqrt(e, e)` | defined; defined; nothing the rest | edge facts: calls at the edge |
| K20 | `a^i`; `a^x`; `a^(1/2)`; `x^n` | defined and nonzero; nothing the rest | edge facts: powers of each sign |
| K21 | `sin()`, `sin(x, y)`, `exp()` | nothing: these take exactly one argument too | edge facts: calls at the edge |
| K22 | `a*d`; `a*x`; `b*c*x` | nonzero; nothing; nothing | edge facts: signs multiply |

## Order

| | Case | Expected | Test |
|---|---|---|---|
| O1 | `1 + y^2 + x*y + x^2 + y + x` | `x^2 + x*y + y^2 + x + y + 1` | edge order: terms of every degree |
| O2 | names `x`, `x1`, `x10`, `x2`, `X`, `_x`, `é`, `zz` | `X + _x + x + x1 + x10 + x2 + zz + é`: by code points | edge order: names that begin |
| O3 | names of 301 letters differing in the last | in the order of the last letter | edge order: long names |
| O4 | `x + x^(1/2) + x^(3/2) + x^(-1)` | `x^(3/2) + x + x^(1/2) + x^(-1)` | edge order: terms of every degree |
| O5 | `sin(x) + (x + 1)^2 + 2^(1/2) + 5 + 1/x` | `sin(x) + (x + 1)^2 + 2^(1/2) + x^(-1) + 5` | edge order: terms of every degree |
| O6 | `x + x*y/z` | `x*y*z^(-1) + x`: the longer first | edge order: terms of every degree |
| O7 | `f(y) + f(x, x) + f() + f(x) + f(x, y)` | `f() + f(x) + f(x, x) + f(x, y) + f(y)` | edge order: calls by their |
| O8 | `f(10) + f(2) + f(-1) + f(1/2)` | `f(-1) + f(1/2) + f(2) + f(10)` | edge order: calls by their |
| O9 | `x^2*x^y` | `x^y*x^2`: a constant is the last term | edge order: factors of one base, and |
| O10 | `x^y*x^(-y)` | `x^(-y)*x^y`: the smaller coefficient | edge order: factors of one base, and |
| O11 | `3^(1/2)*2^(1/2)*(1/2)^(1/2)*(-1)^(1/2)` | `(-1)^(1/2)*(1/2)^(1/2)*2^(1/2)*3^(1/2)` | edge order: factors of one base, and |
| O12 | a symbol `f` and a call `f(x)`, multiplied and added | `f*f(x)`; `f + f(x)` | edge order: a symbol named |
| O13 | a pool of every kind of expression, every pair and every three | exactly one of before, same, after; the reverse is the opposite; before is transitive | edge order: one total order |
| O14 | numbers `MIN - 1`, `MIN`, `MAX`, `MAX + 1` as arguments | in that order | edge order: calls by their |

## Printing

| | Case | Expected | Test |
|---|---|---|---|
| T1 | `0`; `-5`; `-1/2`; `MIN` | as written | edge printing: numbers alone |
| T2 | `1 - x`; `x - 1`; `-x - 1`; `x - y/2`; `-x/2` | `-x + 1`; `x - 1`; `-x - 1`; `x - 1/2*y`; `-1/2*x` | edge printing: numbers alone |
| T3 | exponents `2`, `i`, `-1`, `1/2`, `-i`, `2*i`, `i + 1`, `x*y` | `x^2`, `x^i`, and brackets round the others | edge printing: which exponents |
| T4 | bases `-2`, `1/2`, `x*y`, `x + y`, `-x`, `x^y`, each to `z` | brackets round each | edge printing: which bases |
| T5 | bases `x`, `2`, `f(x)` to `z` | no brackets | edge printing: which bases |
| T6 | `-(2^(1/2))`; `-(x + 1)^2`; `y - (x + 1)^2` | `-2^(1/2)`; `-(x + 1)^2`; `y - (x + 1)^2` | edge printing: a sign before |
| T7 | `f()`; `f(x + 1, -y, 1/2)`; `f(f(f(x)))` | as written, no more brackets | edge printing: calls hold |
| T8 | `x*(x + 1)*(y + 1)` | as written | edge printing: a sign before |
| T9 | an empty name; a name of 300 letters; `é`, `π` | the name exactly | edge printing: a name is |
| T10 | everything printed in the pool of O13, read back and built again | the same expression | edge printing: every kind |

## Substitution

| | Case | Expected | Test |
|---|---|---|---|
| B1 | `y` in `x^2 + 1`; `x` of `Positive` in `x^2 + 1` | unchanged | edge substitution: a symbol that is not |
| B2 | `x` by `x` in everything of the pool | unchanged | edge substitution: a symbol that is not |
| B3 | `x` by `x + 1` in `x^2 + x` | `x + (x + 1)^2 + 1` | edge substitution: by something |
| B4 | `x` by `0` in `1/x`, `(x^(-1))^0`, `0*x^(-1)`, `y + x^(-2)` | division by zero | edge substitution: by 0 |
| B5 | `x` by `0` in `y^x`, `0^x`, `x/y`, `log(x)` , `x + y` | `1`, `1`, `0*y^(-1)`, `log(0)`, `y` | edge substitution: by 0 |
| B6 | `x` by `1` in `(x - 1)^(-1)`; by `2` | division by zero; `1` | edge substitution: by 0 |
| B7 | `x` by `a` in `x*x^(-1)`; by `y` | `1`; `y*y^(-1)` | edge substitution: by a symbol of |
| B8 | `x` by `1/x` in `1/x` | `(x^(-1))^(-1)` | edge substitution: by something |
| B9 | `x` by `3`, `1/2`, `10^30` in `2^x` | `8`, `2^(1/2)`, too large | edge substitution: in exponents |
| B10 | `x` by `y` in `f(x, y, x)`; a symbol `f` by `y` in `f(x)` | `f(y, y, y)`; unchanged | edge substitution: in calls |
| B11 | `x` by `y` in `x - y` | `0` | edge substitution: by something |
| B12 | for a number, a sum, a power, a call in place of the symbol | only a symbol can be substituted for | edge substitution: for anything |
| B13 | `x` in `x` by a sum of 20000 terms | that sum | edge size: substituting in |
| B16 | one of 20000 terms by 7 times another | the two are one term | edge size: substituting in |
| B14 | `x` in `sin(sin(... x))`, 20000 deep | the same built with the other symbol | edge size: calls nested |
| B15 | `x` by `3` in a number | the number | edge substitution: into the symbol |

## Calls

| | Case | Expected | Test |
|---|---|---|---|
| A1 | no arguments; 20000 arguments | printed whole, in the order given | edge size: a call of many; edge printing: calls hold |
| A2 | `f(x, y)` and `f(y, x)`; `f(x)` and `f(x, x)`; `f()` and the symbol `f` | not the same | edge order: one total order; edge order: a symbol named |
| A3 | `f(x)` and `ff(x)`; a call with an empty name | not the same; printed with nothing before the bracket | edge order: one total order; edge printing: a name is |
| A4 | 20000 nested calls, built, compared, printed | the same as one built again, unlike one a level deeper | edge size: calls nested |
| A5 | 60 levels where each holds the one before twice | built, compared, substituted into and searched for undefined parts without walking 2^60 paths | edge size: parts shared; edge size: undefined parts shared |

## The store

| | Case | Expected | Test |
|---|---|---|---|
| G1 | filled until refused | the refusal is *out of memory*; everything kept is unchanged and usable | edge store: when it is exactly; edge store: what is kept |
| G2 | after that, releasing and collecting | building works again | edge store: filled and emptied |
| G3 | collecting with nothing kept; with everything kept; many times over | nothing left; nothing changed | edge store: filled and emptied; edge store: collecting with nothing; edge store: collecting with everything |
| G4 | keeping the same expression twice, releasing in the order kept | the rest stays | edge store: what is kept; edge store: something released |
| G5 | a refusal in the middle of building a large sum, product, power, call or substitution | nothing is left kept by it, and what was there is unchanged | edge store: a refusal at |
| G6 | collecting at every allocation | the same results | generated cases with a collection (`store_tests.sysl`) |
| G7 | releasing to the height there is, and to one above it | nothing changes | edge store: releasing to a height |
| G8 | two stores, one emptied | the other is unchanged; the same expression in both is the same | edge store: two stores |

## The greatest size of a number

| | Case | Expected | Test |
|---|---|---|---|
| H1 | a product of integers that is 2^(2^26), and the next power of 2 | the first is let through; the second is *result too large*, and what was there is unchanged | edge limit: a product |
| H2 | 2^(2^26) plus 3, and plus itself; the same below 0 | the same | edge limit: a sum |
| H3 | the limit below the line of a fraction; the two limits multiplied | the same; 1 | edge limit: a fraction |
| H4 | coefficients and exponents of a symbol past the limit | the same; factors that do not combine are let through | edge limit: a coefficient |
