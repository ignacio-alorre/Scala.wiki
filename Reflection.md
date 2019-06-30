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

### ClassTag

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

So, the compiler will provide us with an implicit instance of a needed ```ClassTag```. This mechanism will also be used with ```TypeTag``` and ```WeakTypeTag```.

Now we have our implicit ```ClassTag``` value available in ```extract()``` method. Now, if we check inside the method body, not only did the **compiler automatically provide** us with the value for our **implicit parameter ```tag```**, but we **never needed** to **use** the **parameter** itself. We never had to do anything with the ```tag``` value. It’s the **mere existence** of it that allowed our pattern matching to successfully match the String elements in our list. Let’s see how this happens in more detail.

We can check the docs in search for an explanation. Indeed, it’s hidden here:

```
**Compiler** tries to **turn unchecked type** tests in **pattern matches** into **checked ones by wrapping a (_: T)** type pattern as ```ct(_: T)```, where ```ct``` is the ```ClassTag[T]``` instance.
```

Basically what happens is that if we **provide** the **compiler** with an **implicit ```ClassTag```**, it **will rewrite** the **condition(s)** in pattern matching to **use** the given **tag as an extractor**. Our condition:

```scala
case element: T => Some(element)
```

**gets translated by the compiler** (if there is an **implicit tag** in scope) into this:

```scala
case (element @ tag(_: T)) => Some(element)
```

In case you never saw the **@ construct** before, it’s just **a way** of **giving a name to the class you’re matching**, for example:

```scala
case Foo(p, q) => // we can only reference parameters via p and q
case f @ Foo(p, q) => // we can reference the whole object via f
```

If there is **no available implicit ClassTag** for **type T** to be used, compiler will be crippled (due to lack of type information) and it **will issue a warning** that our **pattern matching** will **suffer** from **type erasure** on type **T**. **Compilation** won’t break, but **don’t** expect compiler to **know what T is** when we get to **pattern matching** (since it will be erased by the JVM at runtime). If **we** do **provide an implicit ClassTag for type T**, **compiler** will be happy to **provide** a proper ClassTag at compile-time as we have seen in our example. The **tag** will **bring** along the **information** about **T being a String** and type erasure cannot touch it.

However there’s one important weakness. If **we wanted** to **differentiate** our **types** on a **higher level** and get **values** of **List[Int]** from our initial list while **ignoring** e.g. **List[String]**, we would **not be able** to do so:

```scala
val list: List[List[Any]] = List(List(1, 2), List("a", "b"))
val result = Extractor.extract[List[Int]](list)
println(result) // List(List(1, 2), List(a, b))
```

We **wanted to extract only List[Int], but we got a List[String] too**. The problem is **Class tags cannot differentiate on a higher level**. Only on the first one. This means that our **extractor can differentiate** between e.g. **sets and lists**, but it **cannot** tell apart one list from another (e.g. **List[Int] vs List[String]**). Of course, it’s not just the lists — **this goes for all generic traits/classes.**

### TypeTag

Where ```ClassTag``` fails, **```TypeTag```** succeeds gloriously. It **can differentiate a List[String] from a List[Integer]**. It can go deeper too, such as differentiating List[Set[Int]] from List[Set[String]. This is possible **because TypeTag** has **richer information** about the **generic type** at run time. We can easily get the full path of the type in question, as well as all the nested types (if there are any). **To get this information**, you just need to **invoke tpe()** on a **given tag**.

The **implicit tag** parameter is provided by the **compiler**, just like with **```ClassTag```**. Pay attention to the **args** argument — it’s the one that contains additional type information which **ClassTag** doesn’t have (information about List being parameterized by Int).

Implicit for this can be found [here](https://mvnrepository.com/artifact/org.scala-lang/scala-reflect)

```scala
import scala.reflect.runtime.universe._
object Recognizer {
  def recognize[T](x: T)(implicit tag: TypeTag[T]): String =
    tag.tpe match {
      case TypeRef(utype, usymbol, args) =>
        List(utype, usymbol, args).mkString("\n")
    }
}

val list: List[Int] = List(1, 2)
val result = Recognizer.recognize(list)
println(result)
// prints:
//   scala.type
//   type List
//   List(Int)
```

In this example there is a new object ```**Recognizer**```. We **cannot implement an Extractor using TypeTags**. Good thing about them is having **more information about the type**, such as knowing about the higher types (that is, being able to differentiate List[X] from List[Y]), but their **downside** is that they **cannot be used on objects at runtime**.

We can **use the ```TypeTag```** to get **information** about a certain **type at runtime**, but we **cannot use it to find out the type of some object at runtime**. To summarise, what we passed to ```recognize()``` was a straightforward ```List[Int]```; it was the declared type of our ```List(1,2)``` value. But if we declared our ```List(1, 2)``` as a ```List[Any]```, ```TypeTag``` would tell us that we passed a ```List[Any]``` to it.

Main differences between ```ClassTags``` and ```TypeTags``` in one place:

1- ```ClassTag``` **doesn’t know** about **“higher type”**; given a **```List[T]```**, a **```ClassTag```** only knows that the value is a **```List```** and **knows nothing about ```T```**.

2- ```TypeTag``` knows about “higher type” and has a much richer type information, but cannot be used for getting type information about values at runtime. In other words, TypeTag provides runtime information about the type while ClassTag provides runtime information about the value (more specifically, information that tells us what is the actual type of the value in question at runtime).
There’s one more thing worth mentioning regarding the difference between ClassTag and (Weak)TypeTag: ClassTag is a classical good old type class. It comes bundled with a separate implementation for each type, which makes it a standard type class pattern. On the other hand, (Weak)TypeTag is a bit more sophisticated and to use it we need to have a special import in our code, as you may have noticed in the snippet given earlier. We need to import the universe:

Universe provides a complete set of reflection operations which make it possible for one to reflectively inspect Scala type relations, such as membership or subtyping.
Don’t worry, all you need to do is to simply import the correct universe, and in case of (Weak)TypeTag that is scala.reflect.runtime.universe._ (docs).




Sources:
https://medium.com/@sinisalouc/overcoming-type-erasure-in-scala-8f2422070d20
