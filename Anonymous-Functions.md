Anonymous functions in source are called function literals and at run time. Function literals are instantiated into objects called function values.

Scala supports first-class functions, which means functions can be expressed in function literal syntax, i.e. ```(x: Int) => x + 1``` and that functions can be represented by objects which are called function values.

```scala
var inc = (x : Int) => x + 1

var x = inc(7) -1
```
