# Method anatomy

## Access modifier
Describes the access level of a method. The list below is ordered from lowest to highest restriction level.

1. **public** can be accessed from any class.
1. **protected** can be accessed from within same class, sub classes and classes within same package.
1. **Default** Also called **Package private**, can be accessed within same class or classes in same package.
1. **private** can be accessed from within same class.

## Optional Modifier

1. **abstract** used in abstract classes, method has to be implemented in non-abstract subclasses.
1. **final** cannot be overriden in subclasses.
1. **native** The method points to code written in native languages like C/C++.
1. **static** Class method or variable, can be accessed without initialization.
1. **strictfp** Makes floating point calculations portable.
1. **synchronized** thread safe method by locking it up during usage

## Return Type
The java type that is returned from the method, it could be a simple type like _int_ or a Class object like _String_.

## Method name
* Has to be made of letters, numbers, $ or _ signs.
* Cannot start wit number
* Cannot be a reserved word like _public_.

## Parameters
* Parameter list is mandatory
* It can be empty
* Order is first type of the param and then name of the param
* comma seperate params to create list
    * (String name, int age)

## Exception List
* Is optional
* starts with keyword _throws_
* comma seperated to create list
    * _throws NumberFormatException, NullpointerException

## Body
* Is surrounded by _{}_

## Example
Method example
```java
// Access modifier = public
// Optional Modifier = static
// Return type = int
// method name = findMax
// parameters = x and y
// exceptions = FormatException
public static int findMax(String x, String y) throws FormatException {
int result;
// Some code
return result;
}
```