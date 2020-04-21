## Design Principles

* Don't Repeat Yourself Principle : Abstract out the common code and keep it at central location.

SOLID Principle: 
https://www.youtube.com/watch?v=Mmy1EUKC_iE 
* Single Responsibility Principle : A class be meant for handling a single scenario only.
* Open Close Principle : Open to extend but closed to modify.
* Liskov Substitution Principle : 
  If a program module is using a base class.
  then a reference to the base class can be replaced with derived class.
  without affecting the functionality of a program module.

1) Super class does not provides some functionality that sub class provides.
   - throwing UnsupportedOperationException.
   - Overriding it with empty methods.

2) Sub class has different pre and post condition then base class.
   - does not allow some parameters.
   - ignore parameters.

So, if you are thinking to have a inheritance in place. One must ask a question to itself is your class performs all the functions of the base class and/or more to  it and never the less.

Refer this amazing video : https://www.youtube.com/watch?v=_yb4PpJS5S0

car and electic car ...we can check the instanceof in the gasstation...but this could fix a problem..but instead we can think before creating a subtype.

* Interface Segregation Principle : An interface should not be a fat one and should not contain methods that are not applicable to the implementing class instead we should go for individual interface.

For Example : Let's consider Stream interface, 

public interface Stream {
 ...read();
 ...write();
 ...clear();

}

If a class implementing this interface and use it for reading something from a file then write method is not useful...

Instead, we could have two separate interface for each purpose type.

public interface ReadStream {
...read();
...clear();
}

public interface WriteStream {
...write();
...clear();
}

* Dependency Inversion Principle : High level objects should not depend on low level implementations.
https://www.youtube.com/watch?v=2mHq-EF50m8

1) High level module should not depend on low level module. Both should depends on abstraction.
2) Abstraction should not depend on details.
3) Details should depend on abstraction.

Suppose there is a class draw and it depends on language dependent class .Net drawing class.
then to change the behavior in future you need to go in draw and change the class which is again a violation of Open/Close principle.

instead class draw -> interface drawable -> class .netdrawing

These dependencies makes it easier to mock the implementation while doing unit test.

Also, run time dependencies of concrete classes can be provided later on.

God Damn...this is amazing tutorial all principles covered in 15 minutes...

https://www.youtube.com/watch?v=nyxaChZ1row&list=PL4CE9F710017EA77A

