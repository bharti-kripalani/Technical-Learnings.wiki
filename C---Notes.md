1. If a class contains a virtual function and an instance of the derived class is created without using a pointer or reference to the base class, it may lead to unresolved dependencies. Proper polymorphic behavior requires accessing objects through base-class pointers or references.

2. If the derived class does not override a virtual function, the base class’s version is used by default.

3. When inheritance is used, both pointer variables and normal stack-allocated variables can be created, but polymorphism works only through pointers or references to the base class.

4. When a class defines a parameterized constructor, a default constructor should also be provided unless default construction is intentionally prevented.

5. If a constructor is declared in the private section, it cannot be accessed from outside the class. This technique is often used to restrict or control object creation.

6. Instantiating an abstract class results in a compile-time error because abstract classes cannot be created directly.

7. If a derived class does not implement all inherited pure virtual functions, it also becomes an abstract class. Attempting to instantiate such a class will result in a compile-time error.