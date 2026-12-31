# Testing

**If the unit tests pass, there are most likely no bugs.** That is the standard the suite is held to, and
every piece of work goes through three steps to meet it.

**Never test only the happy path.** A feature whose only tests show it working on good input counts as untested.

## 1. Every nameable feature has a test

If a feature can be named, however small, it has a unit test of its own that fails without it.
[`features.md`](features.md) lists every feature beside the tests that cover it. A feature with no test is
not finished, and a rule in a specification counts as a feature.

## 2. Edge cases

A separate pass, made from the specification and not from the code, turns every edge case anyone can think
of into a test. It asks of each feature:

- nothing, one, and many: empty, single, very large, very deep
- zero, one, minus one, and the limits of a machine integer
- the same thing twice, and the same thing in another order
- the value just inside and just outside each condition
- what must be refused, and exactly how

## 3. Interactions

A third pass tests features against each other. The features are laid out in a table against themselves, and
each pair either has a test or a reason it cannot interact.

## Every test is as strong as it can be

A test checks everything the result says, not one sign that it is probably right.

- **A collection is compared whole:** every element, in order where order is promised, and nothing extra. Its
  length, its first element, or its not being empty is not enough.
- **A structure is compared whole:** every field, and for an expression both its structure and its printed text.
- **A generator is run to its end:** every result, in order, and then that it stops.
- **An error is compared whole:** which error, its message, and where it points.
- **What must not change is checked too:** the inputs afterwards, and anything shared.

Where a whole result cannot be written down, the test says why and checks the strongest property that can be.

## Test values are chosen to expose a bug

A test that would pass on broken code is worse than none, because it looks like cover. For each test, think of
the likely wrong versions of the code, and choose values for which every one of them gives a different answer.

| Weak | Why it passes when broken | Stronger |
|---|---|---|
| `2 + 2`, `2 * 2`, `2^2` | adding, multiplying and raising all give 4 | `3` and `5`: 8, 15, 243 |
| 0 or 1 as an ordinary value | they hide a missing or repeated operation | 7, -3, 5/6 |
| `x + x` alone | the same thing on both sides hides a swap | `3*x + 5*y`, all different |
| operands already in order | sorting could be missing | reversed, and shuffled |
| only positive numbers | signs could be ignored | mixed signs, negative first |
| only whole numbers | fractions could be cut off or left unreduced | `5/6 + 3/10` is `17/15` |
| only small numbers | overflow never happens | just inside and just past 64 bits |
| one or two elements | the middle is never touched | at least three, all different |
| a result equal to an input | doing nothing would pass | a result unlike every input |
| "it is refused" | it may be refused for another reason | which error, and that its nearest valid neighbour is accepted |

- **Test both sides of every condition.** Beside each case where a rule applies, put the nearest case where it
  must not.
- **Ordinary values first, then the special ones.** 0, 1 and empty have tests of their own as edge cases; they do
  not stand in for the general case.
- **Points for comparing two expressions are chosen so that different expressions differ:** fractions and
  negatives with unrelated numerators and denominators, several of them, not 0, 1 or 2.

## Negative tests wherever possible

Every feature is tested for what it must *not* do as well as for what it does. There are four kinds, and each
feature gets every kind that makes sense for it:

- **Refused:** bad input gives the exact error. `0^(-3)` is *division by zero*.
- **Does not apply:** a rule leaves alone what it does not cover. `x^2 * x^(-1)` keeps both factors when `x` is
  only known to be real.
- **Not known:** a question that cannot be answered says so, and never says yes. `x - y` is not known to be
  positive when `x` and `y` both are.
- **Not the same:** different things stay different. `x` in `Real` is not `x` in `Positive`, and `x - y` is not
  `y - x`.

After a refusal, what was there before is unchanged and still works. `features.md` lists the negative tests of each
feature in a column of their own; an empty one gives the reason.

## Checks that do not share the code's assumptions

- **An independent oracle.** Canonical expressions are compared with a plain evaluator that computes the
  original, unsimplified tree at exact rational points.
- **Generated cases,** from a fixed seed so that a failure can be repeated: any order and any grouping of the
  same operands must give the same expression.
- **Breaking it on purpose.** Each rule is disabled in turn to see that some test fails. A rule that can be
  removed without a failure has no test, whatever the table says.
- **The collector's own checks** are switched on throughout, and tests collect at awkward moments.

## Bugs

A bug found later gets a test that fails because of it before it is fixed, and then tests for its neighbours.
