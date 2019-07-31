**Generating a Map in Scala**

```scala
val newMap = Map("idx" -> "0001", "Comments" -> "Example", "Date" -> "2019-07-22")
```

**Checking if a Map contains a particular Key**

```scala
if(newMap .keySet.exists(_ == "idx"))
    println("The Map contains the key idx")
else
    println("The Map doesn't contain the key idx")
```


