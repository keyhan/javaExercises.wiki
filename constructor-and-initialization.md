# Constructor

* A constructor must have the same name as the class, hence a is not a constructor.
* It must not return any value, hence c is not correct. A constructor cannot be declared abstract or final.
* Constructor parameter cannot be void.

# Initialization

* The initial value of an instance variable of type String that is not explicitly initialized in the program is null
* The initial value of a local variable of type String that is not explicitly initialized and which is defined in a member function of a class must be explicitly assigned.
* A Boolean is set to false if initialized with no particular value.
* Preferred String initialization String str = "Welcome to Java Programming"

## Instance Initialization Block
* Is used to initialize the instance data member. It run each time when object of the class is created.
* Instance itialization blocks are useful if you want to have some code run regardless of which constructor is used or if you want to do some instance initialization for anonymous classes.

## Initialization Order
1. static initialization blocks of super classes
1. static initialization blocks of the class
1. instance initialization blocks of super classes
1. constructors of super classes
1. instance initialization blocks of the class
1. constructor of the class.
