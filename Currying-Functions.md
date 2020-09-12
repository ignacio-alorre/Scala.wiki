Currying transforms a function that takes multiple parameters into a chain of functions are defined with multiple parameters lists as follows:

```scala
def strcat(s1: String)(s2: String) = {
   s1 + s2
}
```