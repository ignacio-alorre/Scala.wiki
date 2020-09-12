In a normal function call, the arguments in the call are matched one by one in the order of the parameters of the called function

Named arguments allow you to pass arguments to a function in a different order

The syntax is simply that each argument is preceded by a parameter name and an equal sign

```scala
object demo{
	def main(args: Array [String]){
		printInt(b = 5, a = 7);
	}
	
	def printInt(a: Int, b: Int) = {
		println("value of a: "+a);
		println("value of b: "+b);
	}
}
```