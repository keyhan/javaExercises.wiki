# Inheritance

* Subclass call superclass constructor by _super(xxx)_
* The identifier _super(xxx)_ has to be the first line in subclass constructor
* The subclass constructor has to call at least one of the superclass constructors, default constructor is only allowed if superclass has a no argument constructor or default constructor.

```java
public class Vehicle {
    protected int numberOfWheels;
    protected int numberOfPassengers;

    public Vehicle(int nWheels, nPassengers) {
    }

}

public class Motorcycle extends Vehicle{
    public Motorcycle(EngineType type) {
        super(2,2);
        .
        .
    }
}

public class Minivan extends Vehicle{
    public Minivan(String brand) {
        super(4,7);
        .
        .
    }
}
```