Welcome to the 2143-OOP-Adesan wiki!

# **Abstraction**
Data abstraction is one of the most essential and important feature of object oriented programming in C++. Abstraction means displaying only essential information and hiding the details. Data abstraction refers to providing only essential information about the data to the outside world, hiding the background details or implementation. For Example when we are riding a bike all we are concerned about is start/stop the bike, we are not concerned about the mechanism of how it works internally, so abstraction is technically like that because only the important part is shown to a user. Anything dealing with design is Absatrcation.
![](https://www.learnsimpli.com/wp-content/uploads/2019/08/5in.png)

## **Attributes / Properties**
Attribute is a quality or object that we attribute to someone or something. For example, the scepter is an attribute of power and statehood.

Property is a quality that exists without any attribution. For example, clay has adhesive qualities; i.e, a property of clay is its adhesive quality. Another example: one of the properties of metals is electrical conductivity. Properties demonstrate themselves through physical phenomena without the need to attribute them to someone or something. By the same token, saying that someone has masculine attributes is self-evident. In effect, you could say that a property is owned by someone or something.

# **Class**

A user-defined prototype for an object that defines a set of attributes that characterize any object of the class. The attributes are data members (class variables and instance variables) and methods, accessed via dot notation. We can say that a Class in C++ is a blue-print representing a group of objects which shares some common properties and behaviors. For example, It can be Big bowl that contains stuff that all have a similarity wit each other. In simple terms, a class is a blueprint in which you use to create an object.

# **Class Variable**

Class variables also known as static variables are declared with the static keyword in a class, but outside a method, constructor or a block. There would only be one copy of each class variable per class, regardless of how many objects are created from it. In the case of the Bicycle class, the instance variables are cadence, gear, and speed. Each Bicycle object has its own values for these variables, stored in different memory locations.

Sometimes, you want to have variables that are common to all objects. This is accomplished with the static modifier. Fields that have the static modifier in their declaration are called static fields or class variables. They are associated with the class, rather than with any object. Every instance of the class shares a class variable, which is in one fixed location in memory. Any object can change the value of a class variable, but class variables can also be manipulated without creating an instance of the class.

# **Composition**

By my understanding composition in OOP is a kind of relationship that occurs when you have a HAS-A relationship. For Example A computer has a screen is an example of composition.
Composition is generally used when you want the features of an existing class inside your new class, but not its interface. That is, you embed an object to implement features of your new class, but the user of your new class sees the interface you’ve defined rather than the interface from the original class. To do this, you follow the typical path of embedding private objects of existing classes inside your new class.

class Engine {

public:
 
 void start() const {}

  void rev() const {}


  void stop() const {}

};


class Wheel {


public:

  void inflate(int psi) const {}

};

class Window {

public:

  void rollup() const {}

  void rolldown() const {}

};

class Door {

public:

  Window window;

  void open() const {}

  void close() const {}
};


class Car {

public:

  Engine engine;

  Wheel wheel[4];

  Door left, right; // 2-door

};

int main() {

  Car car;

  car.left.window.rollup();

  car.wheel[0].inflate(72);

} 

# **Constructor**
A constructor in C++ is a special ‘MEMBER FUNCTION’ having the same name as that of its class which is used to initialize some valid values to the data members of an object. It is executed automatically whenever an object of a class is created. The only restriction that applies to the constructor is that it must not have a return type or void. It is because the constructor is automatically called by the compiler and it is normally used to INITIALIZE VALUES. 

# **Encapsulation**

An encapsulation refers to the wrapping up of data from various sources under a single unit. This is the mechanism that links code and data that the code manipulates. Another way of viewing encapsulation is as a shield that prevents the code from accessing outside data. Encapsulation can be good for data hiding , code reusability and it also used for testing code. Encapsulation is anything dealing with implementation.

# **Friend**

A friend function by my understanding is a function which is declared in other to access the private and protected classes. In cases where private data of a class needs to be accessed without using that class's objects, friend functions are needed. This is because a friend function does not belong to the class for which it was declared. Hence, functionality is not restricted to one class. A friend function can be a member of another class or a function that is outside the scope of the class. Friend function is used to share the information of a class that was previously hidden. Friend function can be used for testing code, you would use it were there is tight coupling. When it comes to encapsulation the friend function does not even break it, instead it enhances encapsulation.

# **Inheritance**

From my understanding, Inheritance is the ability for a class to inherit from another class, when inherited it gains all the powers of the class which it is inherited from. In Inheritance we have a Parent class and a child class which can also be called the super class and subclass. The Parent/Super classis the class we inherit from while the Child/Sub class is the class derived from another class. There are 4 types of inheritance which are single, multilevel, multiple and Hierarchical Inheritance. In other to know when to use inheritance we have to understand the relationships between the classes, When we can see a IS-A relationship it shows we should inheritance because its like saying A car is a Vehicle. SO in this case we inherit a car from the vehicle.
(class B: Public A) , this is a simple syntax for inheritance that shows that class b is going to inherit from class A. Kind-Of is also inheritance.

# **Instance Variable**

An instance variable in object-oriented programming refers to a variable defined in a class, and that each instance of the class has its own copy.
 An instance variable has similarities with a class variable,[1] but is non-static. An instance variable is a variable which is declared in a class but outside of constructors, methods, or blocks. Instance variables are created when an object is instantiated, and are accessible to all the constructors, methods, or blocks in the class. Access modifiers can be given to the instance variable.

# **Member Variable**
Member variables are the attributes of an object (from design perspective) and they are kept private to implement encapsulation. These variables can only be accessed using the public member functions. These variables can only be accessed using the public member functions. In object-oriented programming, a member variable (sometimes called a member field) is a variable that is associated with a specific object, and accessible for all its methods (member functions).

# **Method**

A method is a member function of a class, but in C++ they are more commonly called member functions than methods (some programmers coming from other languages like Java call them methods).

A function is usually meant to mean a free-function, which is not the member of a class.

So while a member function is a function, a function is not necessarily a member function.

Example:

void blah() { } // function


class A {

    void blah() { } // member function (what would be a "method" in other languages)

};


blah(); // free functions (non-member functions) can be called like this

A ainst;


ainst.blah(); // member functions require an instance to invoke them on


# **Multiple Inheritance**

Multiple inheritance is a kind of inheritance that occurs when a class can be derived from another class, Its when a class can inherit from more than one Parent class. For example you have a class father and a class mother, then what happens when a new class can get features from both the father and mother class that is called multiple inheritance.

Class Father{

Public:

};

Class Mother{

Public:

};

Class Child: Public Father, Public Mother{

Public:

};

# **Object**

Object is an instance of a class, objects are the things you think about first in designing a program and they are also the units of code that are eventually derived from the process. In between, each object is made into a generic class of object and even more generic classes are defined so that objects can share models and reuse the class definitions in their code. Each object is an instance of a particular class or subclass with the class's own methods or procedures and data variables .An object is what actually runs in the computer.

# **Overloading**

When two or more methods in the same class have the same name but different parameter/arguments, its called overloading. Overloading is also a concept of compile time. You can also overload an operator it occurs when changing the way operators work for user defined types like objects and structures.

int test(){}

int test(int a){}

float test(double a ){}

int test(int a , double b){}

As you can see all it does is overload the function, but does not override it.


# **Polymorphism**

Polymorphism is the ability of a message to be displayed in more than one form. It describes the concept that different classes can be used with the same interface. Each of these classes can provide its own implementation of the interface. C++ supports two kinds of polymorphism. You can overload a method with different sets of parameters. This is called static polymorphism because the compiler statically binds the method call to a specific method. Within an inheritance hierarchy, a subclass can override a method of its superclass. If you instantiate the subclass, the JVM will always call the overridden method, even if you cast the subclass to its superclass. That is called dynamic polymorphism. Compile time polymorphism is achieved through method overloading.

# **Public / Private / Protected**

A public member is accessible from anywhere outside the class but within a program. You can set and get the value of public variables without any member.

A private member variable or function cannot be accessed, or even viewed from outside the class. Only the class and friend functions can access private members.

A protected member variable or function is very similar to a private member but it provided one additional benefit that they can be accessed in child classes which are called derived classes.

Data hiding is one of the important features of Object Oriented Programming which allows preventing the functions of a program to access directly the internal representation of a class type. The access restriction to the class members is specified by the labeled access modifiers: public, private, and protected sections within the class body.
The Default protection of a class is internal while the default protection of a struct is public.

# **Static**

When a variable is declared as static, space for it gets allocated for the lifetime of the program. Even if the function is called multiple times, space for the static variable is allocated only once and the value of variable in the previous call gets carried through the next function call.
Static functions are helpful as they do not rely on an instantiated member of whatever class they are attached to.
Static functions can provide functionality related to an a particular class without requiring the programmer to first create an instance of that class.

# **Virtual**
 Am going to start of by saying a virtual function is not necessary, a virtual function is a member function in the base class that we expect to redefine in the subclass. A virtual function is used in the base class in order to ensure that a function is overridden. The destructor of a base class should always be virtual. Virtual functions ensure that the correct function is called for an object, regardless of the type of reference (or pointer) used for function call.
class Base {

   public:

    virtual void print() {

        // code

    }

};















### **References**


https://searchapparchitecture.techtarget.com/definition/object


https://en.wikipedia.org/wiki/Instance_variable

https://www.geeksforgeeks.org/abstraction-in-c/

https://stackoverflow.com/questions/258469/what-is-the-difference-between-attribute-and-property

https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/#class

https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html

https://www.linuxtopia.org/online_books/programming_books/thinking_in_c++/Chapter14_012.html

https://www.mygreatlearning.com/blog/constructor-in-cpp/

https://askinglot.com/what-is-a-member-variable-c

https://stackoverflow.com/questions/8596461/in-c-what-is-the-difference-between-a-method-and-a-function

https://stackify.com/oop-concept-polymorphism/

https://www.tutorialspoint.com/difference-between-private-public-and-protected-inheritance-in-cplusplus

https://www.programiz.com/cpp-programming/virtual-functions

