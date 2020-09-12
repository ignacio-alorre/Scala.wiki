Scala allows you to indicate that the last parameter to a function may be repeated. This allows client to pass variable length argument lists to the function.

In the following exampe the type args inside the print Strings function, which is declared as type "String*" is actually Array[String]

```scala
object Demo{
	def main(args: Array[String]){
		printStrings("Hello", "Scala", "Python");
	}
	
	def printStrings(args: String*) = {
		var i: Int = 0;
		for (arg <- args){
			println("Arg value["+i+"]="+arg);
			i = i + 1;
		}
	}
}
```

### Default parameter values for a function

```scala
def addInt(a: Int = 5, b:Int= 7): Int = {...}
```
