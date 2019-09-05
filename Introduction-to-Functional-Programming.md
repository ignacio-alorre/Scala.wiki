### Elements of Programming

Every non-trivial programming language provides:

* primitive expressions representing the simplest elements
* ways to combine expressions (e.g: operators)
* ways to abstract expressions, which introduce a name for an expression by which it can then be referred to (e.g: assigning a variable)

### Evaluation

A non-primitive expression is evaluated as follows.

1. Take the leftmost operator
2. Evaluate its operands (left before right)
3. Apply the operator to the operands

* A name is evaluated by replacing it with the right hand side of its definition
* The evaluation process stops once it results in a value
* A value is a number (for the moment)
* Later on we will consider also other kinds of values
* Definitions can have Parameters and Return Types ```def square(a: Double) : Double```
* Primitive types are as in Java, but are written capitalized

### Evaluation of Function Applications

Applications of parameterized functions are evaluated in a similar way as operators:

1. Evaluate all function arguments, from left to right
2. Replace the function application by the function's right-hand side, and, at the same time
3. Replace the formal parameters of the function by the actual arguments

### The substitution model

* This scheme of expression evaluation is called the **substitution model**
* The idea underlying this model is that all evaluation does is **reduce an expression to a value**
* It can be applied to all expressions, as long as they have no side effects
* The substitution model is formalized in the lambda-calculus, which gives a foundation for functional programming
* The ubstitution model can not represent side effects. e.g: p++, has the side effect of modifying the original variable p

### Termination

* Does every expression reduce to a value (in a finite number of steps)? No, for example: 

```while(true) println("ITteration")```

### Changing the evaluation strategy

* The interpreter reduces function arguments to values before rewritting the function application

* One could alternatively apply the function to unreduced arguments. 






