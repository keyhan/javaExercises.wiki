# LOCALE
* **ListResourceBundleList** is a abstract subclass of ResourceBundleList. Its _getContents()_ method must be implemented like following:

```java
public class MyResources extends ListResourceBundle {
     protected Object[][] getContents() {
         return new Object[][] {
         // LOCALIZE THIS
             {"s1", "The disk \"{1}\" contains {0}."},  // MessageFormat pattern
             .
             .
             .
         };
     }
 }

 public class MyResources_fr extends ListResourceBundle {
     protected Object[][] getContents() {
         return new Object[][] = {
         // LOCALIZE THIS
             {"s1", "Le disque \"{1}\" {0}."},          // MessageFormat pattern
             .
             .
             .
         };
     }
 }
```

# Calendar

Calendar is an abstract class, its static getInstance(xxx) methods could be used to instantiate it.