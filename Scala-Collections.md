Collections are containers of things. Those containers can be sequenced, linear sets of items like list, tuple, option, map...

The collection may have an arbitraty number of elements or be bounded to zero or one element

Collection may be strict or lazy

Lazy collections have elements that may not consume memory until they are accessed, like ranges. Additionally collections may be mutable or inmutable

### Create Array with Range

Use of ```range()``` method to generate an array containing a sequence of increasing integers in a given range

You can use final argument as step to create the sequence. If you dont use final argument, then step would be assumed as 1

```scala
var myList = range(10, 20, 2) // output 10,12,14,16,18
```

### Collections with description

* **Scala List**
Scala's List[T] is a linked list of type ```T```

* **Scala Set**
A set is a collection of pairwise different elements of the same type

* **Scala Maps**
A map is a collection of key/value pairs. Any value can be retrieved based on its key

* **Scala Tuples**
Unlike an array or list, a tuple can hold objects with different types

* **Scala Options**
Option[T] provides a container for zero or one element of a given type

* **Scala Iterators**
An iterator is not a collecton, but rather a way of accessing a collection elements one by one