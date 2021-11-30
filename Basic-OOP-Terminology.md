Welcome to the 2143-OOP-Adesan wiki!

# **Abstraction**
Data abstraction is one of the most essential and important feature of object oriented programming in C++. Abstraction means displaying only essential information and hiding the details. Data abstraction refers to providing only essential information about the data to the outside world, hiding the background details or implementation. For Example when we are riding a bike all we are concerned about is start/stop the bike, we are not concerned about the mechanism of how it works internally, so abstraction is technically like that because only the important part is shown to a user.
## **Attributes / Properties**
Attribute is a quality or object that we attribute to someone or something. For example, the scepter is an attribute of power and statehood.

Property is a quality that exists without any attribution. For example, clay has adhesive qualities; i.e, a property of clay is its adhesive quality. Another example: one of the properties of metals is electrical conductivity. Properties demonstrate themselves through physical phenomena without the need to attribute them to someone or something. By the same token, saying that someone has masculine attributes is self-evident. In effect, you could say that a property is owned by someone or something.

# **Class**

A user-defined prototype for an object that defines a set of attributes that characterize any object of the class. The attributes are data members (class variables and instance variables) and methods, accessed via dot notation. We can say that a Class in C++ is a blue-print representing a group of objects which shares some common properties and behaviors. For example, It can be Big bowl that contains stuff that all have a similarity wit each other.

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

An encapsulation refers to the wrapping up of data from various sources under a single unit. This is the mechanism that links code and data that the code manipulates. Another way of viewing encapsulation is as a shield that prevents the code from accessing outside data. Encapsulation can be good for data hiding , code reusability and it also used for testing code.

# **Friend**

A friend function by my understanding is a function which is declared in other to access the private and protected classes. In cases where private data of a class needs to be accessed without using that class's objects, friend functions are needed. This is because a friend function does not belong to the class for which it was declared. Hence, functionality is not restricted to one class. A friend function can be a member of another class or a function that is outside the scope of the class.

# **Inheritance**

From my understanding, Inheritance is the ability for a class to inherit from another class, when inherited it gains all the powers of the class which it is inherited from. In Inheritance we have a Parent class and a child class which can also be called the super class and subclass. The Parent/Super classis the class we inherit from while the Child/Sub class is the class derived from another class. There are 4 types of inheritance which are single, multilevel, multiple and Hierarchical Inheritance. In other to know when to use inheritance we have to understand the relationships between the classes, When we can see a IS-A relationship it shows we should inheritance because its like saying A car is a Vehicle. SO in this case we inherit a car from the vehicle.
(class B: Public A) , this is a simple syntax for inheritance that shows that class b is going to inherit from class A.

# **Instance Variable**

An instance variable in object-oriented programming refers to a variable defined in a class, and that each instance of the class has its own copy.









### **References**

https://www.geeksforgeeks.org/abstraction-in-c/

https://stackoverflow.com/questions/258469/what-is-the-difference-between-attribute-and-property

https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/#class

https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html

https://www.linuxtopia.org/online_books/programming_books/thinking_in_c++/Chapter14_012.html

https://www.mygreatlearning.com/blog/constructor-in-cpp/

