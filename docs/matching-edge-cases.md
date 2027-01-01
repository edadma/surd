# Edge cases of matching

Step 2 of [`testing.md`](testing.md) for [`matching.md`](matching.md): each rule at its limits, written from the
specification alone. Interactions between rules are step 3 and have a list of their own.

Each table is headed by the file its tests are in, and the last column names the test. Unless a case says otherwise
`x`, `y`, `z`, `w` are `Real`, `n` and `m` are `Integer`, `b` and `c` are `Positive`, and `f`, `g`, `h` are functions
about which nothing is known. **"None" means no answer and no refusal. Every list of answers is complete and in order.**
An answer is written `hole = value`, then `leaves` and `times` where a rule set would have something left over or a
multiple. "Whole" is matching as `match` does, "part" as a rule set does; whole where neither is said.

## Patterns: `match_edge_pattern_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| a hole alone | `?a` against each of `0`, `1`, `-1`, `-5/3`, `2^70`, `x`, `x - 3`, `-2*x*y`, `f(x)`, `x^(-1)`, `0*x^(-1)` | `a` is the whole, once | `aHoleAloneMatchesAnythingOnce` |
| no holes | `x` against `x` | one answer with no holes | `aPatternWithNoHoles` |
| no holes | `x` against `y`, `-x`, `x^2`, `f(x)`, and `x` of another set | none | `aPatternWithNoHoles` |
| no holes | `0`, `1`, `-7/2`, `2^64` against itself, and against the nearest other numbers | once; none | `aNumberMatchesOnlyItself` |
| no holes | `x + 3*y - 2` against itself; with one term fewer, one more, another constant, another coefficient | once; none | `aFixedSumMustBeAllThere` |
| no holes | `2*x*y^2` against itself; against `x*y^2`, `4*x*y^2`, `2*x*y`, `2*x*y^3`, `2*x*y^2*z`, `-2*x*y^2` | once; none | `aFixedProductMustBeAllThere` |
| no holes | `f()` against `f()`, `g()`, `f(x)` | once; none; none | `aCallOfNoArguments` |
| function holes | `?f()` against `f()`, `f(x)`, `x` | `f`; none; none | `aCallOfNoArguments` |
| arguments | `f(?a, ?b)` against `f(x)`, `f(x, y)`, `f(x, y, z)`, `f(y, x)` | none; `a = x, b = y`; none; `a = y, b = x` | `asManyArgumentsAndNoOthers` |
| function holes | `?f(?a, ?b)` against `g(x, 3)`, `g(x)`, `g(x, 3, 3)` | `f = g, a = x, b = 3`; none; none | `asManyArgumentsAndNoOthers` |
| function holes | `h(?f(x), ?f(y), ?f(z))` against `h(g(x), g(y), g(z))`, and with each `g` in turn an `f` | `f = g`; none three times | `aFunctionHoleUsedThreeTimes` |
| same hole | `f(?a, ?a, ?a)` against `f(x, x, x)`, and with each argument in turn `y` | `a = x`; none three times | `aHoleUsedThreeTimes` |
| same hole | `f(?a, ?a)` against `f(x, x)` with `x` in `Real` and in `Positive` | none | `aHoleUsedTwiceIsTheSameStructure` |
| same hole | `f(?a, ?a)` against `f(2^64, 2^64)`, `f(2^64, 2^64 + 1)`, `f(-1, 1)`, `f(x^2*x^(-1), x)` | `2^64`; none; none; none | `aHoleUsedTwiceIsTheSameStructure` |
| lost holes | `?a - ?a`, `0*?a`, `?a^0` | refused: *the pattern does not depend on ?a* | `aLostHoleIsNamed` |
| lost holes | `0*(?b + ?a)`, and `0*(?a + ?b)` | refused, naming `?b`; `?a` | `aLostHoleIsNamed` |
| lost holes | `?a - ?a + ?b`; `?a - ?a + ?a`; `?a*(?b - ?b)` | names `?a`; accepted as `?a`; names `?a` | `aLostHoleIsNamed` |
| lost holes | `1/?a - 1/?a` is `0*?a^(-1)`: against `0*x^(-1)`, `x^(-1)`, `0` | `a = x`; none; none | `aHoleKeptWithANumberOfZero` |
| one name, two kinds | `?f(?f)`, `?f(x) + ?f`, `?f + ?f(x)` | refused: *?f stands for a function and for a value* | `oneNameForTwoKinds` |
| refused names | `f(x, ?)` with a symbol named `?`, `?a`, `?a` deep in a product in a call; a function named `?g` | refused: *only a hole may be called* and the name | `onlyAHoleMayHaveSuchAName` |
| refused names | symbols named `a?`, empty, ` ?a` | accepted, matching themselves only | `onlyAHoleMayHaveSuchAName` |
| names | holes named `a`, `ab`, `abc`, empty, `α`, `名`, and one of 10000 letters, in `f(...)` in that order against seven different values | each its own value, listed in the order written | `holesWithAwkwardNames` |
| names | `f(?ab, ?a, ?ab)` against `f(x, y, x)`, `f(x, x, y)` | `ab = x, a = y`; none | `holesWithAwkwardNames` |
| names | a hole `a` beside a symbol `a`: `a + ?a` against `a + x`, `x + y` | `a = x`; none | `aHoleIsNotTheSymbolOfItsName` |
| built first | `?a + ?a + ?a` against `6*x`, `3`, `2*x`, `-3*x` | `2*x`; `1`; none; none | `aPatternIsBuiltFirst` |
| built first | `?a*?a*?a` against `8*x^3`, `-8*x^3`, `27` | `2*x`; `-2*x`; none | `aPatternIsBuiltFirst` |
| filled parts | `f(?a, ?b, ?a + ?b)` against `f(x, y, x + y)`, `f(x, 0, x)`, `f(2, 3, 5)`, `f(x, -x, 0)`, `f(x, y, x - y)`, `f(x, 0, 0)` | the first two arguments four times; none; none | `aFilledPartStandsForWhatItBuilds` |
| filled parts | `f(?a, 1/?a)` against `f(2, 1/2)`, `f(0, 0)`, `f(0, 1)`, `f(2, 2)` | `2`; none three times | `aFilledPartThatBuildsNothing` |
| filled parts | `f(?a, ?b, ?a^?b)` against `f(2, 3, 8)`, `f(0, -1, 0)`, `f(2, 2^70, x)` (too large to build) | `2, 3`; none; none | `aFilledPartThatBuildsNothing` |
| filled parts | `f(?a, f(?a, f(?a, ?a)))` against `f(x, f(x, f(x, x)))`, and with the last argument `y` | `x`; none | `aHoleFilledAtSeveralDepths` |

## Sets and conditions: `match_edge_known_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| sets | `?a: S` for all eight sets, against `0`, `1`, `-1`, `1/2`, `2^64`, `x`, `n`, `b`, `x^(-1)`, a `NonZero` and a `NonNegative` symbol | the value where known: `Real` all but `x^(-1)`; `NonZero` `1 -1 1/2 2^64 b` and its symbol; `Positive` `1 1/2 2^64 b`; `Negative` `-1`; `NonNegative` `0 1 1/2 2^64 b` and its symbol; `Integer` `0 1 -1 2^64 n`; `Natural` `0 1 2^64`; `PositiveInteger` `1 2^64` | `everySetAtItsLimits` |
| two sets | `f(?a: Integer, ?a: Positive)` against `f(3, 3)`, `f(-3, -3)`, `f(1/2, 1/2)`, `f(0, 0)` | `3`; none three times | `twoSetsOnOneHole` |
| two sets | `f(?a, ?a: Integer)` and `f(?a: Integer, ?a)` against `f(1/2, 1/2)`, `f(-4, -4)` | none; `-4`, both ways | `aSetAtOneUseHoldsAtEveryUse` |
| two sets | `(?a: Integer) + (?a: Positive)` against `6`, `6*x`, `-6`, `3` | `3`; none three times | `aSetAtOneUseHoldsAtEveryUse` |
| sets, one piece each | `(?a: Positive) + (?b: Positive)` against `b + 3`, `b + c + 3`, `b - 3`, `b` | `b, 3` then `3, b`; none; none; none | `holesWithSetsTakeOnePieceEach` |
| a set and the rest | `?r + (?k: Integer)` against `n + x + 3` | `k = n, r = x + 3`; `k = 3, r = n + x` | `aHoleWithASetAndTheRest` |
| a set and the rest | the same against `x + 3*y + 1/2` | none | `aHoleWithASetAndTheRest` |
| a set and the rest | `?r*(?k: Integer)` against `6*x`, `3/2*n*x`, `-x*y`, `x*y` | `k = 6, r = x`; `k = n, r = 3/2*x`; `k = -1, r = x*y`; none | `aSetInAProduct` |
| after the number | `2*(?a: Integer)` against `6`, `6*n`, `6*x`, `4*n + 2` | `3`; `3*n`; none; `2*n + 1` | `aSetIsAskedOfWhatIsLeft` |
| after the number | `1/2*(?a: Integer)` against `3/2`, `1/2*n`, `1/2*x` | `3`; `n`; none | `aSetIsAskedOfWhatIsLeft` |
| roots | `(?a: Positive)^2` against `4*b^2`, `x^2`, `b^4` | `2*b`; none; `b^2` | `aSetIsAskedOfARoot` |
| denominators | `?a/(?d: Integer)` against `1/3*x`, `x*n^(-1)`, `1/3*x*n^(-1)`, `x*y^(-1)`, `1/3*x*y^(-1)` | `d = 3`; `d = n`; `d = 3*n`; none; none; each with `a = x` | `aSetOnADenominator` |
| denominators | `?a/((?d: Integer)*?e)` and `?a/(?d*(?e: Integer))` against `1/2*x*y^(-1)` | `d = 2, e = y`; `d = y, e = 2` | `aSetOnADenominator` |
| filled parts | `f(?a) + (?a: Integer)` against `f(3) + 3`, `f(x) + x`, `f(n) + n` | `3`; none; `n` | `aSetOnAFilledPart` |
| conditions | `?u + ?v` against `x + y + z` when never known | none, having been asked about all three answers in order | `aConditionNeverKnown` |
| conditions | the same, known only where `u` is `z` | `u = z, v = x + y`, and no more | `aConditionKnownOnlyForTheLast` |
| conditions | `f(?a when A, ?b when B)`, the first, the second, both, neither known | an answer only where both are; `A` asked before `B` | `severalConditionsInOrder` |
| conditions | one that builds, collects, and runs another match to its end | the same answers as without | `aConditionThatWorks` |
| conditions | on the parts of a pattern that does not match | never asked | `aConditionIsNotAskedTooSoon` |

## Sums: `match_edge_sum_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| only a sum | `?u + ?v` against `x`, `5`, `0`, `-2*x*y`, `x^2`, `f(x)` | none | `aSumPatternMatchesOnlyASum` |
| exactly enough | `?u + ?v` against `x + y`; `x - 1/2` | `x, y` then `y, x`; `x, -1/2` then `-1/2, x` | `twoHolesAndTwoPieces` |
| one too few | `?u + ?v + ?w` against `x + y` | none | `threeHoles` |
| exactly enough | `?u + ?v + ?w` against `x + y + z` | `xyz xzy yxz yzx zxy zyx` | `threeHoles` |
| one too many | the same against `x + y + z - 7` | `x, y, z - 7`; `x, z, y - 7`; `x, -7, y + z`; `y, x, z - 7`; `y, z, x - 7`; `y, -7, x + z`; `z, x, y - 7`; `z, y, x - 7`; `z, -7, x + y`; `-7, x, y + z`; `-7, y, x + z`; `-7, z, x + y` | `threeHoles` |
| coefficient 0 | `?u + ?v` against `x + 0*y^(-1)` | `x, 0*y^(-1)` then `0*y^(-1), x` | `aTermWithANumberOfZero` |
| a fixed constant | `?a + 3` against `x + 3`, `x + y + 3`, `3`, `x + 4`, `x + 6`, `x - 3`, `x`, `5` | `x`; `x + y`; none six times | `aFixedConstant` |
| a fixed constant | `?a + 2^64` against `x + 2^64`, `x + 2^64 + 1` | `x`; none | `aFixedConstant` |
| fixed terms | `x + ?r` against `x`, `-x + y`, `1/2*x + y`, `x^2 + y`, `x - y + 2` | none four times; `-y + 2` | `aFixedTerm` |
| filled by another | `f(?a) + ?a + ?r` against `f(x + 3) + x + y + 3` | `a = x + 3, r = y` | `aFilledPartOfSeveralPieces` |
| filled by another | the same against `f(x + 3) + x + 3`, `f(x + 3) + x + 5 + y`, `f(x + 3) + y + 3`, `f(0) + x + y` | none | `aFilledPartOfSeveralPieces` |
| filled by another | `f(?a) + ?a` against `f(x) + f(f(x))` | `a = f(x)` | `aFilledPartThatIsAShape` |
| one piece each | `f(?a) + f(?b)` against `f(x)`, `2*f(x)`, `f(x) + f(y)`, `f(x) + f(y) + f(z)` | none; none; `x, y` then `y, x`; none | `shapesTakeOnePieceEach` |
| the same piece twice | `f(?a) + g(?a)` against `f(x) + g(y)`, `f(y) + g(y)` | none; `y` | `shapesTakeOnePieceEach` |
| order | `?c + ?b + ?a` against `z + y + x` | `c, b, a` are `xyz xzy yxz yzx zxy zyx` | `theOrderWritten` |
| order | `?b + ?a + ?b` against `2*x + 2*y` | `b = x, a = 2*y`; `b = y, a = 2*x` | `theOrderWritten` |

## Numbers in front: `match_edge_number_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| numbers | `2*?a` against `6`, `2`, `0`, `-6`, `5`, `3/2`, `1` | `3`; `1`; none five times | `aNumberOverANumber` |
| numbers | `1/2*?a` against `3`, `1/2`, `1/3`, `0`, `-1/2` | `6`; `1`; none three times | `aNumberOverANumber` |
| 1 and -1 | `-?a` against `-5/3`, `5/3`, `0`, `-1`, `1` | `5/3`; none; none; `1`; none | `minusOneTakesAnyFraction` |
| fractions | `2/3*?a` against `4/3*x`, `2/3*x`, `2*x`, `x`, `1/3*x`, `-2/3*x` | `2*x`; `x`; `3*x`; none three times | `aFractionInFront` |
| negative | `-2*?a` against `-6*x`, `6*x`, `-x`, `-2*x` | `3*x`; none; none; `x` | `aNegativeNumberInFront` |
| large | `2^70*?a` against `3*2^70*x`, `2^70*x`, `2^69*x`, `(2^70 + 1)*x` | `3*x`; `x`; none; none | `aNumberPast64BitsInFront` |
| sums | `2*?a` against `6*x - 4*y + 8`, `-6*x + 4`, `6*x + 3*y`, `6*x + 5`, `2*x - 2^65` | `3*x - 2*y + 4`; none three times; `x - 2^64` | `aNumberOverEveryTerm` |
| sums | `-?a` against `-1/2*x + 3`, `1/2*x - 3` | `1/2*x - 3`; none | `aNumberOverEveryTerm` |
| sums | `1/2*?a` against `1/2*x + 3`, `1/2*x + 1/3` | `x + 6`; none | `aNumberOverEveryTerm` |
| first is not 0 | `2*?a` against `0*y^(-1) + 4`, `0*y^(-1) - 4`; `-?a` against `0*y^(-1) - 2` | `0*y^(-1) + 2`; none; `0*y^(-1) + 2` | `ATermOfZeroIsNotTheFirst`: `aTermOfZeroIsNotTheFirst` |
| a 0 | `2*?a` and `-?a` against `0*y^(-1)` | none | `aTermOfZeroIsNotTheFirst` |
| two holes | `2*?a + 2*?b` against `2*x + 6*y`, `2*x + 3*y`, `2*x - 4*y + 2*z` | `x, 3*y` then `3*y, x`; none; `a = z, b = x - 2*y` | `aNumberOnEachOfTwoHoles` |
| differences | `?a - ?b` against `x - 2*y - 3*z`, `x - 3`, `x + 3`, `-x - y`, `-3` | `x, 2*y + 3*z`; `x, 3`; none; `-x, y` then `-y, x`; none | `aDifference` |
| products | `2*?u*?v` against `2*x*y`, `3*x*y`, `-2*x*y`, `6*x`, `2*x`, `6` | `x, y` then `y, x`; none; none; `3, x` then `x, 3`; none; none | `aNumberInFrontOfAProduct` |
| products | `-?u*?v` against `x*y`, `-1/2*x*y` | none; `1/2, x*y`; `x, 1/2*y`; `y, 1/2*x` | `aNumberInFrontOfAProduct` |
| 1 in front | `?u*?v` against `-x*y`, `0*x^(-1)` | `-1, x*y`; `x, -y`; `y, -x`: and `0, x^(-1)`; `x^(-1), 0` | `noNumberInFront` |

## Products: `match_edge_product_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| only a product | `?u*?v` against `x`, `6`, `0`, `x + y`, `x^2`, `f(x)`, `2*x + 2` | none | `aProductPatternMatchesOnlyAProduct` |
| exactly enough | `?u*?v` against `-x`, `x^2*y` | `-1, x` then `x, -1`; `x^2, y` then `y, x^2` | `twoHolesAndTwoFactors` |
| counts | `?u*?v*?w` against `x*y`, `-7*x*y` | none; `-7xy -7yx x(-7)y xy(-7) y(-7)x yx(-7)` | `threeHolesInAProduct` |
| fixed factors | `x*?r` against `x*y`, `3*x`, `x`, `x^2*y`, `x^(-1)*y`, `-x`, `y*z` | `y`; `3`; none three times; `-1`; none | `aFixedFactor` |
| fixed factors | `x^2*?r` against `x^2*y`, `x^3*y`, `x*y` | `y`; none; none | `aFixedFactor` |
| all taken | `2*f(?a)` against `2*f(x)`, `6*f(x)`, `-2*f(x)`, `f(x)`, `2*f(x)*y`, `2*f(x)^2` | `x`; none five times | `nothingMayBeLeftOver` |
| filled numbers | `f(?a)*?a*?r` against `6*x*f(2)`, `6*x*f(-2)`, `-6*x*f(-2)`, `3*x*f(1/2)`, `5*x*f(2)`, `x*f(1)` | `2, 3*x`; none; `-2, 3*x`; `1/2, 6*x`; none; none | `aFilledPartThatIsANumber` |
| filled numbers | `f(?a)*?a` against `0*f(0)` | `a = 0` | `aFilledPartThatIsZero` |
| filled numbers | `f(?a)*g(?b)*?a*?b*?r` against `6*x*f(-2)*g(-3)` | `a = -2, b = -3, r = x` | `filledNumbersAreMultipliedFirst` |
| filled products | `f(?a)*?a*?r` against `6*x*y*f(2*x*y)`, `6*x*y*f(4*x*y)`, `6*x*y*f(x*z)` | `r = 3`; none; none | `aFilledPartOfSeveralFactors` |

## Powers and denominators: `match_edge_power_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| any power | `?b^?n` against `x^3`, `x^(-1)`, `2^x`, `2^(1/2)`, `(x + 1)^2`, `(x^2)^(1/2)`, `x^(2^70)` | base and exponent of each | `anyPower` |
| any power | the same against `x`, `4`, `0`, `1`, `2*x^3`, `-x^3`, `x^3*y^2`, `x + 1` | none | `anyPower` |
| same base | `?b^?b` against `x^x`, `x^y`; `2^?n` against `2^x`, `3^x`, `8`, `2^(x + 1)` | `x`; none; `x`; none three times | `aBaseAndAnExponent` |
| fraction | `?b^(1/2)` against `x^(1/2)`, `x^(3/2)`, `x^2`, `x` | `x`; none three times | `aBaseAndAnExponent` |
| shaped base | `f(?a)^2` against `f(x)^2`, `f(x)^4`, `f(x)`, `f(x)^(-2)`, `4*f(x)^2` | `x`; none four times | `aShapedBaseHasThatExponent` |
| squares | `?a^2` against `x^2`, `x^4`, `x^6*y^2`, `4/9*x^2`, `4*(x + 1)^2` | `x`; `x^2`; `x^3*y`; `2/3*x`; `2*x + 2` | `squares` |
| squares | the same against `x`, `x^3`, `x^(-2)`, `2*x^2`, `-4*x^2`, `x^2*y`, `x^2*x^(-1)`, `x^(2*n)`, `b^x`, `4`, `1`, `0`, `x^2 + y^2` | none | `whatIsNotASquare` |
| large squares | `?a^2` against `2^140*x^2`, `(2^140 - 1)*x^2`, `(2^140 + 1)*x^2`, `(10^40 + 1)^2*x^2` | `2^70*x`; none; none; `(10^40 + 1)*x` | `hugePerfectPowers` |
| odd roots | `?a^3` against `-8*x^3`, `8*x^3`, `-x^3`, `-1/27*x^3*y^6`, `-9*x^3`, `7^90*x^3`, `(7^90 + 1)*x^3`, `-(7^90)*x^3` | `-2*x`; `2*x`; `-x`; `-1/3*x*y^2`; none; `7^30*x`; none; `-7^30*x` | `cubes` |
| large k | `?a^1000` against `x^1000`, `x^2000`, `x^999`, `x^1001`, `2^1000*x^1000`, `2^999*x^1000` | `x`; `x^2`; none; none; `2*x`; none | `aLargeRoot` |
| large k | `?a^(2^70)` against `x^(2^70)`, `x^(2^71)`, `2*x^(2^70)`, `-x^(2^70)`; `?a^(2^70 + 1)` against `-x^(2^70 + 1)` | `x`; `x^2`; none; none; `-x` | `aRootPast64Bits` |
| negative k | `?a^(-1)` against `x^(-1)`, `1/3*x^(-1)`, `2*x^(-1)`, `x^(-1)*y^(-2)`, `(x^(-1))^(-1)` | `x`; `3*x`; `1/2*x`; `x*y^2`; `x^(-1)` | `negativeRoots` |
| negative k | the same against `x`, `x*y^(-1)`, `3`, `1/3`, `(x^(-1))^(-2)`, `0*x^(-1)` | none | `negativeRoots` |
| negative k | `?a^(-2)` against `x^(-2)`, `x^(-4)`, `1/4*x^(-2)`, `4*x^(-2)`, `(x^(-1))^(-2)` | `x`; `x^2`; `2*x`; `1/2*x`; `x^(-1)` | `negativeRoots` |
| negative k | the same against `x^2`, `x^(-3)`, `-x^(-2)`, `2*x^(-2)` | none | `negativeRoots` |
| number in front | `2*?a^2` against `8*x^2`, `2*x^2`, `4*x^2`, `-8*x^2`, `x^2`, `8` | `2*x`; `x`; none four times | `aNumberInFrontOfAPower` |
| number in front | `1/2*?a^2` against `2*x^2`, `x^2`; `-?a^2` against `-4*x^2`, `4*x^2`; `2*?a^(-1)` against `6*x^(-1)`, `x^(-1)` | `2*x`; none; `2*x`; none; `1/3*x`; none | `aNumberInFrontOfAPower` |
| two squares | `?a^2 - ?b^2` against `-x^2 + y^2`, `x^2 + y^2`, `x^4 - 9`, `9*x^2 - 1/4*y^6` | `a = y, b = x`; none; none; `3*x, 1/2*y^3` | `aDifferenceOfSquares` |
| one of several | `?a^2*?r` against `x^2*y^2`, `x^4*y`, `4*x^2`, `x^2`, `x^3*y` | `x, y^2` then `y, x^2`; `x^2, y`; `x, 4`; none; none | `aPowerAmongOtherParts` |
| one of several | `?a^2*?b^3` against `x^6*y^6`; `?a^2*?b^2` against `4*x^2*y^2` | `x^3, y^2` then `y^3, x^2`; none | `aPowerAmongOtherParts` |
| one of several | `?a*?b^(-2)` against `x*y^(-2)`, `x*y^(-4)`, `1/4*x`, `x*y^(-1)` | `b = y`; `b = y^2`; none; none; each with `a = x` | `aPowerAmongOtherParts` |
| quotients | `?a/?b` against `1/3*x`, `2*x^(-1)`, `-x*y^(-1)`, `x*y^(-1)*z^(-3)`, `x^2*x^(-1)`, `0*x^(-1)`, `-5/7*x^(-1)` | `x, 3`; `2, x`; `-x, y`; `x, y*z^3`; `x^2, x`; `0, x`; `-5, 7*x` | `aQuotient` |
| quotients | the same against `x`, `x*y`, `2`, `1/2`, `x^(-1)`, `1/2*x^(-1)`, `x*y^(-n)`, `x*y^(-1/2)` | none | `whatIsNotAQuotient` |
| quotients | the same against `x*b^(-1/2)`, `x*(2*y + 2)^(-1)`, `y*(x^(-1))^(-1)`, `x*y^(-1/2)*z^(-1)`, `y*z^(-1)*(x^(-1))^(-2)` | `x, b^(1/2)`; `x, 2*y + 2`; `y, x^(-1)`; `a = x*y^(-1/2), b = z`; `a = y*(x^(-1))^(-2), b = z` | `aDenominatorTakesWhatGivesItBack` |
| quotients | `3*?a/?b` against `6*x*y^(-1)`, `3/2*x*y^(-1)` | `2*x, y`; none | `aQuotientWithANumber` |
| two denominators | `?a/(?b*?c)` against `x*y^(-1)`, `x*y^(-1)*z^(-1)`, `1/2*x*y^(-1)*z^(-1)` | none; `y, z` then `z, y`; `2, y*z` then `y, 2*z` then `z, 2*y` | `severalDenominators` |
| filled denominators | `f(?b)*?a/?b` against `x*y^(-1)*f(y)`, `1/2*x*f(2)`, `x*f(2)`, `x*f(0)`, `x*y^(-1)*f(z)` | `b = y, a = x`; `2, x`; `2, 2*x`; none; none | `aFilledDenominator` |
| both | `?a/?a` against `x*x^(-1)`, `x*y^(-1)`, `x^(-1)` | `x`; none; none | `aHoleOverItself` |

## Whole and part: `match_edge_part_tests.sysl`

All as part.

| Rule | Case | Expected | Test |
|---|---|---|---|
| fixed sums | `x + y` in `x + y`, `x + y + z`, `x + z` | nothing left; leaves `z`; none | `aFixedPartOfASum` |
| fixed products | `x*y` in `x*y`, `3*x*y*z`, `x^2*y` | nothing left; leaves `3*z`; none | `aFixedPartOfAProduct` |
| numbers | `2*x` in `2*x`, `6*x*y`, `3*x`, `-2*x`; `-x` in `-3*x*y`, `x` | nothing left; leaves `3*y`; none; none; leaves `3*y`; none | `aFixedPartOfAProduct` |
| all of it | `f(?a)`, `3`, `x`, `2*?a` in `f(x)*y`, `3*x`, `x*y`, `6*x + 3` | none | `othersMustAccountForAll` |
| all of it | a product pattern `2*f(?a)` in `2*f(x) + y`; a sum pattern `f(?a) + 1` in `y*(f(x) + 1)` | none | `othersMustAccountForAll` |
| all of it | `?a` and `2*?a` in `6*x` | `6*x`, `3*x`, nothing left | `othersMustAccountForAll` |
| numbers | `2*f(?a)` in `2*f(x)`, `6*f(x)*y`, `3*f(x)`, `2*f(x)*f(y)` | nothing left; leaves `3*y`; none; `x` leaves `f(y)` then `y` leaves `f(x)` | `whatIsLeftOfTheCoefficient` |
| a power alone | `?b^?n` in `5*x^3*y*z^(-2)` | `x, 3` leaves `5*y*z^(-2)`; `z, -2` leaves `5*x^3*y` | `aPowerTakesOneFactor` |
| a power alone | `?a^2` in `4*x^2*y^4`, `4*x^2`, `x^2`, `x*y` | `x` leaves `4*y^4` then `y^2` leaves `4*x^2`; `x` leaves `4`; `x`; none | `aPowerTakesOneFactor` |
| a power alone | `2*?a^2` in `6*x^2*y`, `3*x^2` | `x` leaves `3*y`; none | `aPowerTakesOneFactor` |
| a denominator alone | `?a^(-1)` in `3/2*x*y^(-1)`, `1/3*x`, `x`, `1/3`, `x^(-1)` | `2*y` leaves `3*x`; `3` leaves `x`; none; none; `x` | `aDenominatorAlone` |
| the rest | `f(?a) + ?r` in `f(x) + y + z` | `x, y + z`, nothing left | `theLastHoleLeavesNothing` |
| multiples | `f(?a) + g(?a)` in `-3/2*f(x) - 3/2*g(x) + y` | `x` leaves `y`, times `-3/2` | `multiples` |
| multiples | the same in `5*f(x) + 3*g(x)`, `y*f(x) + y*g(x)`, `3*f(x)` | none | `multiples` |
| multiples | the same in `3*f(x) + 3*g(x) + 2^65*f(y) + 2^65*g(y)` | `x` times `3`, leaves the two with `y`; `y` times `2^65`, leaves the two with `x` | `severalMultiples` |
| fixed says | `x + ?r` in `3*x + 6*y`, `3*x + 5*y`, `-x + y`, `-x - y`, `1/2*x + y` | `2*y` times `3`; none; none; `y` times `-1`; `2*y` times `1/2` | `aFixedPartSaysTheMultiple` |
| fixed says | `2*x + ?r` in `3*x + 6*y` | `4*y` times `3/2` | `aFixedPartSaysTheMultiple` |
| fixed says | `?r + 1` in `5*x + 5`, `x + 5`, `5*x + 1`, `5*x` | `x` times `5`; none; `5*x`; none | `aConstantSaysTheMultiple` |
| 0 says nothing | `0*x^(-1) + f(?a)` in `0*x^(-1) + 3*f(y)` | `y` times `3` | `zeroSaysNothing` |
| only holes | `?u + ?v` in `3*x + 3*y` | `3*x, 3*y` then `3*y, 3*x`, no multiple | `holesHaveNoMultiple` |
| roots | `?a^2 + ?b^2` in `4*x^2 + 4*y^2` | `2*x, 2*y`; `2*y, 2*x`; then times `4` `x, y`; `y, x` | `aMultipleAfterNone` |
| whole | `f(?a) + g(?a)` against `3*f(x) + 3*g(x)`, as whole | none | `noMultipleOfTheWhole` |

## Running a match: `match_edge_run_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| no more | asked again three times after the last answer, and after none | no more each time | `askedAgainAfterTheLast` |
| no more | asked again after the last answer of a part | no more each time | `askedAgainAfterTheLast` |
| stopping | stop after the first of six answers and let go; then run a new match of it | all six | `stoppingEarly` |
| two at once | two matches of one pattern on two expressions, asked in turn | the answers of each, unmixed | `twoMatchesInterleaved` |
| many | one pattern on a hundred expressions, of which every third matches | as expected one by one | `onePatternOnManyExpressions` |
| dropped | the pattern and the expression let go, and everything collected, while the match goes on | all the answers | `aMatchOutlivesItsPattern` |
| limits | `f(?a) + g(?b)` against `f(x) + g(y)` needs 2 ways, `g(?b) + f(?a)` needs 3 | with one fewer, refused: *too many ways to match* | `theLastWayAllowedAndTheFirstRefused` |
| limits | a match refused and asked again | it goes on, and gives every answer once | `goingOnAfterARefusal` |
| limits | a limit that is enough for each answer but not for all together | every answer | `waysAreCountedAfresh` |
| limits | a limit of 0, with a pattern that tries a piece and one that does not | refused; answered | `aLimitOfZero` |
| memory | memory running out at every point of a match in turn | refused each time, then goes on to the same answers; the store sound | `runningOutAtEveryPoint` |
| fill | a template with a hole the match has not filled | refused, naming it | `aHoleNotFilled` |
| fill | `?a + ?b` filled with what is named like the holes, `a` and `b` swapped | each is filled once | `fillingIsDoneAtOnce` |
| fill | `1/?a` with 0 for `a`; `?a^?b` with 2 and `2^70` | refused: *division by zero*; *result too large*; then used again | `aFillThatIsRefused` |
| replace | `x + y` by a template with what is left over and the multiple; `0` and `1` left over | built by the rules | `replacing` |
| replace | the template divides by zero, as `1/?a` for `f(?a) + ?a` … in `f(0)*y` | refused; the match goes on | `aReplacementThatIsRefused` |

## Size: `match_edge_size_tests.sysl`

| Rule | Case | Expected | Test |
|---|---|---|---|
| terms | `?u + ?v` and `x0 + ?r` against a sum of 3000 symbols | the first, a middle and the last answer; the other 2999 | `aSumOfThousands` |
| factors | `?u*?v` and `?a/?b` against products of 3000 symbols | likewise | `aProductOfThousands` |
| holes | `f` of 3000 different holes; a sum of 1000 holes against 1000 terms | every hole its value, in order | `thousandsOfHoles` |
| nesting | `?a` inside 20000 calls against the same with `x`, and with one call fewer | `x`; none | `nestedThousandsDeep` |
| nesting | a pattern with no holes 20000 deep | once | `nestedThousandsDeep` |
| sharing | `f(e, e)` 200 times over: in the expression, filled into a hole used twice; and in the pattern, with a hole at the bottom | matched at once | `sharedManyTimesOver` |
| sharing | the same with the bottom of one of them another symbol | none, at once | `sharedManyTimesOver` |
| backtracking | `f(?a) + ?a + ?r` against 2000 calls of `f` none of which has its argument there | none | `thousandsOfWaysThatFail` |
| filling | a template sharing its hole 2^200 times over | built at once | `fillingWhatIsShared` |
| roots | `?a^2` against `c*x^2` with `c` a square of 20000 digits, and one more | its root; none | `aRootOfThousandsOfDigits` |
