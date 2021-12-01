# **Method**

A method is a member function of a class, but in C++ they are more commonly called member functions than methods (some programmers coming from other languages like Java call them methods).

A function is usually meant to mean a free-function, which is not the member of a class.

So while a member function is a function, a function is not necessarily a member function.

Example:

```void blah() { } // function


class A {

    void blah() { } // member function (what would be a "method" in other languages)

};


blah(); // free functions (non-member functions) can be called like this

A ainst;


ainst.blah(); // member functions require an instance to invoke them on

