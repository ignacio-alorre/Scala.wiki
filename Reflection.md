## Introduction

Scala has a really strong type system:
*  ```Existential types```
*  ```Structural types```
*  ```Nested types```
*  ```Path-dependant types```
*  ```Abstract and Concrete type members```
*  ```Type bounds (upper, lower, view, context)```
*  ```Use-site and declaration-site type variance```
*  ```Support for type polymorphism (subtype, parametric, F-bounded, ad-hoc)```
*  ```Higher-kinded types```
*  ```Generalized type constraints```
*  … 

But even though Scala’s type system is theoretically very strong, in practice some type-related features are weakened by the restrictions and limitations of its runtime environment which does perform a type erasure.

### What is type erasure?
It’s a **procedure** performed by Java and Scala compilers which **removes** **all generic type information after compilation**. This means that we are **not able** to **differentiate** between, say, **List[Int] and List[String] at runtime**. This is because Java Virtual Machine (the underlying runtime environment that runs both Java and Scala) doesn’t know anything about generics.

What happens is that type parameters in a generic class get replaced either with Object or its upper bound. For example:

```scala
class Foo[T] {
  val foo: T
}
class Bar[T <: Something] {
  val bar: T
}
```

becomes

```scala
class Foo {
  val foo: Object
}
class Bar {
  val bar: Something
}
```

This is not a bad design, it’s a deliberate trade-off. Not only did it help with ```source```, ```binary``` and ```behavioral``` compatibility in the earlier Java days, but it also helps with some advanced type system mechanisms, such as higher-kinded types.

Now let’s see what are some handy ways that we can handle the downsides of type erasure in Scala.

### How it works (or doesn’t work)

Here’s one simple example of type erasure:

```scala
object Extractor {
  def extract[T](list: List[Any]) = list.flatMap {
    case element: T => Some(element)
    case _ => None
  }
}

val list = List(1, "string1", List(), "string2")
val result = Extractor.extract[String](list)
println(result) // List(1, string1, List(), string2)
```

Method ```extract()``` takes a list of all kinds of objects; since it holds objects of type ```Any```, we can put ```numbers```, ```booleans```, ```strings```, ```bananas```, whatever. By the way, seeing List[Any] in a piece of code should be an instant “code smell”, but let’s forget about best practices for a second and focus on the problem with type erasure.

Our goal is to have a method that takes a **list of mixed objects** and **extracts** only objects of **certain type**. We can **choose** this **type** by **parameterizing** the method **extract()** with it. In the given **example** the chosen type is String, which means that we will try to **extract all Strings from a given list**.

From a strictly language point of view (without going into runtime details), this code is reasonable. We know that **pattern matching is able to figure out the type of a given object by deconstructing it**. **However**, due to **program** being **executed on JVM**, all **generic types** are **erased after compilation**. Therefore **pattern matching cannot really get far**; that means **everything beyond the “first level” of type is erased**. 

**Matching** our **variable** directly **on Int or String** (or any non-generic type, such as MyNonGenericClass) **would work** fine, **but matching it on T**, where T is **a generic parameter**, **cannot work**. Compiler will give us a warning saying “abstract type pattern T is unchecked since it is eliminated by erasure”.

To **provide some assistance** with these situations, Scala introduced Manifests somewhere around version 2.7. However, they had problems with not being able to represent certain types so Scala 2.10. deprecated them in favour of the more powerful **TypeTags**.

Type tags are divided into three separate types:

* TypeTag
* WeakTypeTag
* ClassTag

TypeTag and WeakTypeTag are actually two flavours of the same thing with only one significant difference while ClassTag is a quite different construct.

**ClassTag**

Let’s get back to our extractor example and see how we can fix the type erasure problem. All we’re going to do now is add a single implicit parameter to the extract() method:

```scala
import scala.reflect.ClassTag
object Extractor {
  def extract[T](list: List[Any])(implicit tag: ClassTag[T]) =
    list.flatMap {
      case element: T => Some(element)
      case _ => None
    }
}
val list: List[Any] = List(1, "string1", List(), "string2")
val result = Extractor.extract[String](list)
println(result) // List(string1, string2)
```

Note that we can also use context bound syntax here:

```scala
// def extract[T](list: List[Any])(implicit tag: ClassTag[T]) =
def extract[T : ClassTag](list: List[Any]) =
```

This is how it works, when we require an implicit value that is of type ```ClassTag```, compiler will create this value for us. Documentation says:

```
If an implicit value of type u.ClassTag[T] is required, the compiler will make one up on demand.
```

So, the compiler will provide us with an implicit instance of a needed ClassTag. This mechanism will also be used with TypeTag and WeakTypeTag.

Now we have our implicit ClassTag value available in extract() method. What happens once we’re inside the method body? Look at the example once again — not only did the compiler automatically provide us with the value for our implicit parameter tag, which is nice enough, but we never needed to use the parameter itself. We never had to do anything with the “tag” value. It’s the mere existence of it that allowed our pattern matching to successfully match the String elements in our list. OK, that’s pretty nice of the compiler, but it feels like there’s too much “magical stuff” going on. Let’s see that in more detail.

We can check the docs in search for an explanation. Indeed, it’s hidden here:


Sources:
https://medium.com/@sinisalouc/overcoming-type-erasure-in-scala-8f2422070d20
