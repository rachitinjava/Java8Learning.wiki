The Builder Design Pattern helps us to slice the operations of building an object. It focuses on constructing a complex object step by step. It also enforces a process to create an object as a finished product. That means an object has to be massaged by some instructed steps before it is ready and can be used by others.

The builder pattern is an object creation software design pattern. Unlike the abstract factory pattern and the factory method pattern whose intention is to enable polymorphism, the intention of the builder pattern is to find a solution to the telescoping constructor anti-pattern[citation needed] that occurs when the increase of object constructor parameter combination leads to an exponential list of constructors. Instead of using numerous constructors, the builder pattern uses another object, a builder, that receives each initialization parameter step by step and then returns the resulting constructed object at once.

Generally, It allows you to encapsulate the complex create logic.

Builder pattern is very much like factory pattern. The key difference between a builder and factory is that a builder is useful when you need to do lots of things to build an object.

TL;DR
1) Solves the multiple constructor problem (telescopic constructors)
2) Static Inner Class (builder class)
3) Internally requires constructors
4) Removes the need of constructors

### Disadvantages
Immutable
inner static class
Designed first
Complex
Requires creating a separate ConcreteBuilder for each different type of Product.
Requires the builder classes to be mutable.

### Advantages : 
Solves multiple telescopic constructor problem.
static inner class
internally required constructor
removes the need for setters
Allows you to vary a product’s internal representation.
Encapsulates code for construction and representation.
Provides control over steps of construction process.

For code see the zip folder in the creationaldesignpattern section