
**Iterable**

A base trait for iterable collections.

This is a base trait for all Scala collections that define an iterator method to step through one-by-one the collection's elements. [...] This trait implements Iterable's foreach method by stepping through all elements using iterator.

**Iterator**

Iterators are data structures that allow to iterate over a sequence of elements. They have a ```hasNext``` method for checking if there is a next element available, and a ```next``` method which returns the next element and discards it from the iterator.

An iterator is mutable: most operations on it change its state. While it is often used to iterate through the elements of a collection, it can also be used without being backed by any collection (see constructors on the companion object).

With an **Iterator** you can **stop** an **iteration** and **continue it later** if you want. If you try to do this with an Iterable it will begin from the head again. For example:

```scala
val iterable: Iterable[Int] = 1 to 4
// Iterable[Int] = Range(1, 2, 3, 4)

iterable.take(2)
// Iterable[Int] = Range(1, 2)

// If now we repeat the same again it doesn't return Range(3, 4)
iterable.take(2)
// Iterable[Int] = Range(1, 2)

// If we generate now an iterator from the iterable
val iterator = iterable.iterator
// iterator: Iterator[Int] = non-empty iterator

// And we apply the next function several times, each call will return a different value from the Iterable
if (iterator.hasNext) iterator.next
// AnyVal = 1

if (iterator.hasNext) iterator.next
// AnyVal = 2

if (iterator.hasNext) iterator.next
// AnyVal = 3

if (iterator.hasNext) iterator.next
// AnyVal = 4

if (iterator.hasNext) iterator.next
// AnyVal = ()
```


Sources:

https://www.scala-lang.org/api/current/scala/collection/Iterable.html
https://www.scala-lang.org/api/current/scala/collection/Iterator.html