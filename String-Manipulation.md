# String class
String class is imutable.

## String Concatenation

```java
System.out.println("A" + " B"); // "A B"
System.out.println(2 + "A" + "B"); // "2AB"
System.out.println(2 + 5 + "AB"); // "7AB"
String a = "A";
a += "B"; // "AB"
a += 33; // "AB33"
a += true; // "AB33true"
```

## length
The length field returns length of the string.

## charAt(int index)
Returns the character at the given index.


# StringBuilder
StringBuilder class is mutable and not threadsafe