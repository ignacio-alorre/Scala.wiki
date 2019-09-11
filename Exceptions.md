As scala runs on JVM it also inherits the exceptions from java. Exceptions as thrown when something goes wrong in the application. However this violates the referential integrity of a function which is a fundamental concept of the functional programming paradigm.

To deal with this, scala declares all exceptions as unchecked, i.e no throws like syntax. Making all exceptions unchecked delegates the responsibility to the programmer to wrap these exceptions into some object. Scala discurages the use of nulls and exceptions, instead provides the following alternatives: ```Options```, ```Either``` and ```Try```.

### Throwing and catching exceptions

Below is the basic try/catch block similar to java. However, here the catch block is used as matcher to declare cases for various types of exceptions.

The default case is ```_``` whereas ```NonFatal``` is commonly used for all exceptions other than ```VirtualMachineError```, ```OutOfMemoryError``` and other fatal errors.

```scala
import scala.util.control.NonFatal

object BasicExceptionDemo extends App {

  override def main(args: Array[String]): Unit = {

    val firstElement = try {
      myArray(0)
    } catch {
      case e: java.lang.ArrayIndexOutOfBoundsException  => {println("The array is empty"); null}
      case NonFatal(t)            => {println("non fatal caught"); null}
      case _                      => {println("something really weird happened"); null}
    } finally {
      println("performing cleanup")
    }

  }
}
```

### Options

Options are super useful as a wrapper around null/None or any other default value. However, they can also be used to handle exceptions. The resulted value from an operation is provided if it ran successfully otherwise a ```None``` is returned. This looks decent enough functional approach to handle exceptions but, ```None``` does not convey what exceptional situation happened.

```scala
object ExceptionsUsingOption extends App {

  def divide(x: Int, y: Int): Option[Int] =
    try {
      Option[Int](x / y)
    } catch {
      case _ => None
    }

  override def main(args: Array[String]): Unit = {
    val result: Option[Int] = divide(42, 0)
    println(result.getOrElse(0))
  }
}
```

### Either

```Either[L,R]``` has two implementations, ```Left[L]``` and ```Right[R]```. ```Left[L]``` is used to store exceptional value, and ```Right[R]``` is used for valid results. Once again left is biased.

```scala
import scala.util.Try

case class FailureReason(msg: String)

object ExceptionsUsingEither extends App {

  //By convention failure values are left in Either
  def divide(a: Int, b: Int): Either[FailureReason, Int] =
    //Try(a / b).toEither
    try {
      Right(a / b)
    } catch {
      case _ => Left(FailureReason("Cannot divide by zero"))
    }

  override def main(args: Array[String]): Unit =
    divide(5, 0).fold(
      error => println("failed"),
      success => println(s"$success")
    )
}
```

However, Either solves the problem of wrapping the valid result and exception data into one data type but Either is an abstract concept not specialized for handling exceptions.

### Try

Working with ```Try``` is similar to working with an ```Either```. ```Try``` has two subclasses ```Success``` and ```Failure``` both describing the nature of the outcome of the operation. In Scala functions prone to exceptions return a Try value.

```scala
import java.io.{File, IOException}

import scala.util.Try

object BasicTryValueDemo extends App {

  def filePath(path: String): Try[File] =
    // creating an File object with null throws NullPointerException which is an unchecked exception
    //Try[A] always returns either Success[A] or Failure[A]
    Try(new File(path))

  override def main(args: Array[String]): Unit = {

    //using a getOrElse to provide a safe value if function returns Failure[File]
    val file = filePath(null).getOrElse(new File("/"))
    println(file.toString)

    //assert failure
    assert(filePath(null).isFailure)

  }

}
```

In the above example, ```new File(path)``` which could throw an exception is called in ```Try```. Any expression passed to ```Try``` is **lazily evaluated** and **executed in the apply method** of ```Try``` where all the ```NonFatal``` exceptions are caught. If an exception is raised a ```Failure``` is returned which wraps the handled exception. Else, a ```Success``` is returned wrapping the result of an operation.

Here, the key point to note is that ```Try``` catches only ```NonFatal``` exceptions. Thus, any JVM related exceptions are unhandled which broadly covers all the unchecked exceptions from java.

### Benefits of using Try

Using Try provides you with the ability to use functions such as map, filter etc which are available in collections. Mapping a ```Try[A]``` which has a ```Success[A]``` to a ```Try[B]``` results in a ```Success[B]```. If map is performed on ```Failure[A]```, the resulting ```Try[B]``` will be a ```Failure[B]``` but, containing the same exception as the ```Failure[A]```

Also, using ```recover``` and ```recoverWith``` are useful to handle failure situations. ```Recover``` requires a partial function which matches an exception and returns the default value. Whereas, ```recoverWith``` is used to match an exception and substitute it with another Failure.

Using ```recover``` to provide a default value.

```scala
import java.io.File

import scala.util.Try

object RecoverDemo extends App {

  def filePath(path: String): Try[File] =
    //Creating new File with null results in NullPointerException which is an unchecked exception
    //Try[A] always returns either Success[A] or Failure[A]
    Try(new File(path))

  override def main(args: Array[String]): Unit = {
    val filePaths = List("/", "/home", "/tmp", null)
    val fileObjs =
      filePaths
      //Create List[Try[File]]
        .map(filePath)
        //Iterate over List[Try[File]]
        .map(_.recover({
          //recover for each Failure[File]
          case e: NullPointerException => filePath("/").get
        }))
    println(fileObjs)
  }
}
```

Using ```recoverWith``` to catch and substitute the Failure value

```scala
import java.io.File

import scala.util.{Failure, Try}

object RecoverWithDemo extends App {

  def filePath(path: String): Try[File] =
    //Creating new File with null results in NullPointerException which is an unchecked exception
    //Try[A] always returns either Success[A] or Failure[A]
    Try(new File(path))

  override def main(args: Array[String]): Unit = {
    val filePaths = List("/", "/home", "/tmp", null)
    val fileObjs =
      filePaths
      //Create List[Try[File]]
        .map(filePath)
        //Iterate over List[Try[File]]
        .map(_.recoverWith({
          //recover with allows swapping your failure with another failure
          case e: NullPointerException => Failure(new IllegalArgumentException)
        }))
    println(fileObjs)
  }
}
```

### Sources:

* https://medium.com/@tilakpatidar/handling-exceptions-in-scala-dc8a8160eb64