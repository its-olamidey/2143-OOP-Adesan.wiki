# **Virtual**
 Am going to start of by saying a virtual function is not necessary, a virtual function is a member function in the base class that we expect to redefine in the subclass. A virtual function is used in the base class in order to ensure that a function is overridden. The destructor of a base class should always be virtual. Virtual functions ensure that the correct function is called for an object, regardless of the type of reference (or pointer) used for function call.
```class Base {

   public:

    virtual void print() {

        // code

    }

};

