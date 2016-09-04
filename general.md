* A local variabel has to be set, unlike class or instance variables they do not get default values. The following code would not compile

```java
public void foo() {
String bar;
System.out.println(bar) // The code breaks here.
}
```

# String Pool
Basically, a string intern pool allows a runtime to save memory by preserving immutable strings in a pool so that areas of the application can reuse instances of common strings instead of creating multiple instances of it. Since String is immutable this address is never overwritten until garbage collected.
```java
String s = "a" + "bc";
String t = "ab" + "c";
System.out.println(s == t); // Returns true
```

# Classes
* Class does not need to be implemented as public, it could be package default and accessed only in the package.


# Access Modifiers
* **public**: can be access from everywhere.
* **private**: can be accessed only within the class.
* **protected**: can be accessed only within the class, its sub-classes and classes in the same package .
* **package private**: No modifiers is written, can be accessed only by its class and other classes in same package.