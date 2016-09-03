* A local variabel has to be set, unlike class or instance variables they do not get default values. The following code would not compile

```java
public void foo() {
String bar;
system.out.println(bar) // The code breaks here.
}
```