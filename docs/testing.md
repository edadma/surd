# Testing

**If the unit tests pass, there are most likely no bugs.** That is the standard the suite is held to, and
every piece of work goes through three steps to meet it.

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
