A closure is a function, whose return value depends on the value of one or more variables declared outside this function

```scala
var inc factor = 3
val multiplier = (i : Int) => i*factor
```

* ```i``` is a parameter to the function, so it is bound to a new value each time multiplier is called. However factor is not a formal parameter
* ```factor``` has a reference to a variable outside the function but in the enclosing scope
