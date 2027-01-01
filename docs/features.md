# Features and their tests

Every nameable feature, beside the tests that cover it. See [`testing.md`](testing.md). A test is given by the
start of its name, and is in the file named over the table, unless another is named.

Every test that uses `gives` also compares the value of what was written with that of what was built at ten
points, some of which make a denominator 0, and reads the printed text back. Every test that uses `refuses`
also checks that what was built before is unchanged and that building goes on.

## Numbers, symbols, calls and refusals

`number_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| number: smallest kind | number: an exact number is kept in its smallest kind | the same: just past 64 bits is a large integer |
| number: a float is refused | number: a float is refused | the same: `5/2` as a fraction is accepted |
| `number_of` | number_of is the number an expression is | the same: nothing for any other kind |
| symbol: a name and a set | symbol: a name and a set | order: different things are not the same; order of symbols |
| call | call: a name and its arguments | call: nothing is computed |
| each error's message | errors: what each says | every `refuses`, which compares the message |
| the number tower's errors | errors: which each of the number tower's becomes | the same: three that differ |

## What is known

`facts_tests.sysl`. Each case names every question that is answered "known", so each is a negative test of all
the questions it does not name.

| Feature | Positive | Negative |
|---|---|---|
| each of the eight sets | the sets | the same |
| numbers | numbers: everything is known | the same: signs, 0 and fractions |
| integer: sum | integer: a sum | the same: a fractional constant, a fractional coefficient, a real term |
| integer: product | integer: a product | the same: a fractional coefficient, a real factor |
| integer: power | integer: an integer to a literal | the same: negative, symbolic and fractional exponents |
| positive: sum | positive: a sum | the same: a difference, a real, a nonzero and a negative term |
| positive: product | positive: a product | the same: `b*x`, `b*a`, `b*e` |
| positive: real power | positive: a positive base | the same: an undefined exponent, and bases not positive |
| positive: even power | positive: an even literal power | the same: odd powers, and a base that may be 0 |
| negative: sum | negative: a sum | the same: no part known negative, and mixed signs |
| negative: odd power | negative: an odd literal power | the same: a symbolic exponent, a real base |
| nonnegative: sums and products | nonnegative: sums and products | the same: turned signs |
| nonnegative: a nonpositive part | nonnegative: a nonpositive part | the same: one part turned |
| nonnegative: even power | nonnegative: an even literal power | the same: odd, undefined and negative ones |
| nonzero: product | nonzero: a product | the same: a real factor, a sum, a fractional power |
| defined: sums and products | defined: sums and products | the same: one undefined part |
| defined: power to 0 or more | defined: a base to a literal | the same: a negative power, an undefined base |
| defined: nonzero to an integer | defined: a nonzero base | the same: a real base, a real exponent |
| defined: positive to anything defined | defined: a positive base | the same: undefined exponent, negative base, base 0 |
| defined: `sin`, `cos`, `exp` | defined: sin, cos and exp | the same: undefined argument, two arguments, none |
| defined: `log` | defined: log | the same: each set that may be 0 or less, two arguments, none |
| defined: `sqrt` | defined: sqrt | the same: real, negative, two arguments |
| defined: other functions | none: nothing is known of them | defined: no other function |
| only where defined | every answer but defined: `1 + 0*x` | the same: `1 + 0*x^(-1)` |

## Sums

`sum_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| 1: flattening | sum 1: a sum inside a sum | sum 1: a sum that is a factor or a base is not |
| 1: a number times a sum | sum 1: a number times a sum | sum 1: a sum that is a factor or a base is not |
| 2: constants fold | sum 2: constants fold | the same: both sides of 64 bits |
| 2: like terms collect | sum 2: like terms collect | sum 2: terms that are not alike |
| 3: a term of 0 goes | sum 3: a term that comes to 0 goes | sum 3: a term that comes to 0 stays |
| 3: only undefined parts stay | sum 3: only the parts | sum 3: a term that comes to 0 goes |
| 3: a part another term has goes | sum 3: a part goes | the same: a part only another variable has |
| 3: the parts left are one term | sum 3: what is left of several | sum 3: a part goes, where only one is left |
| 4: a sum of nothing | sum 4: a sum of nothing | sum 4: a sum of one term |
| 4: a sum of one term | sum 4: a sum of one term | the same: `x + 3` stays a sum |
| 5: adding 0 | sum 5: adding 0 changes nothing | the same: adding `1/9` does not leave it alone |
| `sum`, `add` | sum adds everything | the same: a part of the list gives a different sum |
| `subtract` | subtract is a + (-1)*b | the same: `b - a` |

## Products

`product_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| 1: flattening, coefficients multiply | product 1: a product inside | product 1: a sum is not flattened |
| 2: a number through a sum alone | product 2: a number multiplies; product 2: a sum left alone | product 2: nothing else |
| 2: not for 0 | product 3: a sum leaves the undefined parts | product 2: a number multiplies |
| 3: 0 removes what is defined | product 3: a coefficient of 0 removes | product 3: a coefficient of 0 keeps |
| 4: like signs add | product 4: literal integer exponents | product 4: exponents of unlike sign |
| 4: known integers that are positive multiples add | product 4: known integer exponents add | product 4: known integer exponents stay apart |
| 4: both exponents 0 | product 4: known integer exponents add | product 4: known integer exponents stay apart |
| 4: a power not known to be an integer one is a base | product 4: equal powers | product 4: powers not known to be integer ones |
| 4: equal factors are always one power | generated trees: no product has a factor twice | product 4: powers not known to be integer ones |
| 4: nonzero base | product 4: any literal integer exponents | product 4: exponents that are not literal |
| 4: positive base | product 4: any exponents add | product 4: exponents that are not literal |
| 4: one base only | product 4: literal integer exponents | product 4: different bases never combine |
| 4: until nothing combines | product 4: what combining gives | product 4: exponents of unlike sign |
| 5: the number taken out of a factor | product 5: a sum among several factors | product 5: a sum alone |
| 5: fractions | product 5: a fraction is taken out | product 5: a sum alone |
| 5: the sign | product 5: the sign taken out | the same: a first coefficient of 0 does not decide it |
| 5: out of a power | product 5: a sum to a power | product 5: a sum alone, or to any other power |
| 6: a product of nothing | product 6: a product of nothing | product 6: one factor |
| 6: one factor | product 6: one factor | the same: `5*x` and `x^5` stay products |
| `product`, `multiply` | product multiplies everything | the same: a part of the list gives a different product |
| `negate` | negate is (-1)*a | the same: of a negative |
| `divide` | divide is a * b^(-1) | the same: `b / a`, and division by zero |

## Undefined parts

`product_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| none of what is defined | product 3: a coefficient of 0 removes | product 3: a coefficient of 0 keeps |
| of a sum or product, those of all | product 3: a sum leaves | the same: a defined term leaves none |
| of a power to 0 or more, its base's | product 3: a part is kept once | product 3: a coefficient of 0 removes |
| of a negative power, the power to -1 | product 3: a part is kept once | product 3: a coefficient of 0 removes |
| of a known integer power, what its multiples share | product 3: a power to a known integer | the same: an exponent not known to be an integer |
| of a positive base, its exponent's | product 3: a positive base | the same: a negative and a nonnegative base |
| any other power, and a call | product 3: a coefficient of 0 keeps | product 3: a coefficient of 0 removes |
| each once | product 3: a part is kept once | product 3: a sum leaves, two that differ |

## Powers

`power_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| 1: `b^1` | power 1 | the same: `x^2` is not `x` |
| 2: `b^0` | power 2: b^0 is 1 | power 2: b^0 stays |
| 2: `0^0` | power 2: 0^0 is 1 | power 2: 0 to a negative power |
| 2: numbers computed | power 2: a number to a literal | power 3: a number to a fractional power stays |
| 2: 0 to a negative power | power 2: 0 to a negative power | the same: a positive fraction, `x` and `-b` are not refused |
| 3: a fractional power stays | power 3: a number to a fractional power | power 3: 1 to any defined power |
| 3: 1 to any defined power | power 3: 1 to any defined power | the same: an undefined exponent |
| 3: whole part, number | power 3: the whole part of a number's | the same: `2^(2/3)`; power 3: no whole part |
| 3: whole part, of a sum's constant | power 3: the whole part of a sum's | the same: `1/2`, and `5/2*x` |
| 3: whole part, product | power 3: the whole part is split off a positive product | power 3: no whole part |
| 3: whole part, sum | power 3: the whole part is split off a positive sum | power 3: no whole part |
| 4: positive `b` | power 4: where b is positive | power 4: a power of a power stays |
| 4: positive `n` | power 4: for an integer m and a positive | power 4: a power of a power stays |
| 4: nonnegative `m` | power 4: for a nonnegative integer m | power 4: a power of a power stays |
| 4: nonzero `b` | power 4: for an integer m, a literal n | power 4: a power of a power stays |
| 5: a product distributes | power 5: a product | power 5: a sum is not distributed |
| 6: too large | power 6: a result too large | power 6: a large power of 1 |

## Order and equality

`order_tests.sysl`. Every pair of each list is compared both ways, so each is its own negative test.

| Feature | Positive | Negative |
|---|---|---|
| terms by degree, the constant last | order of terms: the higher | the same |
| what counts in a degree | order of terms: degree counts | the same: a symbolic exponent, a call, a sum |
| terms by factors | order of terms: of one degree | the same |
| the longer list first | order of terms: the longer list | the same |
| the smaller coefficient | order of terms: then the smaller | the same: a later symbol with a smaller one is later |
| numbers by size | order of terms: two numbers | the same |
| factors by kind | order of factors: symbols | the same |
| the higher exponent | order of factors: of one base | the same: a later base with a higher one is later |
| factors of one base that stay, in a product | pair O: P4 | the same: `a^2*a^3` beside `a^(1/2)` combine |
| exponents not literal | order of factors: of exponents | the same: a literal one is later |
| sets of one name | order of symbols | the same |
| calls | order of calls | the same |
| sums | order of sums | the same |
| `same` | the same whichever way | different things are not the same |

## Printing

`print_tests.sysl`. Every text is compared whole, and read back.

| Feature | Positive | Negative |
|---|---|---|
| a sum | prints a sum in order | prints a coefficient of -1: 1 is not printed |
| a negative term | prints a negative term | prints a sum in order |
| a coefficient of -1 or 1 | prints a coefficient of -1 | the same: 11 is printed |
| a fraction as a coefficient | prints a fraction bare | prints a negative or fractional number in brackets |
| a negative exponent | prints a negative exponent | prints a fractional exponent: a whole one is bare |
| a fractional exponent | prints a fractional exponent | the same |
| an exponent of symbols | prints a symbol or a call bare | the same: a product, a power and a sum are not |
| a sum in brackets | prints a sum in brackets | prints a sum in order |
| a number as a base | prints a negative or fractional number | the same: 7 is bare |
| a power as a base | prints a power as a base | the same: a call is bare |
| a call | prints a call | the same: no comma where there is nothing to part |
| a number | prints numbers | none: a number always prints |
| a coefficient of 0 | prints a coefficient of 0 | sum 3: a term that comes to 0 goes |

## Substitution

`subst_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| in every kind of place | subst replaces in every kind | subst for a symbol that is not there |
| every occurrence | subst replaces every occurrence | subst leaves other symbols |
| by name and set | subst finds a symbol by its name and set | subst leaves other symbols |
| `x` in `v` is not replaced again | subst does not replace a symbol inside | the same |
| built by every rule | subst builds by every rule | subst refuses a division by zero |
| a coefficient of 0 | subst keeps a coefficient of 0 | the same: it goes for a nonzero symbol |
| only a symbol | subst refuses anything but a symbol | the same: a symbol is accepted |

## Any order, any grouping

`grouping_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| each row of the table, in every grouping | any grouping: thirteen tests | different operands do not come to the same |
| generated sums and products | generated sums; generated products | the values are compared, so a rule that merged too much fails |
| generated trees, nested | generated trees: any order and any grouping; built again; the value | the same: a rule that merged too much changes a value |
| generated: what is known | generated trees: what is known is never false | the same: no two answers contradict each other |
| generated: the order | generated trees: the order is total | the same: different expressions are neither the same nor printed alike |
| generated: substitution | generated trees: substituting and building; two substitutions | subst: the structure may differ |

## Matching

The rules are in [`matching.md`](matching.md). `match_patterns_tests.sysl` has the tests named "pattern",
`match_sums_tests.sysl` those named "matching" and "number", `match_products_tests.sysl` "product", "power",
"denominator" and "taking out", `match_parts_tests.sysl` "part", "multiple" and "replace", `match_run_tests.sysl`
"run", "limit", "fill" and "size", and `match_order_tests.sysl` "order".

Every test that uses `answers` or `part_answers` compares every answer in order, each hole's value by its text and its
structure, and then that there are no more; that the pattern filled with each answer gives back what was matched; and
that the expression and the pattern are unchanged. So each is a negative test of every answer it does not name.

| Feature | Positive | Negative |
|---|---|---|
| a pattern is built by the rules for expressions | pattern: it is built by the rules | the same: nothing is known of a hole, with a set too |
| `?a * ?a` is `?a^2`, `?a + ?a` is `2*?a` | pattern: ?a*?a and ?a + ?a | the same: `x*y`, `x + y` |
| each function of `PatternWriter`, and `new_pattern` | pattern: each way of writing one | the refusals below |
| a pattern that loses a hole | pattern: a hole that is still somewhere | pattern: what loses a hole is refused |
| a pattern that cannot be built | pattern: each way of writing one | pattern: what cannot be built |
| an expression with a symbol or function called as a hole | the same: `a?` is a name | pattern: a symbol or function of an expression |
| one name for a function and a value | the same: `?f(?g)` | pattern: one name cannot stand for |
| `?a` | pattern: a hole matches anything | none: there is nothing it does not match |
| `?a: S`, each of the eight sets, and `known_in` | pattern: a hole with a set | the same: for each, those just outside it |
| a set at one use of a hole, two sets | pattern: a set holds at every use | the same: one of the two not known |
| a number, symbol or expression | pattern: a number, a symbol and any | the same: for each, one that is nearly it |
| `f(p, q)` | pattern: a call matches a call | the same: order, name, and number of arguments |
| choices in several arguments | pattern: a call with choices | none: it is about order, which is compared |
| `?f(p)` | pattern: ?f(p) matches | the same: two arguments, none, no call |
| a function hole used twice | pattern: a function hole used twice | the same: another function |
| a hole used twice | pattern: a hole used twice | the same: another expression of the same value |
| a part whose holes are filled | pattern: a part whose holes are filled | the same: matched the other way round |
| a filled part that builds nothing | the same: `1/3` | pattern: a filled part that builds nothing |
| `p when c` | pattern: when asks its test | the same: not known to hold, of one way and of all |
| when a condition is asked, and of what | pattern: a when anywhere | the same: the first asked does not hold back the second |
| the order written | pattern: the parts of a sum or product | the same: patterns not in the stored order |
| the order written, where building took it apart | pattern: the order written is kept | the same |
| `value`, `function`, `found` of an answer | pattern: an answer's holes by name | the same: the other kind, and no such hole |
| the spec's tables | matching: the spec's table of sums; of numbers; the other rows | the same: the rows with no match |
| a sum pattern matches only a sum | matching: a sum pattern matches only | the same: one of each other kind |
| the pieces of a sum | matching: a sum's pieces | the same: too few |
| a hole that is not the last takes one piece | matching: a hole that is not the last | the same: no answer with several |
| fixed parts of a sum | matching: fixed parts of a sum | the same: another coefficient, sign or constant, and nothing left |
| filled parts of a sum | matching: a part of a sum filled | the same: one piece missing, 0, numbers not added |
| shaped parts of a sum | matching: shaped parts of a sum | the same: one over, another function or coefficient |
| an exact part goes before a divided one; each way to be exact | order: an exact part | the same: each with another value in the exact part |
| each way a part is divided, at any depth | order: each way a part is divided (two tests) | the same: each with another value in the other part |
| a part is loose by two parts with holes, at any depth, and one that is divided too | order: two parts with holes; divided and loose; a hole in two parts | the same: another value in the part that fills the hole |
| a part is loose by a number in front of several factors, at any depth | order: a number in front of several factors | the same; and without the number |
| the groups found afresh after a hole is filled: loose to exact, to divided, and still loose | order: the groups are found afresh | the same: another value in the part that fills the hole |
| a filled part goes before other shaped parts | order: a part that is filled | the same: not there, and one way fewer is refused |
| the order written within a group | order: within a group | the same: no other order of the answers |
| the groups in a product, and inside a part | order: the shaped parts of a product; inside a part | the same: each with another value |
| the multiple, said by the first shaped part matched | order: the multiple is said by | the same: another multiple |
| a square of a sum in any order | order: a square of a sum; the spec's example; squares with numbers in front | the same: those that are no squares |
| the written order may change which answers there are | order: where the order written changes | the same: the other order of each |
| the same answers in every order of shaped parts | generated: patterns whose parts all have a shape | the same: the answers are compared whole |
| a pattern of very many shaped parts | order: a pattern of 10000 parts | the same: neither expression matches |
| holes of a sum with a set | matching: holes of a sum with a set | the same: one over, and none in the set |
| `k * ?a` | number: what a number in front | the same: sign, fraction, 0 |
| `k * ?a` against a sum | number: of a sum every coefficient | the same: each coefficient in turn, and the constant |
| `k * ?a` as part of a sum | number: in front of a hole | the same: a coefficient that does not divide |
| `sin(2*?a)` | number: sin(2*?a) | the same: `sin(3*x)`, `sin(x)` |
| `take_number` | taking out: a number | the same: every case with no answer |
| `exact_root` | taking out: an exact root | the same: one above and one below a power |
| a product pattern matches only a product | product: a product pattern | the same: one of each other kind |
| the pieces of a product | product: the pieces are | the same |
| two factors that are the same are one piece | product: two factors that are the same | the same: they are not two pieces |
| the number in front of a product | product: the number in front | the same: sign, fraction, and nothing to take it |
| fixed parts of a product | product: fixed parts | the same: another exponent, and nothing left |
| filled parts of a product, and their numbers | product: a part filled; the numbers of filled parts | the same: 1, and numbers that do not divide |
| shaped parts of a product | product: shaped parts | the same: another exponent or constant |
| holes of a product with a set | product: holes with a set | the same: one over, and none in the set |
| `?b ^ ?n` | power: ?b^?n matches | the same: exponent 1, another coefficient, two factors |
| a base or exponent with a shape | power: a base or an exponent | the same: each of the two wrong |
| `?a ^ k` | power: ?a^k takes a root | the same: each condition just missed, and a number |
| `k * ?a ^ n` | power: the number in front | the same: sign, and a number that is no square |
| `?a ^ k` with other parts | power: as one of several parts | the same: a number nothing takes |
| a root that does not give back what was matched | the same: with an exponent of its own | power: a root that does not give back |
| `?a / ?b` | denominator: ?a/?b takes | the same: no denominator, and nothing above the line |
| a denominator beside other parts | denominator: with other parts | the same: a number nothing takes, a set |
| several denominators | denominator: of several | the same: too few pieces |
| a part filled by a denominator | denominator: a part that it fills | the same: not there |
| what is left out | the rows above | matching: what is left out on purpose |
| `matches_part` of a sum, and the rest | part: the pieces of a sum | the same: another argument; whole matching |
| `matches_part` with holes; of fixed parts | part: a last hole takes all; fixed parts alone | the same: a power that is not there |
| `matches_part` of a product, and what is left of the number | part: the factors of a product | the same: a number that does not divide |
| a power by itself within a product | part: a power by itself | the same: no such exponent, no denominator |
| which patterns match a part, and of what | part: only a sum pattern | the same: each kind against each other kind |
| the multiple of a sum | multiple: the pieces of a sum may all | the same: two numbers, two signs, a symbol, whole matching |
| the multiple that a fixed part says | multiple: a fixed part says | the same: another constant, 0, and the part missing |
| the multiple and the numbers in front of holes | multiple: it multiplies | the same: a number that does not divide; holes alone |
| the multiple that a shaped part says | multiple: a shaped part is tried | the same: no answer twice |
| `replace` | replace: a rule's other side | the same: a rule that does not apply; fill: a hole nothing |
| `next`: one at a time | run: answers come one at a time; the first answer | the same: nothing after the end, asked twice |
| a match and a pattern across collections | run: a match is good after a collection; a test may collect | run: matches and patterns let go |
| an answer that is kept | run: an answer that is kept | collect frees, in `store_tests.sysl` |
| matches beside each other | run: two matches of one pattern | the same |
| `matches_within`, `matches_part_within` | limit: a way is a piece | the same: one way fewer is refused |
| a refused match goes on | limit: it goes on; run: a refusal for want of memory | the same: refused again, and then no answer lost |
| what counts as a way, for each choice | limit: every kind of choice | the same: one way fewer |
| `MOST_WAYS` | limit: a match that is not told | the same: refused, and not "none" |
| `fill` | fill: a pattern is built; every hole at once | fill: a hole nothing was found for |
| time and depth | size: nested deep; shared parts; wide | size: each with the nearest that does not match |
| the same answers as a plain matcher | generated: the plain matcher, 12000 patterns on up to 24000 expressions | the same: the answers are compared in order, and counted |

## Features against each other

`pairs_sums_tests.sysl`, `pairs_powers_tests.sysl`, `pairs_known_tests.sysl`, `pairs_uses_tests.sysl`,
`pairs_equal_tests.sysl` and `pairs_generated_tests.sysl`. [`interactions.md`](interactions.md) has a row for every
pair of features, and each test is named by the first column of its row. Beside most cases is the nearest one in
which one of the two rules must not apply.

The features of the matcher are laid against each other, and against the rules that build expressions, in
[`matching-interactions.md`](matching-interactions.md), which also has more rows for equal factors. Each test is named by
its rows:

| Rows | Tests | Negative |
|---|---|---|
| A: holes, sets, calls, function holes, repeats | `match_pairs_holes_tests.sysl` | the same: `none_whole`, `none_part`, and two refusals |
| B: conditions | `match_pairs_conditions_tests.sysl` | the same: one that does not hold, and one that must not be asked |
| C: patterns and answers built by each rule | `match_pairs_building_tests.sysl` | the same, and what loses a hole |
| D: parts of sums and products | `match_pairs_parts_tests.sysl` | the same |
| E, T: replacing, resuming, three rules at once | `match_pairs_triples_tests.sysl` | the same, and names like holes |
| F: which shaped part goes first | `match_pairs_order_tests.sysl` | the same: `none_whole`, `none_part`, and the order that does not match |
| generated, beside a filling | `match_pairs_generated_tests.sysl` | no answer twice, and none but those that build back |
| Q: equal factors | `pairs_equal_more_tests.sysl` | the same: those that stay apart, and `differ` |

## The store

`store_tests.sysl`

| Feature | Positive | Negative |
|---|---|---|
| `objects` | objects counts | the same: a small integer is not one |
| `keep` and `collect` | collect keeps what was kept; collect keeps the parts of each kind; keep answers | collect frees |
| `mark` and `release_to` | mark is the height | something kept twice |
| building never collects | building never collects | collect frees |
| `new_store` grows | a store grows | a store with a limit |
| `new_store_within` | a limit is a number of bytes; the last block | a store with a limit; a store with no room |
| `hold` and `let_go` | run: a match is good after a collection | run: matches and patterns let go |
| collecting between any two steps | generated cases with a collection | the same: a refusal is the same refusal |

## Edge cases

[`edge-cases.md`](edge-cases.md) has every case with its result and its test. By feature, in files named
`edge_<area>_tests.sysl`:

| Feature | Area | Tests |
|---|---|---|
| numbers past 64 bits and back, fractions, 0 | `number` | edge numbers |
| sums: of nothing, coefficients, terms of 0 | `sum` | edge sums |
| products: of nothing, exponents, 0 times, the number of a sum | `product` | edge products |
| equal factors whose base may be 0 or negative | `equal` | edge equal |
| powers of 0, 1 and -1, next to whole exponents, too large | `power` | edge powers |
| the greatest size of a number, by each operation | `limit` | edge limit |
| what is known, one step to each side | `facts` | edge facts |
| the order, and that it is total | `order` | edge order |
| brackets, signs and names | `print` | edge printing |
| substitution of nothing, by itself, by 0 | `subst` | edge substitution |
| any order and grouping of operands at the edge of a rule | `grouping` | edge grouping |
| a store that is full, empty, or refuses midway | `store` | edge store |
| time: many, deep, one at a time, and shared parts | `size` | edge size |

[`matching-edge-cases.md`](matching-edge-cases.md) has those of matching, in files named `match_edge_<area>_tests.sysl`:

| Feature | Area | Tests |
|---|---|---|
| a hole alone, no holes, lost holes, names, filled parts | `pattern` | match edge, in that file |
| sets at their limits, when and in what order conditions are asked | `known` | match edge |
| sums: pieces too few, enough and over | `sum` | match edge |
| numbers in front of a hole: sign, whole, past 64 bits | `number` | match edge |
| products: factors, and the numbers of filled parts | `product` | match edge |
| powers, `exact_root` at every size, denominators | `power` | match edge |
| parts, what is left over, multiples | `part` | match edge |
| which shaped part goes first: the group of each kind of part, of what is built, and of what is left to fill; many, deep and shared | `order` | match edge order |
| a match ended, let go, beside others, refused anywhere; `fill` and `replace` refused | `run` | match edge |
| time: many, and shared parts; a high root | `size` | match edge size |
