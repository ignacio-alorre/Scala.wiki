
For loop with ranges

```scala
for(a <- 1 to 10)
```

The left-arrow ```<-``` operator is called **generator**

You can use multiple ranges separated by semicolon ```;``` within a for loop and in that case loop will iterate through all the possible computationof the given range.

```scala
for(a <- 1 to 3; b<- 1 to 3)

// Output
a = 1
b = 1

a = 1
b = 2

a = 1
b = 3

a = 2
b = 1
...
```

### For loops with collections

```scala
for (x <- list)
```

For loop iterates through all the items in the collection returning one element in x variable at a time

### For loop with Filters

Scala´s for loop allows to filter out some elements using one or more if statements. To add more than one filter to a ```for``` expression, separate the filters with semicolons ```;```

```scala
for (a <- numList if a != 3 ; if a < 8)
```

### For loop with yield

You can store return value from a "for" loop in a variable or can return through a function. To do so, you prefix the body of the ´for´ expression by the keyword ```yield```

```scala
var retVal = for{ var x <- list if condition1;
if condition2...
} yield x
```

*Note*: The curly braces have been used to keep the variables and conditions and ```retVal``` is a variable where all the values of the will be stored in the form of a collection 

