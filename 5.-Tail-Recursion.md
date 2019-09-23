<u>**Review: Evaluating a Function Application**</u>

One simple rule: One evaluates a function application ```f(e1, e2, ..., en)```

* by evaluating the expressions ```e1,...,en``` resulting in the values ```v1,...,vn``` then
* by replacing the application with the body of the functon f, in which
* the actual parameters ```v1,...,vn``` replaces the formal parameters of f

<u>**Application Rewriting Rule**</u>

<img src="/ignacio-alorre/Scala/blob/master/_Images/tr1.png" alt="tr1" width="800"/>

In the image above:

 * On the left side function definiton and on the right side function application.
 * ```B``` is the body of the function.
 * v1/x1 is read v1 for x1 (substitution)

Example with the gcd (greatest common divisor of two numbers):

```scala
def gcd(a: Int, b: Int): Int =
  if(b == 0) a else gcd(b, a % b)
```

Rewriting the example:

<img src="/ignacio-alorre/Scala/blob/master/_Images/tr2.png" alt="tr2" width="800"/>

Rewriting an example with the factorial:

<img src="/ignacio-alorre/Scala/blob/master/_Images/tr3.png" alt="tr3" width="800"/>

<u>**Tail Recursion**</u>

**Implementation Consideration**: If a function calls itself as its last action, the function's stack frame can be reused. This is called *tail recursion*.

```
=> Tail recursive functions are iterative processes
```

In general, if the last action of a function consists of calling a function (which may be the same), one stack frame would be sufficient for both functions. Such calls are called *tail-calls*.

If we compare now the two algorithms we mentioned above

<img src="/ignacio-alorre/Scala/blob/master/_Images/tr4.png" alt="tr4" width="500"/>

<img src="/ignacio-alorre/Scala/blob/master/_Images/tr5.png" alt="tr5" width="500"/>

We can see that in the case of **factorial**, besides ```factorial(n-1)``` there is still work to be done, we need to multiply the result by ```n```. For this reason, this algorithm is not a tail-recursive call.

**Should every function be *tail-recursive*?**

The use of tail-recursion is to avoid deep recursive chains, that is in case the input data may end up producing a stack overflow once the JVM limit is reached. In the case the input data will not produce a deep recursive chains, then it is not required.

In Scala only directly recursive calls to the current function are optimized.

One can require that a function is tail-recursive using a ```@tailrec``` annotation:

```scala
def gcd(a: Int, b: Int): Int = ...
```

If the annotation is given, and the implementation of ```gcd``` were not tail recursive, an error would be issued.


<u>**Design a Tail-recursive version of factorial**</u>

```scala
def factorial(n: Int): Int = {
  def loop(acc: Int, n: Int): Int =
    if(n == 0) acc
    else loop(acc * n, n - 1)
  loop(1, n)
}
```



