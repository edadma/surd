# Interactions

Every feature of [`expressions.md`](expressions.md) against every other, and against itself. Each pair has a case
with the result the rules give, or the reason the two cannot interact.

**The test of a row is named by the row's first column**: that of `S1: S1 S2; S2: S2` is `pair S1: S1 S2; S2: S2`.
A row without a test of its own says where it is tested. The tests are in `pairs_sums_tests.sysl`,
`pairs_powers_tests.sysl`, `pairs_known_tests.sysl`, `pairs_uses_tests.sysl`, `pairs_equal_tests.sysl` and
`pairs_generated_tests.sysl`. Those
of rules against rules also build the operands in twelve other orders and groupings, compare the value at ten
points, and read the printed text back.

## Features

| Code | Feature |
|---|---|
| S1 | a sum in a sum is flattened, and a number times a sum |
| S2 | constants fold, like terms collect |
| S3 | a cancelled term leaves its undefined parts |
| S4 | a sum of nothing, or of one term, collapses |
| S5 | adding 0 changes nothing |
| P1 | a product in a product is flattened, coefficients multiply |
| P2 | a number multiplies through a sum it stands alone with |
| P3 | a coefficient of 0 leaves undefined parts |
| P4 | factors of one base combine |
| P5 | a sum has its number taken out |
| P6 | a product of nothing, or of one factor, collapses |
| W1 | `b^1` and `b^0` |
| W2 | a number to a literal integer |
| W3 | a number to a fraction stays, `1` to a defined power is `1` |
| W4 | the whole part of an exponent is split off |
| W5 | a power of a power |
| W6 | a product to a literal integer distributes |
| W7 | a result too large is refused |
| U | undefined parts |
| KI KP KN KG KZ KD | known integer, positive, negative, nonnegative, nonzero, defined |
| O | the order |
| E | `same` |
| T | printing |
| B | substitution |
| R | refusals: *division by zero*, *only a symbol can be substituted for* |
| C | collection |
| F | calls |
| Y | the set of a symbol |

There are 33, so 561 pairs, each feature with itself included. In the first column `S1: S2 P1` is the two pairs S1
with S2 and S1 with P1. `rules` is S1 to U, and `K` the six questions.

Symbols in the cases: `x y z` are `Real`, `p q` `Positive`, `w` `Negative`, `g` `NonNegative`, `u v` `NonZero`,
`n` `Integer`, `k` `Natural`, `m` `PositiveInteger`. The tests use the names their helpers give the same sets: `b`,
`c`, `d`, `e`, `u`, `a`, `i`, `n` and `k` for `p`, `q`, `w`, `g`, `u`, `v`, `n`, `k` and `m`.

## Sums with sums

| Pairs | Case | Result |
|---|---|---|
| S1: S1 S2; S2: S2 | `3*(x + 2*y - 5) - (x + 6*y - 4)` | `2*x - 11` |
| S1: S3; S2: S3 | `(y/x + z) - (y/x - z)`; with `u` for `x` | `2*z + 0*x^(-1)`; `2*z` |
| S3: S3 S4 | `(1/x + 1/y) - (1/x + 1/y)`; with `u`, `p` | `0*x^(-1)*y^(-1)`; `0` |
| S1: S4; S2: S4; S4: S4 | `(x + 3) - 3`; `2*(x + y) - 2*y`; `((x + 7) - 7) - x` | `x`; `2*x`; `0` |
| S1: S5; S2: S5; S4: S5 | `(3/2 + x) + 0 + (-3/2)` | `x` |
| S3: S5; S5: S5 | `0 + y + (1/x - 1/x) + 0`; `0 + 0 + 0` | `y + 0*x^(-1)`; `0` |

## Sums with products

| Pairs | Case | Result |
|---|---|---|
| S1: P1 P2 | `y + 5*(1/5*(3*(x + 2)))` | `3*x + y + 6` |
| S2: P2; S4: P2 | `3*(x + 2) + 2*(x - 3)` | `5*x` |
| S1: P3; S2: P3 | `(x + 1) + 0*(y + 1/z) + 4` | `x + 0*z^(-1) + 5` |
| S3: P3 | `0*(1/x + y) + 5*z/x`; with `5*z/y` | `5*x^(-1)*z`; `5*y^(-1)*z + 0*x^(-1)` |
| S2: P4 | `x*x^2 + 2*x^3`; `x^2*x^(-1) + x` | `3*x^3`; `x^2*x^(-1) + x` |
| S1: P4 P5 P6; S4: P4 P5 P6; S2: P6; P2: P4 P5 P6; P4: P5; P5: P6 | `(4*x + 6)*u*u^(-1) - 4*x`; with `y` for `u` | `6`; `-4*x + 2*y*y^(-1)*(2*x + 3)` |
| S2: P5 | `(2*x + 2)*y - 2*(x + 1)*y + z` | `z` |
| S2: P1 | `2*(3*x) - 5*x` | `x` |
| S3: P1 P4 P6 | `(x*(1/x))*y - y*(x*x^(-1))`; with `u` for `x` | `0*x^(-1)`; `0` |
| S3: P5 | `(2/x + 2)*y - 2*(1/x + 1)*y` | `0*x^(-1)` |
| S3: P2 | `2*(1/x + y) - 2*y - 2/x` | `0*x^(-1)` |
| S4: P1 | `(x*y + 0)*(x*3)` | `3*x^2*y` |
| S4: P3; S5: P3 | `(0*z + 3*y)*y`; `(0/z + 3*y)*y` | `3*y^2`; `3*y*(y + 0*z^(-1))` |
| S5: P1 P2 P4 P5 P6 | 0 added to `(2*x + 2)*y*x^2*x^(-1)`, and to `3*(x + 1)` | what it was |

## Products with products

| Pairs | Case | Result |
|---|---|---|
| P1: P1 P4 | `(2*x)*((3*y)*(x*5))` | `30*x^2*y` |
| P1: P2; P2: P2 | `-3*(2*(x - 5/6))` | `-6*x + 5` |
| P1: P3 | `0*(x*(y*(1/z)))` | `0*z^(-1)` |
| P1: P5; P4: P5 | `(x*(2*y + 2))*((3*y + 3)*x)` | `6*x^2*(y + 1)^2` |
| P1: P6 | `(1/3*x)*3` | `x` |
| P2: P3 | `0*(3*(1/x + 2))`; `0*(3*(x + 2))` | `0*x^(-1)`; `0` |
| P3: P3 | `(0/x)*(0/y)*(0/x)` | `0*x^(-1)*y^(-1)` |
| P3: P4 | `0*x^2*x^(-3)`; with `u` | `0*x^(-1)`; `0` |
| P3: P5 | `0*(2/x + 4)*y` | `0*x^(-1)` |
| P3: P6 | `0*p`; `0*1/x` | `0`; `0*x^(-1)` |
| P4: P4 P6 | `p^(1/2)*p^(1/3)*p^(1/6)`; with `x` | `p`; `x^(1/2)*x^(1/3)*x^(1/6)` |
| P5: P5 | `(-2*x + 4)*(-3*x + 6)*(5*y - 10)` | `30*(x - 2)^2*(y - 2)` |
| P6: P6 | `u*u^(-1)*(p*p^(-1))` | `1` |

## Sums with powers

| Pairs | Case | Result |
|---|---|---|
| S1: W1; S2: W1; S4: W1 | `(x + y)^1 - (x + y) + z^0 + 3` | `4` |
| S3: W1 | `(1/x)^0 - (1/x)^0`; `(1/u)^0 - 1` | `0*x^(-1)`; `0` |
| S1: W2; S2: W2; P2: W2 | `(2/3)^(-2)*(x + 4) + 3/4*x` | `3*x + 9` |
| S3: W2; S4: W2 | `2^3/x - 8/x`; `x + 2^3 - 8` | `0*x^(-1)`; `x` |
| S1: W3; S2: W3; S4: W3 | `(4^(1/2) + x) + (4^(1/2) - x)`; `(4^(1/2) + x) - 4^(1/2)` | `2*4^(1/2)`; `x` |
| S3: W3 | `(-2)^(1/2) - (-2)^(1/2)`; with `2` | `0*(-2)^(1/2)`; `0` |
| S1: W4; S2: W4; S4: W4 | `(2^(5/2) + x) - (4*2^(1/2) - x)`; `2^(3/2) + 3*2^(1/2)` | `2*x`; `5*2^(1/2)` |
| S3: W4 | `2^(1/x + 1) - 2*2^(1/x)`; with `u` | `0*x^(-1)`; `0` |
| S1: W5; S4: W5 | `((p^(1/2))^2 + x) - p`; with `g` | `x`; `x - g + (g^(1/2))^2` |
| S2: W5 | `(x^2)^3 + 4*x^6` | `5*x^6` |
| S3: W5 | `(x^(-2))^3 - x^(-6)`; `(u^(-1))^(-1) - u`; `(x^(-1))^(-1) - x` | `0*x^(-1)`; `0`; `-x + (x^(-1))^(-1)` |
| S1: W6; S4: W6 | `(2*x)^2 - (4*x^2 - 3)` | `3` |
| S2: W6 | `(2*x*y)^3 - 5*x^3*y^3` | `3*x^3*y^3` |
| S3: W6 | `(y/x)^2 - y^2/x^2` | `0*x^(-1)` |
| S5: W1 W2 W3 W4 W5 W6 | 0 added to `7*(x^(-1))^0*(3*y)^2*(p^x)^y`, `2^(x + 5/2)*x`, `4^(1/2)` | `63*p^(x*y)*y^2*(x^(-1))^0`; `4*x*2^(x + 1/2)`; `4^(1/2)` |

## Products with powers

| Pairs | Case | Result |
|---|---|---|
| P1: W1; P4: W1; P6: W1 | `(x*y)^1*(p^(1/3)*p^(-1/3))*x`; with `x` for `p` | `x^2*y`; `x^2*x^(1/3)*x^(-1/3)*y` |
| P2: W1; P5: W1 | `3*(2*x + 2)^1`; `(2*x + 2)^1`; `(2/x + 2)^0` | `6*x + 6`; `2*x + 2`; `(x^(-1) + 1)^0` |
| P3: W1 | `(0*x)^0`; `(0/x)^0`; `0*(1/x)^0` | `1`; `(x^(-1))^0`; `0*x^(-1)` |
| P1: W2; P4: W2; P6: W2 | `3^2*(x*3^(-1))*3^(-1)` | `x` |
| P3: W2 | `0^3*x^(-1)`; `0^0*x^(-1)` | `0*x^(-1)`; `x^(-1)` |
| P5: W2 | `(6*x + 4)^(-2)`; `(-3*x + 6)^3` | `1/4*(3*x + 2)^(-2)`; `-27*(x - 2)^3` |
| P1: W3; P2: W3 | `2*(3*(2^(1/2)*(x + 1)))` | `6*(x + 1)*2^(1/2)` |
| P4: W3 | `2^(1/2)*2^(1/3)`; `(-2)^(1/2)*(-2)^(1/2)` | `2^(5/6)`; `((-2)^(1/2))^2` |
| P3: W3 | `0*2^(1/2)`; `0*(-2)^(1/2)` | `0`; `0*(-2)^(1/2)` |
| P5: W3 | `(2*x + 2)*2^(1/2)` | `2*(x + 1)*2^(1/2)` |
| P6: W3 | `1^(1/2)*x`; `1^(1/y)*x` | `x`; `x*1^(y^(-1))` |
| P1: W4; P4: W4 | `2^(3/2)*(x*2^(1/2))` | `4*x` |
| P2: W4; P6: W4 | `(2^(1/2)*(x + 1))*2^(1/2)` | `2*x + 2` |
| P3: W4 | `0*2^(1/x + 5/2)` | `0*x^(-1)` |
| P5: W4 | `(2*p + 2)^(3/2)`; `(p + 1)^(3/2)`; `(2*p + 2)^(-1/2)*(2*p + 2)^(1/2)` | `2*(p + 1)*(2*p + 2)^(1/2)`; `(p + 1)^(3/2)`; `1` |
| P1: W5; P4: W5 | `((x*y)^2)^3*x`; `(x^(-1))^(-1)*x^(-1)` | `x^7*y^6`; both stay |
| P2: W5; P6: W5 | `6*((p + 1)^(1/2))^2`; with `g^(1/2)` for `(p + 1)^(1/2)` | `6*p + 6`; `6*(g^(1/2))^2` |
| P3: W5 | `0*(x^(-1))^(-2)`; `0*(x^(-1))^2` | `0*(x^(-1))^(-1)`; `0*x^(-1)` |
| P5: W5 | `((-2*x - 2)^2)^3` | `64*(x + 1)^6` |
| P1: W6; P4: W6 | `(x*(2*y))^2*(x/y)` | `4*x^3*y^2*y^(-1)` |
| P2: W6 | `(2*(x + 1))^2` | `4*(x + 1)^2` |
| P3: W6 | `(0/x)^2` | `0*x^(-1)` |
| P5: W6 | `((2*x + 2)*y)^2` | `4*y^2*(x + 1)^2` |
| P6: W6 | `(u*x)^2*u^(-2)` | `x^2` |

## Powers with powers

| Pairs | Case | Result |
|---|---|---|
| W1: W1 W2 | `(x^1)^0`; `(7^1)^0`; `(0^0)^1`; `((1/x)^0)^0` | `1`; `1`; `1`; `(x^(-1))^0` |
| W1: W3 W4 | `(2^(3/2))^0`; `((-2)^(1/2))^0` | `1`; stays |
| W1: W5 | `(x^2)^0`; `(u^(-1))^0`; `(x^(-1))^0` | `1`; `1`; stays |
| W1: W6 | `(x*y)^0`; `(y/x)^0` | `1`; `(x^(-1))^0` |
| W2: W2 | `((-2/3)^3)^(-2)` | `729/64` |
| W2: W3 W5 | `(5^(1/3))^6` | `25` |
| W2: W4 W6; W4: W6 | `(2^(3/2))^3` | `16*2^(1/2)` |
| W2: W6 | `(-2/3*x)^(-3)` | `-27/8*x^(-3)` |
| W3: W3; W3: W4 | `4^(1/2)`; `4^(3/2)`; `4^(-1/2)`; `(1^(1/2))^(1/2)` | stays; `4*4^(1/2)`; `1/4*4^(1/2)`; `1` |
| W3: W5 | `(4^(1/2))^(1/2)`; `((-4)^(1/2))^(1/2)` | `4^(1/4)`; stays |
| W3: W6 | `(3*2^(1/2))^2` | `18` |
| W4: W4 W5 W6 | `(2^(x + 3/2))^2` | `8*2^(2*x)` |
| W5: W5 | `((x^2)^3)^2`; `((p^x)^y)^z`; `((x^(-1))^(-2))^3`; `((x^(-1))^(-1))^(-1)` | `x^12`; `p^(x*y*z)`; `(x^(-1))^(-6)`; stays |
| W5: W6 | `((x^2*y)^3)^2`; `(y/x)^(-1)` | `x^12*y^6`; `y^(-1)*(x^(-1))^(-1)` |
| W6: W6 | `((3*x)^2*y)^3` | `729*x^6*y^3` |

## Results too large

`H` is `10^30`.

| Pairs | Case | Result |
|---|---|---|
| W7: S1 S2 S3 S4 S5 P1 P2 P6 | what is refused is never an operand of these | cannot interact |
| W7: W1 | `2^(H*0)`; `(x^H)^0` | `1`; `1` |
| W7: W2 | `(-1)^(H + 1)`; `3^H` | `-1`; refused |
| W7: W3 | `1^(H + 1/2)` | `1` |
| W7: P3 U | `0*x^(-H)`; `0*2^H` | `0*x^(-1)`; refused |
| W7: P4 | `x^H*x^H`; `2^(x + H)*2^(-H)` | `x^(2*H)`; refused |
| W7: P5 | `(2*x + 2)^H`; `(x + 1)^H` | refused; stays |
| W7: W4 | `2^(H + 1/2)`; `p^(H + 1/2)` | refused; stays |
| W7: W5 | `(2^(1/2))^(2*H)`; `(x^H)^H` | refused; `x^(H^2)` |
| W7: W6 | `(2*x)^H`; `(-x)^H` | refused; `x^H` |
| W7: W7 | an operand already refused is not there for another to refuse | cannot interact |

## Undefined parts

| Pairs | Case | Result |
|---|---|---|
| U: S1 S2 S4 | `0*((1/x + y) + (3/x - 5))` | `0*x^(-1)` |
| U: S3 P3 U | `0*((1/x - 1/x) + (0/y)^3)` | `0*x^(-1)*y^(-1)` |
| U: S5 | `0*(1/x) + 0` | `0*x^(-1)` |
| U: P1 P4 | `0*((x*y)*(x^(-2)*x^(-3)))` | `0*x^(-1)` |
| U: P2 P5 P6 | `0*(2/x + 2)^(-3)`; `0*(2*(1/x + 1))` | `0*(x^(-1) + 1)^(-1)`; `0*x^(-1)` |
| U: W1 W2 | `0*(1/x)^0`; `0*(3^2*x^(-5))` | `0*x^(-1)`; `0*x^(-1)` |
| U: W3 W4 | `0*2^(1/x + 3/2)`; `0*(-2)^(1/x)` | `0*x^(-1)`; `0*(-2)^(x^(-1))` |
| U: W5 W6 | `0*((x^(-1))^(-4)*y)`; `0*(x*y)^(-2)` | `0*(x^(-1))^(-1)`; `0*x^(-1)*y^(-1)` |

## What is known

Each row gives every answer of the six that is known; the rest are not.

| Pairs | Case | Known |
|---|---|---|
| S1: K | `3*(k + 2) + (m - 1)` | integer, positive, nonnegative, nonzero, defined |
| S2: K | `1/2*n + 1/2*n`; `1/2*n` | integer, defined; defined |
| S3: K | `1 + (1/x - 1/x)`; `1 + (1/u - 1/u)` | none; all but negative |
| S4: K | `(p + x) - x` | positive, nonnegative, nonzero, defined |
| S5: K | `0 + w` | negative, nonzero, defined |
| P1: K | `(w*p)*(-2*w)`; `(w*p)*(-2*p)` | negative, nonzero, defined; positive, nonnegative, nonzero, defined |
| P2: K | `-2*(g + 1)`; `-2*(g - 1)` | negative, nonzero, defined; defined |
| P3: K | `0*w`; `0*x^(-1)` | integer, nonnegative, defined; none |
| P4: K | `u*u`; `x*x`; `u*u^2` | positive, nonnegative, nonzero, defined; nonnegative, defined; nonzero, defined |
| P5: K | `(-w + 1)^3`; `(-2*g - 2)*w` | positive, nonnegative, nonzero, defined, both |
| P6: K | `1/2*(2*m)` | integer, positive, nonnegative, nonzero, defined |
| W1: K | `x^0`; `log(x)^0` | all but negative; none |
| W2: K | `w*(-3)^3`; `(1/2)^2*n` | positive, nonnegative, nonzero, defined; defined |
| W3: K | `4^(1/2)`; `(-4)^(1/2)` | positive, nonnegative, nonzero, defined; none |
| W4: K | `2^(n + 1)`; `-2^(x + 3/2)` | positive, nonnegative, nonzero, defined; negative, nonzero, defined |
| W5: K | `(u^(-1))^2`; `(x^(-1))^2` | positive, nonnegative, nonzero, defined; none |
| W6: K | `(w*n)^2`; `(-w*m)^3` | nonnegative, defined; positive, nonnegative, nonzero, defined |
| W7: K | a refusal leaves nothing to ask about | cannot interact |
| U: K | `0*x^(-1) + p`; `0*u^(-1) + p` | none; positive, nonnegative, nonzero, defined |
| K: K | known positive carries nonnegative and nonzero; positive or negative carries nonzero; every answer carries defined; positive and negative, or negative and nonnegative, are never both known | generated |

## The order, `same` and printing

| Pairs | Case | Result |
|---|---|---|
| O: rules | tested by every case in the tables above, each built in other orders and groupings | one result |
| O: P4 | `x^(-1)*x^(1/3)*x^2`; `x^(1/2)*x*x^y`; `v^(1/2)*v^2*v^(-1/3)*v^3`: factors that stay beside each other are in order | `x^2*x^(1/3)*x^(-1)`; `x^y*x*x^(1/2)`; `v^5*v^(1/2)*v^(-1/3)` |
| O: K | the answers for `-w`, `g`, `2` added, and for `w`, `-3`, `p` multiplied, in every order | one set of answers |
| O: O | terms in a sum that is a factor in a term in a sum: `z*(b + a)^2 + a*(z + y)^3`; `(x + x*f(x) + x*f(y)*f(x))^2` | `a*(y + z)^3 + z*(a + b)^2`; `(x*f(x)*f(y) + x*f(x) + x)^2` |
| O: E | neither of two is before the other exactly when they are the same | generated |
| O: T | `1 + 1/x + x^y + f(x) + x^2*y + (x + 1)^5` | `x^2*y + x^y + f(x) + (x + 1)^5 + x^(-1) + 1` |
| E: rules | tested by every case, each compared with its result written out part by part | same |
| E: K | expressions that are the same have the same answers, being one structure | cannot interact |
| E: E T | `same` is reflexive, symmetric and transitive; expressions that are the same print the same, and different ones differently except for one name in two sets | generated |
| T: rules | tested by every case, each compared with its result as text | equal |
| T: K | printing reads no answer | cannot interact |
| T: T | a bracket inside a bracket: `(-(x + 1)^(-1/2))^y`, `((-1/2)^x)^(y^z)`, `(x^(-y))^(1/2)` | each as written, `-(x + 1)^(-1/2)` in brackets |

## Substitution

| Pairs | Case | Result |
|---|---|---|
| B: S1 | `2*x + y`, `x` is `y + 3` | `3*y + 6` |
| B: S2 | `3*x + 2*y`, `y` is `x` | `5*x` |
| B: S3 | `1/x - 1/y + z`, `y` is `x` | `z + 0*x^(-1)` |
| B: S4 S5 | `x + y`, `y` is `0` | `x` |
| B: P1 | `x*y`, `y` is `3*x*z` | `3*x^2*z` |
| B: P2 | `x*(y + 1)`, `x` is `4`; is `z` | `4*y + 4`; `z*(y + 1)` |
| B: P3 | `x*y^(-1)*z`, `x` is `0` | `0*y^(-1)` |
| B: P4 | `x^2*y^(-1)`, `y` is `x`; then `x` is `u` | `x^2*x^(-1)`; `u` |
| B: P5 | `y*(x + 2)`, `x` is `-4*z` | `-2*y*(2*z - 1)` |
| B: P6 | `x*y`, `x` is `1` | `y` |
| B: W1 | `x^y`, `y` is `1`; is `0` | `x`; `1` |
| B: W2 | `x^(-3)`, `x` is `-2/3` | `-27/8` |
| B: W3 | `x^(1/2)`, `x` is `-4`; is `1` | `(-4)^(1/2)`; `1` |
| B: W4 | `2^(x + y)`, `y` is `5/2` | `4*2^(x + 1/2)` |
| B: W5 | `(x^y)^3`, `y` is `-2`; is `1/2` | `x^(-6)`; `(x^(1/2))^3` |
| B: W6 | `(x + y)^2`, `y` is `2*x` | `9*x^2` |
| B: W7 | `2^x`, `x` is `H` | refused, and `2^x` as it was |
| B: U | `0*x^y`, `y` is `-4`; `0*log(x)`, `x` is `p` | `0*x^(-1)`; `0` |
| B: K | `x^3 + 1`, `x` is `p`; is `y` | from defined to positive; defined |
| B: O | `a + b*c`, `a` is `z^5`, `b` is `y` | `z^5 + c*y`, sorted again |
| B: E | `x` for `x` gives the same expression | same |
| B: T | `x^2`, `x` is `-y - 1`; `2^x`, `x` is `-1/2*y` | `(y + 1)^2`; `2^(-1/2*y)` |
| B: B | `x*y`, `x` is `x + 1`; `x + 2*y`, `x` is `y` and then `y` is `x` | `y*(x + 1)`; `3*x` |

## Refusals

| Pairs | Case | Result |
|---|---|---|
| R: S1 S2 S4 | `((x + 2) - (x + 2))^(-1)` | *division by zero* |
| R: S3 W6 U | `(1/x - 1/x)^(-2)` | *division by zero* |
| R: S5 W1 | `(0 + 0)^(-1)`; `0^0` | *division by zero*; `1` |
| R: P1 P3 P6 | `(x*(0*y))^(-1)`; `0*0^(-1)` | *division by zero*, both |
| R: P2 P5 | `(2*(x + 1) - 2*x - 2)^(-3)` | *division by zero* |
| R: P4 | `(x*x - x^2)^(-1)`; `(x*x - x)^(-1)` | *division by zero*; stays |
| R: W2 W3 W4 | `0^(-3/2)`; `0^(x - 3/2)` | *division by zero*; stays |
| R: W5 | `(0^n)^(-1)`; `(0^2)^(-1)` | stays; *division by zero* |
| R: W7 | `0^(-H)`; `0^H` | *division by zero*; `0` |
| R: K | a refusal leaves nothing to ask about | cannot interact |
| R: O | `x`, `-x`, `0^(-1)` in any order: the refusal is of the operand, before any order | cannot interact |
| R: E T | a refusal is not an expression to compare or print | cannot interact |
| R: B | `1/(x - y)`, `x` is `y`; `subst` for `x + 1` | *division by zero*; *only a symbol can be substituted for*; the expression as it was |
| R: R | the first refusal ends the building, so there is no second | cannot interact |

## Calls

| Pairs | Case | Result |
|---|---|---|
| F: S1 S2 S4 | `(f(x + 1) + 2) + (f(1 + x) - 2)` | `2*f(x + 1)` |
| F: S3 U | `f(x) - f(x)`; `sin(x) - sin(x)`; `0*sin(1/x)` | `0*f(x)`; `0`; `0*sin(x^(-1))` |
| F: S5 | `f(x + 0) + 0` | `f(x)` |
| F: P1 P4 P6 | `(sin(x)*f(y))*sin(x)`; `f(x)^2*f(x)^(-1)` | `f(y)*sin(x)^2`; both stay |
| F: P2 P5 | `(2*f(x) + 4)*y`; `2*(f(x) + 2)` | `2*y*(f(x) + 2)`; `2*f(x) + 4` |
| F: P3 | `0*f(x)*sin(y)*f(x)^(-3)` | `0*f(x)*f(x)^(-1)` |
| F: W1 | `log(p)^0`; `log(x)^0` | `1`; stays |
| F: W2 W3 | `f(2^3)`; `f(4^(1/2))` | `f(8)`; `f(4^(1/2))` |
| F: W4 | `2^(f(x) + 3/2)` | `2*2^(f(x) + 1/2)` |
| F: W5 | `(f(x)^2)^3`; `(f(x)^(-1))^(-1)` | `f(x)^6`; stays |
| F: W6 | `(2*f(x)*y)^3` | `8*y^3*f(x)^3` |
| F: W7 | `f(2^H)` is never built | cannot interact |
| F: K | `sin(x)^2 + 1`; `log(p)`; `log(g)`; `sqrt(g)`; `sqrt(x)`; `log(p, p)` | positive, nonnegative, nonzero, defined; defined; none; defined; none; none |
| F: O | `f(y) + f(x, y) + f(x) + e(z)` | `e(z) + f(x) + f(x, y) + f(y)` |
| F: E | `f(x, y)`, `f(y, x)`, `f(x)`, `g(x, y)`, and the symbol `f` | all different |
| F: T | `f()`; `f(-x, (x + 1)^2, 1/2)`; `f(x)^(-1)` | as written |
| F: B | `f(x, y*x)`, `x` is `3` | `f(3, 3*y)` |
| F: R | `f(1/0)` is never built | cannot interact |
| F: F | `f(f(y + x), f(x + y))` | `f(f(x + y), f(x + y))` |

## Sets of symbols

| Pairs | Case | Result |
|---|---|---|
| Y: S1 S4 S5 P1 P2 P5 P6 | none of these asks what is known | cannot interact |
| Y: W2 W7 | these are of numbers | cannot interact |
| Y: S2 | `x` in `Real` plus `x` in `Positive` | two terms, `x + x` |
| Y: S3 P3 P4 U | `0*s^(-1)`, `s^2*s^(-1)`, `s^(1/2)*s^(1/2)`, `s^z*s^z`, `s^n*s^(2*n)`, `s^n*s^(-n)` for `s` in each of the eight sets | `0`, `s` for `NonZero Positive Negative PositiveInteger`, else both stay; `s`, `s^(2*z)` for `Positive PositiveInteger`, else a square; `s^(3*n)` for all; `1` for the same two, else both stay |
| Y: W1 W5 | `(s^(-1))^0`, `(s^(-1))^(-1)`, `(s^(1/2))^2` for each set | `1`, `s` for the same four; `s` for the two; else they stay |
| Y: W3 | `1^s` for each set | `1` |
| Y: W4 | `(2*s)^(3/2)` for each set | `2*s*(2*s)^(1/2)` for the two; else stays |
| Y: W6 | `(s*y)^3` for each set | `s^3*y^3` |
| Y: K | the six answers for `s`, `-s`, `s^2`, `s^(-1)`, `s + 1` for each set | from the rules |
| Y: O | `x` in all eight sets, added in any order | in the order of the table of sets |
| Y: E T | `x` in two sets | different, and prints the same: the one unavoidable case |
| Y: B | `x + x` with one of each set, one replaced by `3*y` | `x + 3*y` |
| Y: R | `(s - s)^(-1)` for each set | *division by zero* |
| Y: F | `log(s)`, `sqrt(s)`, `sin(s)`, `f(s)` for each set | `log` defined for the two, `sqrt` for those, `NonNegative` and `Natural`, `sin` always, `f` never |
| Y: Y | `x` times `x`, of two sets, one positive | two factors |

## Collection

| Pairs | Case | Result |
|---|---|---|
| C: rules K O E T B R C F Y | an expression that uses every rule is built with a collection after each step, beside one built without; its answers, its order, its text, a substitution in it and what is left after a refusal are the same, and collecting twice does no more | same |

## Where three rules meet

The tests are those of `pairs_uses_tests.sysl` whose names begin with `three rules`.

| Rules | Case | Result |
|---|---|---|
| P2 P5 W6 | `(2*(3*x + 3))^2*y` | `36*y*(x + 1)^2` |
| P5 W6 P4 | `((4*x + 4)*y)^(-1)*(2*x + 2)^(-2)` | `1/16*y^(-1)*(x + 1)^(-3)` |
| P3 S1 W6 | `(0*(1/x + 1/y) + 3)^2*z` | `9*z*(0*x^(-1)*y^(-1) + 1)^2` |
| S3 P5 W2 | `(-3/x + 0*log(y))^3`: the sign is that of the first term whose coefficient is not 0 | `-27*(0*log(y) + x^(-1))^3` |
| P5 W4 P4 | `(2*p + 2)^(-1/2)*(2*p + 2)^(1/2)*(p + 1)` | `p + 1` |
| W4 P4 P2 | `2^(1/2)*(x + 1)*2^(1/2)` | `2*x + 2` |
| P4 W5 P6 | `(u^2)^(1/2)*u^3*(u^2)^(1/2)`; with `x` | `u^5`; `x^3*((x^2)^(1/2))^2` |
| P4 W6 P5 | `(p*q)^(1/2)*(p*q)^(3/2)*(2*p + 2*q)` | `2*p^2*q^2*(p + q)` |
| W4 with a negative number | `(-w + 1)^(3/2)` | `-(-w + 1)^(1/2)*(w - 1)` |
| W4 P4 U | `0*(2^(1/x - 1/2)*2^(-1/x))` | `0*x^(-1)` |
| W5 before W4, P5 | `(p^x)^(y + 3/2)`; `(u^2)^(y + 3/2)` | `p^(1/2*x*(2*y + 3))`; `u^2*(u^2)^(y + 1/2)` |
| W4 S4 P4 | `2^(x + 3/2)*2^(1/2 - x)` | `4` |

## Equal factors

Equal factors made one power (Products 4), and known integer exponents that are positive multiples, against every
feature. The tests are those of `pairs_equal_tests.sysl`, named `equal factors:` and the first column.

| With | Case | Result |
|---|---|---|
| S1 S2 S4 | `y^z*y^z + 2*(y^z)^2`; `3*(x^n*x^n - 5) - x^(2*n)`; `(y^z*y^z + 3) - 3`; `y^z*y^z + y^z` | `3*(y^z)^2`; `2*x^(2*n) - 15`; `(y^z)^2`; stays a sum |
| S3 | `y^z*y^z - (y^z)^2`; `x^n*x^n - x^(2*n)`, alone, with `7*x^n`, with `7*x^(-n)`; with `v` | `0*y^z`; `0*x^n`; `7*x^n`; `7*x^(-n) + 0*x^n`; `0` |
| S5 | `y^z*y^z + 0` | `(y^z)^2` |
| P1 | `(-2*y^z)*(3*(x*y^z))` | `-6*x*(y^z)^2` |
| P2 P5 | `3*(x + 1)*(y^z*y^z)`; `(2*x + 2)^y*(2*x + 2)^y*(3*x + 3)`; `(2*x + 2)^y*(x + 1)^y` | `3*(x + 1)*(y^z)^2`; `3*(x + 1)*((2*x + 2)^y)^2`; stays |
| P3 U | `0*y^z*y^z`; `0*x^n*x^(2*n)`; `0*x^n*x^(-2*n)`; `0*(x^(2*n) + 1/x + x^(5*n))`; `0*(y^z*y^z + 1/x)^3`; `0*(y^z)^(-3)*(y^z)^(-4)` | `0*y^z`; `0*x^n`; `0*x^(-n)*x^n`; `0*x^n*x^(-1)`; `0*x^(-1)*y^z`; `0*(y^z)^(-1)` |
| P4 | `x^(1/2)*x^2*x^n*x^(1/2)*x^n*x^5`; `x^(1/2)*x*x^(3/2)` | `x^(2*n)*x^7*(x^(1/2))^2`; stays |
| P6 | equal factors not known to combine otherwise never come to 1 or to nothing | cannot interact |
| W1 | `(y^z*y^z)^1`, `^0`; `(p^z*p^z)^0` | `(y^z)^2`; `(y^z)^0`; `1` |
| W2 W3 W4 | `(-3)^x*(-3)^2*(-3)^x`, and with `3`; `(-2)^(3/2)` twice, and `2^(3/2)` | `9*((-3)^x)^2`, `9*3^(2*x)`; `((-2)^(3/2))^2`, `8` |
| W5 | `y^z*y^z` to the `3`, `-1`, `1/2`, and to the `x` twice; `(x^n*x^n)^2` | `(y^z)^6`, `(y^z)^(-2)`, `((y^z)^2)^(1/2)`, `(((y^z)^2)^x)^2`; `x^(4*n)` |
| W6 | `(y^z*x)^2*y^z`; `(x^n*y)^3*x^(-n)`; `(x*y)^z*(x*y)^z` | `x^2*(y^z)^3`; `x^(-n)*x^(3*n)*y^3`; `((x*y)^z)^2` |
| W7 | `(y^z)^H*(y^z)^H`; `(3^(1/2)*y^z)^H` | `(y^z)^(2*H)`; refused |
| K | `y^z*y^z`; `x^n*x^n`; `v^n*v^n`; `p^z*p^z` | nothing; nothing; nonzero, defined; positive, nonnegative, nonzero, defined |
| O E T | `y^z*y^(1/2)*x*y^z*y^2`; `-(y^z*y^z)/3`; `y^z*y^z` beside `(y^z)^2`, `y^(2*z)` and `y^z` | `x*y^2*y^(1/2)*(y^z)^2`; `-1/3*(y^z)^2`; the same as the first only |
| B | `y^z*y^z` with `p` and `x^(-1)` for `y`, and `n`, `-3` and `1/2` for `z`; `y^z*y^x*3`, `x` is `z`; `(x + y^z)*(x + y^z)`, `x` is `0`; `y^n*y^(3*j)`, `j` is `n`, and `-n`; `x^n*x^(2*n)`, `x` is `-2` | `p^(2*z)`, `((x^(-1))^z)^2`, `y^(2*n)`, `y^(-6)`, `(y^(1/2))^2`; `3*(y^z)^2`; `(y^z)^2`; `y^(4*n)`, `y^(-3*n)*y^n`; `(-2)^(3*n)` |
| R | `(y^z*y^z - (y^z)^2)^(-1)`; `y^(-1/2)*y^(-1/2)` and `y^(1/2)*y^(1/2)`, `y` is `0` | *division by zero*, twice; `(0^(1/2))^2` |
| C | an expression built with a collection after each step, among generated ones | tested by `generated trees: collecting between every two steps` |
| F | `f(x)^y*f(x)^y*f(x)`; `f(y^z*y^z)*f((y^z)^2)`; `f(x)^y*f(z)^y` | `f(x)*(f(x)^y)^2`; `f((y^z)^2)^2`; stays |
| Y | each of the eight sets | tested by `pair Y: S3 P3 P4 U` |

More cases, worked out apart from these, are the rows Q1 to Q24 of
[`matching-interactions.md`](matching-interactions.md): cancelling beside a power of `y^z` with another exponent, known
integer exponents of `y^z`, its power to 0, and bases known to be nonzero.

## Generated

| Property | How |
|---|---|
| any order, any grouping | sums, products, powers and calls nested, symbols of every set |
| built again from its own parts | the same expression |
| the value | that of the tree, at ten points |
| substituting and building | the value of building the tree after substituting in it, for values known to be in the symbol's set; the same structure too, but for the four shapes below |
| two substitutions | agree in either order when neither value holds the other symbol, but for the same four |
| equal factors | no product has one twice |
| what is known | never false at exact points of the symbols' sets |
| the order | antisymmetric, transitive, equal exactly when `same` |
| printed text | differs for different expressions |
| collecting | changes nothing |

Four things have more than one form, and which one is reached depends on what was known when. The smallest examples
are the test `subst: the structure may differ from that of the replaced tree`:

| Written | Put in | Substituted in the expression | Built from the replaced tree |
|---|---|---|---|
| `(p^2)^(1/2)` | `2*p` for `p` | `2*p` | `(4*p^2)^(1/2)` |
| `(0*v^(1/z))^0` | `p` for `v` | `p^(0*z^(-1))` | `(z^(-1))^0` |
| `p^(1/z)*p^(1/2)` | `1` for `p` | `1^(z^(-1) + 1/2)` | `1^(z^(-1))` |
| `(x^(-1)*y^(-1))^(-1)` | `x` for `y` | `(x^(-1))^(-2)` | `(x^(-2))^(-1)` |
