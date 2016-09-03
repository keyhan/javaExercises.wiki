* A local variabel has to be set, unlike class or instance variables they do not get default values. The following code would not compile

```java
public void foo() {
String bar;
System.out.println(bar) // The code breaks here.
}
```

# String Pool
Java optimises by pointing all String variables holding same value to the same memory address. Since String is immutable this address is never overwritten until garbage collected.
```java
String s = "a" + "bc";
String t = "ab" + "c";
System.out.println(s == t); // Returns true
```
