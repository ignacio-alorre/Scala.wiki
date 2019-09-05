### Call-by-name and call-by-value

Two different strategies to evaluate the same expression. Both strategies reduce to the same final values as long as:

* the reduced expression consists of pure functions
* both evaluations terminate

**Call-by-value** has the advantage that is evaluates every function argument only once

**Call-by-name** has the advantage that a function argument is not evaluated if the corresponding parameter is unused in the evaluation of the function body.

### Exercise

Say you are given the following function definition:

```
def test(x: Int, y: Int) = x * x
```

For each of the following function applications, which evaluation strategy has less evaluation steps?

image here

call-by-name and call-by-value evaluation strategies reduce an expression to the same value, as long as both evaluations terminate.

But what if termination is not guaranteed?

We have:

* If CBV evaluation of an expressio e terminates, then CBN evaluation of e terminates too
* The other direction is not true

### Non-termination example

Expression that terminates under CBN but not under CBV

image2

### Scala's evaluation strategy

Scala normally uses call-by-value. Even if call-by-name terminates more often, call-by-value is often exponentially more efficient than call-by-name, because it avoids this repeated recomputation of arguments expressions that call by name entails.

But if the type of a function parameter starts with => it uses call-by-name

Example:

def constOne(x: Int, y: => Int) = 1