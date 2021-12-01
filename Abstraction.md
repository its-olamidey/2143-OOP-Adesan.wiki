Welcome to the 2143-OOP-Adesan wiki!

# **Abstraction**
Data abstraction is one of the most essential and important feature of object oriented programming in C++. Abstraction means displaying only essential information and hiding the details. Data abstraction refers to providing only essential information about the data to the outside world, hiding the background details or implementation. For Example when we are riding a bike all we are concerned about is start/stop the bike, we are not concerned about the mechanism of how it works internally, so abstraction is technically like that because only the important part is shown to a user. Anything dealing with design is Abstraction.
![](https://www.learnsimpli.com/wp-content/uploads/2019/08/5in.png)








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

